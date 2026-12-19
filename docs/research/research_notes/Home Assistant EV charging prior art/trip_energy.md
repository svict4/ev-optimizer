# Estimating trip charge for a "ready by departure" feature (Tesla Model Y LR, Brisbane, via Tessie)

Researched 2026-12-18. Each claim carries a verification tag: **[official docs]** (vendor product/developer docs), **[API reference]** (machine-readable API spec/reference page), **[README]** (open-source project docs), **[forum]** (owner anecdote), **[measured data]** (a recorded test or trip log), **[3rd-party DB]** (modelled figures from EV Database), **[press]** (journalism), **[inference]** (my reasoning, not stated by any source). Nothing here was live-tested against the owner's car or Tessie account.

## 1. Tesla-native: do the `active_route_*` drive_state fields exist, does Tessie expose them, when are they populated, and in what units?

### Takeaway
Yes. `drive_state.active_route_destination`, `active_route_energy_at_arrival` (percent SoC at arrival), `active_route_miles_to_arrival` (miles), `active_route_minutes_to_arrival` (minutes), `active_route_traffic_minutes_delay` and `active_route_latitude/longitude` exist in Tesla's data model and in Tessie's `GET /{vin}/state` schema. Tesla says they are **Invalid whenever no navigation destination is set**, so they only help when the owner has an active nav route in the car. "Set it the night before and read it while parked" is unverified and probably unreliable. Use it as an optional cross-check, not the primary estimator.

### Cited Findings
- Tesla Fleet Telemetry field `ExpectedEnergyPercentAtTripArrival`: "The expected energy percentage upon arriving at destination. If no navigation destination is set, Invalid will be returned." Unit: percent. Its "Vehicle Data Equivalent" is `drive_state.active_route_energy_at_arrival`. **[official docs]** — [Tesla Fleet Telemetry available data](https://developer.tesla.com/docs/fleet-api/fleet-telemetry/available-data)
- On the same page, `MilesToArrival` (miles) maps to `drive_state.active_route_miles_to_arrival` and `MinutesToArrival` (minutes) maps to `drive_state.active_route_minutes_to_arrival`. Both return Invalid if no destination is set. `DestinationName` maps to `active_route_destination` and `DestinationLocation` maps to `active_route_latitude`/`active_route_longitude`. Other telemetry-only fields are `RouteTrafficMinutesDelay`, `RouteLine` (a base64-encoded polyline with precision 6), `MaxSpeedToReachDestinationMph` and `EnergyRemaining` ("nominal energy remaining in the battery pack, measured in kWh"). `RouteLastUpdated` is documented as "broken and does not return data". **[official docs]** — [Tesla Fleet Telemetry available data](https://developer.tesla.com/docs/fleet-api/fleet-telemetry/available-data)
- Fleet API `vehicle_data`: on firmware 2023.38+, `location_data` is required to get location. The cached variant (`vehicle_data_cached`) "never contains drive_state, location data or media information". Tesla advises against regular polling of the live endpoint and recommends Fleet Telemetry instead. **[official docs]** — [Tesla Fleet API vehicle endpoints](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-endpoints)
- Tessie `GET https://api.tessie.com/{vin}/state`: the schema's `drive_state` includes `active_route_destination` (string, sample "Empire State Building"), `active_route_energy_at_arrival` (integer, sample 81), `active_route_latitude`/`longitude`, `active_route_miles_to_arrival` (number, 4.12), `active_route_minutes_to_arrival` (number, 5.43) and `active_route_traffic_minutes_delay` (integer, 0). The schema has no field descriptions or units. Query parameter `use_cache` defaults to true, and setting it to false gives real-time state for "Legacy Model S and Model X only". **[API reference]** — [Tessie Get Vehicle](https://developer.tessie.com/reference/get-vehicle.md)
- TeslaMate publishes the same data as the MQTT JSON blob `teslamate/cars/$car_id/active_route`, e.g. `{"destination":"Home","energy_at_arrival":73,"miles_to_arrival":6.485299,"minutes_to_arrival":23.466667,"traffic_minutes_delay":0.0,"location":{…},"error":null}`. With no route the payload is `{"error":"No active route available"}`. **[README]** — [TeslaMate MQTT docs](https://docs.teslamate.org/docs/integrations/mqtt)
- Home Assistant's Tesla Fleet integration exposes "State of charge at arrival" (disabled by default), "Distance to arrival", "Time to arrival", "Traffic delay" and "Destination" sensors, and notes "not all values are always available". It polls each awake vehicle every 10 minutes. **[official docs]** — [HA Tesla Fleet](https://www.home-assistant.io/integrations/tesla_fleet/)
- Tesla's nav arrival estimate accounts for wind speed and direction, elevation/grade, traffic speed, average acceleration and deceleration, ambient temperature, humidity and pressure, solar load and cloud cover, initial battery % and temperature, gross combined weight, rolling resistance, drag coefficient, HVAC, accessories (e.g. a bike rack) and battery preconditioning. Source: a @tesla_na post dated Nov 2023, as reported by Teslarati. **[press]** (quoting Tesla) — [Teslarati](https://www.teslarati.com/tesla-factors-battery-on-arrival)
- Owners say the initial arrival estimate tends to be optimistic and settles as the trip goes on, because it uses recent driving behaviour. One AU example (Bathurst to Auburn) predicted 49% and arrived at 41%. Driving about 80 mph instead of 65 mph cost roughly 10–15% extra battery per leg. Owners also say the planner lowers its assumed speed when the projected arrival nears about 5%, and one rule of thumb is not to leave a Supercharger until it shows at least 6%. **[forum]** — [TMC Bathurst–Auburn](https://teslamotorsclub.com/tmc/threads/weird-prediction-from-bathurst-to-auburn.308623/post-7757282); [TMC "don't leave unless it shows 6%"](https://teslamotorsclub.com/tmc/threads/dont-leave-unless-it-shows-6-or-more-arrival.146662/); [TMC nav prediction & driving habits](https://teslamotorsclub.com/tmc/threads/navigation-battery-prediction-doesnt-factor-in-my-driving-habits.147004)
- Tessie `POST /{vin}/command/share?value=<address or lat,long>&locale=…` "Shares an address, latitude/longitude or video URL to the vehicle". The page does not explicitly say it starts navigation. **[API reference]** — [Tessie Share](https://developer.tessie.com/reference/share.md)

### Inferences
- **Units:** `active_route_energy_at_arrival` is almost certainly integer **percent of displayed SoC**, not kWh. Tesla maps it from a percent telemetry field, and samples from Tessie (81) and TeslaMate (73) are 0–100 integers. `active_route_miles_to_arrival` is **miles even in AU-configured cars**, per the field name and the telemetry unit, so convert ×1.609. **[inference]**
- **Using it:** SoC needed at departure ≈ `buffer% + (battery_level_now − active_route_energy_at_arrival)`. The difference is Tesla's trip-% estimate, which already includes weather, elevation and traffic. **[inference]**
- **Night-before workflow:** Tessie `/state` is served from Tessie's cache without waking the car (see `src/clients/tessie.ts`), and route fields are Invalid without an active route. Overnight the car sleeps, and whether a nav destination survives parking or sleep, and whether the arrival % is recomputed while parked, is undocumented. The realistic use is a **morning cross-check while the car is awake** with the destination entered, e.g. "Tesla predicts X% at arrival, below the buffer → alert". **[inference]**
- When a trip exceeds range, Tesla's trip planner adds Supercharger stops, so for Brisbane→Coffs the arrival field may refer to the final destination with charging included, or to the next leg. Treat any value from a multi-leg route with suspicion. **[inference]**
- The controller must never override the car's charge limit (CLAUDE.md invariant 3), so this field can only raise an alert ("set your limit to ≥ N%"). It cannot set a target. **[inference]**

### Gaps
- Not found: whether the route fields populate while the car is parked or asleep after a destination is shared or sent from the Tesla app, and whether Tessie's cache or its Fleet Telemetry config includes them. This needs a live test: share a destination with `/command/share`, then read `/state` with the car awake and asleep.
- Not found: whether `active_route_energy_at_arrival` can go negative or be clamped when the destination is out of range, and which leg it describes on routes with auto-added Supercharger stops.
- No quantitative accuracy study of Tesla's arrival prediction was found. Only forum anecdotes, in both directions.

## 2. Tessie API: drives, consumption and efficiency data — can a personal consumption rate be learned? Any trip planning?

### Takeaway
Tessie has **no trip-planning or arrival-prediction endpoint**, but `GET /{vin}/drives` returns per-drive `odometer_distance`, `starting_battery`, `ending_battery`, `energy_used`, `rated_range_used`, `average_speed` and `average_outside_temperature`, and can filter by origin and destination radius. Learning a personal **%SoC per km** (or Wh/km) from highway drives is straightforward. Learning % per km avoids having to know usable pack capacity, which is uncertain (see §6).

### Cited Findings
- `GET https://api.tessie.com/{vin}/drives` takes query parameters `distance_format` (mi|km, default mi), `temperature_format` (c|f), `from`/`to` (unix seconds), `timezone`, `origin_latitude`/`origin_longitude`/`origin_radius` (m), `exclude_origin`, `destination_latitude`/`destination_longitude`/`destination_radius` (m), `exclude_destination`, `tag`, `driver_profile`, `format` (json|csv), `minimum_distance` ("in miles") and `limit`. **[API reference]** — [Tessie Get Drives](https://developer.tessie.com/reference/get-drives)
- Each drive object has `id`, `started_at`, `ended_at`, `starting_location`/`ending_location` (+lat/lon), `starting_battery` (sample 97), `ending_battery` (21), `average_inside_temperature`, `average_outside_temperature`, `average_speed` (73), `max_speed` (90), `rated_range_used` (230.45), `odometer_distance` (185.9), `autopilot_distance`, `energy_used` (73.28) and `tag`. The spec gives no units. Units follow `distance_format`/`temperature_format`. **[API reference]** — [Tessie Get Drives](https://developer.tessie.com/reference/get-drives)
- `GET /{vin}/consumption_since_charge` returns `distance_driven`, `battery_percent_used`, `battery_percent_used_by_driving`, `rated_range_used(_by_driving)`, `ideal_range_used(_by_driving)`, `energy_used` and `energy_used_by_driving` since `last_charge_at`. The difference between the total and `_by_driving` presumably covers idle, HVAC and phantom loss, but the spec does not say. No units are given. **[API reference]** — [Tessie Get Consumption](https://developer.tessie.com/reference/get-consumption.md)
- `GET /{vin}/battery` returns `battery_level` (decimal, e.g. 89.828), `battery_range`, `energy_remaining` (85.5), `lifetime_energy_used`, `pack_current`, `pack_voltage`, `module_temp_min/max` and `phantom_drain_percent`. No units are given. **[API reference]** — [Tessie Get Battery](https://developer.tessie.com/reference/get-battery.md)
- Tessie's docs index lists no route, navigation or trip-planning endpoint. Related endpoints are drives, driving path, battery, battery health, consumption, weather and share. **[API reference]** — [Tessie llms.txt index](https://developer.tessie.com/llms.txt)
- How Tessie computes efficiency: "Energy used comes from the change in battery state of charge, multiplied by battery capacity", and capacity is an estimate. Until a charge of at least 5 kWh completes, Tessie uses the EPA default, then "learns the battery pack". Tessie notes that "Measuring true battery energy … isn't possible without using special lab equipment." **[official docs]** — [Tessie: About Driving Efficiency](https://help.tessie.com/article/59-driving-efficiency)

### Inferences
- **`energy_used` adds no information beyond ΔSoC.** It equals ΔSoC × Tessie's capacity estimate. The controller already works in SoC %, so the robust learned quantity is `rate = (starting_battery − ending_battery) / odometer_distance_km` in **% per km**. It automatically absorbs pack degradation, Tessie's capacity guess and the car's displayed-% buffer. `energy_used / (starting_battery − ending_battery) × 100` exposes Tessie's capacity estimate, useful as a sanity check. **[inference]**
- **Highway filter:** keep drives with `odometer_distance ≥ 30 km` and `average_speed ≥ 75–80 km/h` (call with `distance_format=km`), plus optionally `average_outside_temperature` bucketed into ≥ 25 °C and < 25 °C. Weight by distance, because short drives are dominated by 1% SoC quantisation (1% of a 75 kWh pack is about 0.75 kWh, up to about ±25% error on a 15 km drive). **[inference]**
- **Statistic:** use roughly the **P75–P80 of distance-weighted highway rates** rather than the median for the departure target. The median underestimates for a trip the owner has not driven at that speed. With fewer than about 5 qualifying drives (or fewer than about 300 km total), fall back to the seeded constant in §6. **[inference]**
- **Same-route history:** the drives endpoint's `origin_*`/`destination_*` radius filters can pull any previous Brisbane↔Coffs (or other repeat-destination) drives directly. These are the best predictor when they exist, because Tesla-recorded SoC deltas on that exact road include its wind, elevation and speed profile. Note that a drive interrupted by a Supercharger stop will appear as two drives. **[inference]**
- `phantom_drain_percent` (from `/battery`) can be used to add an idle-loss allowance between end of charging and departure. **[inference]**

### Gaps
- Not live-verified: actual units of `average_speed` when `distance_format=km`, decimal precision of `starting_battery`/`ending_battery` (integer in the sample), and whether a stop splits a drive.
- Tessie does not document whether `starting_battery` is `battery_level` or `usable_battery_level`. In cold weather these differ.

## 3. ABRP (A Better Route Planner / Iternio) API: availability to individuals, pricing, plan inputs/outputs, terms; ABRP telemetry via Tessie

### Takeaway
ABRP's **Planning API is a B2B product** with "setup costs and per-plan pricing", available by contacting ABRP. It is not a self-serve option for one homeowner's Worker. ABRP is now Rivian-owned (its terms link to rivian.com). Only the Telemetry API (which pushes data *into* ABRP) has free keys. No documented Tessie→ABRP feed was found, but ABRP links to Teslas directly. **Not recommended** as the controller's estimator, though ABRP stays useful to the owner for manual planning.

### Cited Findings
- Planning API: "Setup costs and per-plan pricing vary based on your integration needs and usage volume". It sits under the Business/B2B section with no self-serve key request process. Docs: Planning v2 at `api.iternio.com/swagger-ui/#/`, legacy v1 at `/resources/api/planning-v1`. The OAuth `get_plan` scope returns "the latest plan in condensed form (contact us for details)". **[official docs]** — [ABRP API Documentation](https://www.abetterrouteplanner.com/resources/api)
- Telemetry API: "Free API keys are available for integration". Keys are managed at the ABRP telemetry key page. **[official docs]** — [ABRP API Documentation](https://www.abetterrouteplanner.com/resources/api)
- The site footer's Terms of Use link goes to `rivian.com/legal/terms`. **[official docs]** — [ABRP Planning v1 page](https://www.abetterrouteplanner.com/resources/api/planning-v1)
- ABRP can link a Tesla for live data ("automatic fetching of SoC via the Tesla API"). Linking adds a key that appears in the car's Locks list. The article does not say whether Premium is required, and does not mention third-party apps. **[official docs]** — [ABRP: Live data via Tesla](https://abrp.featurebase.app/articles/8025463-live-data-via-tesla)
- Tessie's integrations page lists Home Assistant, TeslaMate, TeslaFi and others, but no ABRP push was found. HA's ABRP integration only *consumes* telemetry ABRP already has. **[official docs]** — [Tessie integrations](https://tessie.com/integrations); [HA ABRP integration](https://www.home-assistant.io/integrations/abrp/)
- Owners report ABRP plans can be more pessimistic than Tesla's: arrived at 34% vs 19% predicted, and 22% vs 10%. **[forum]** — [TMC: ABRP plan very conservative](https://teslamotorsclub.com/tmc/threads/abrp-plan-very-conservative.236279/)

### Inferences
- ABRP's consumer app could serve as a manual "what % do I need" oracle that the owner reads and types in as the target %, which tier 0 below already supports. **[inference]**

### Gaps
- The Planning v1/v2 reference did not render (JS-loaded), so the exact plan inputs (e.g. `initial_soc_perc`, `arrival_soc_perc`, `speed_factor_perc`, `ref_consumption`) and outputs (per-step arrival SoC) are **unverified**. They are listed from memory and should not be relied on.
- Actual Planning API prices and individual eligibility are not published.

## 4. TomTom EV routing (Calculate Route with electric consumption model / Long Distance EV Routing): free tier, inputs, outputs

### Takeaway
TomTom's **Calculate Route** accepts an electric consumption model: a speed→kWh/100 km curve plus auxiliary power, charge state and elevation/acceleration efficiencies. It returns `batteryConsumptionInkWh` for the route, using live traffic by default. The free tier is ample for a few calls per trip. **Long Distance EV Routing** adds charging stops and returns remaining charge at arrival. TomTom is the best self-serve "arbitrary destination" option for a Worker, but its answer is only as good as the consumption curve you supply. Seed that curve from §6 or the learned rate from §2.

### Cited Findings
- Electric consumption model parameters (Calculate Route): `vehicleEngineType=electric` + `constantSpeedConsumptionInkWhPerHundredkm`, a colon-delimited list of `speedKmh,kWhPer100km` pairs, 1–25 points, speed 0–255. All other consumption parameters require it. `currentChargeInkWh` + `maxChargeInkWh` (kWh). `auxiliaryPowerInkW` (kW, e.g. HVAC). `accelerationEfficiency`/`decelerationEfficiency` and `uphillEfficiency`/`downhillEfficiency` (paired, 0.01–1), **or** `consumptionInkWhPerkmAltitudeGain`/`recuperationInkWhPerkmAltitudeLoss` (kWh per 1000 m). `vehicleWeight` (kg, required if any *Efficiency is set). **[API reference]** — [TomTom Calculate Route common parameters](https://docs.tomtom.com/routing-api/documentation/tomtom-maps/common-routing-parameters)
- Response: with a consumption model, each summary includes `batteryConsumptionInkWh`, "The estimated electric energy consumption in kilowatt hours (kWh) using the Electric Consumption Model", which "includes the recuperated electric energy and can therefore be negative". `chargeMarginsInkWh` yields `reachableRouteOffsets`. The `traffic` parameter defaults to true ("Use all available traffic information during routing"). **[API reference]** — [TomTom Calculate Route common parameters](https://docs.tomtom.com/routing-api/documentation/tomtom-maps/common-routing-parameters)
- Long Distance EV Routing requires the consumption model plus a charging model. TomTom's SDK exposes `remainingChargeAtArrivalInkWh` on the EV route summary. **[API reference]** — [TomTom LDEVR docs](https://docs.tomtom.com/long-distance-ev-routing-api/documentation/tomtom-maps/long-distance-ev-routing); [TomTom SDK `remainingChargeAtArrivalInkWh`](https://developer.tomtom.com/assets/downloads/mapssdk/APIReferences/JavaDocRouting_2.4.602/com.tomtom.online.sdk.routing.ev.route/-summary/remaining-charge-at-arrival-ink-wh.html)
- TomTom's integration guide says the constant-speed curve describes driving with no acceleration or deceleration and no slopes, and that errors in it have large effects on the estimate. **[official docs]** — [TomTom consumption model integration](https://docs.tomtom.com/electric-vehicle/ev-routing/consumption-model-integration) (summarised in search results; page not fetched directly)
- Free tier. The current pricing page says Routing API "Free 20K monthly" and Long Distance EV Routing "Free 2.5K monthly", "no credit card needed". **[official docs]** — [TomTom pricing](https://docs.tomtom.com/pricing). This **conflicts** with the developer store's "Freemium: 2,500 free non-tile requests daily", which quotes paid rates of $0.75 per 1,000 for Routing and $6.00 per 1,000 for LDEVR. **[official docs]** — [TomTom developer store / pricing](https://developer.tomtom.com/pricing)

### Inferences
- Either free tier is far above the need (one to three calls per planned trip), so cost is effectively zero. **[inference]**
- Suggested seed curve for a Model Y LR AWD, interpolated from §6 battery-side figures: `60,10.5:80,12.5:90,14.5:100,16.0:110,17.8:120,20.4`. Pass `auxiliaryPowerInkW≈1.0` for summer A/C (an **unverified** assumption) and `currentChargeInkWh`/`maxChargeInkWh` from the learned capacity. Better: once enough drives exist, scale the whole curve by `learned_rate / seed_rate_at_avg_speed`. **[inference]**
- The destination needs geocoding (TomTom Search/Geocoding, a separate API) or owner-entered lat/lon. Distance alone (owner types "400 km") needs no routing call at all. **[inference]**
- TomTom adds value over a fixed rate mainly through **traffic-aware speeds and elevation**. On the mostly flat, sea-level-to-sea-level M1 coast route those effects are small, so for this owner's typical use TomTom is "nice to have". **[inference]**

### Gaps
- Not verified whether Calculate Route (as opposed to LDEVR) returns `remainingChargeAtArrivalInkWh`. The fetched reference only showed `batteryConsumptionInkWh`.
- The TomTom free-tier discrepancy (20K monthly vs 2,500 daily) is unresolved. Check the dashboard on sign-up.

## 5. Other routing options: Google Routes API, OpenRouteService/OSRM with elevation, others

### Takeaway
Google Routes gives distance and duration. Its eco-routing accepts `ELECTRIC` but reports energy only as **`fuelConsumptionMicroliters`** (electricity converted to fuel), with no kWh output, so it is only useful for distance and time. OpenRouteService and OSRM were not verified in this pass. HERE Routing v8 also has EV parameters and is a TomTom alternative (unverified detail).

### Cited Findings
- Google Routes eco-routing emission types are `DIESEL`, `GASOLINE`, `ELECTRIC` and `HYBRID`. For electric vehicles "the API converts electricity consumption to microliters of fuel", reported in `fuelConsumptionMicroliters`. No kWh output is documented. Australia (AU) is a supported eco-routing region. **[official docs]** — [Google Routes eco-friendly routes](https://developers.google.com/maps/documentation/routes/eco-routes)
- HERE documents "Calculate a route with a minimum arrival charge" for EV routing. **[official docs]** (title only, not fetched) — [HERE Routing v8 min-charge](https://docs.here.com/routing/docs/routing-v8-calculate-route-min-charge)
- NREL publishes RouteE, a route energy prediction model. **[official docs]** (not fetched) — [NREL RouteE](https://www.nrel.gov/transportation/route-energy-prediction-model)

### Inferences
- For a Worker, the simplest useful split is: distance from the owner (typed km), or one TomTom Calculate Route call that returns distance *and* energy. Google adds nothing TomTom does not. **[inference]**
- Elevation correction: if a routing engine returns total ascent and descent (ORS reportedly can, **unverified**), a physics term `E_climb ≈ m·g·ascent / 3.6e6 kWh × (1/η_up)` minus regen on descent can be added. For a ~2.1 t car, 100 m of net climb ≈ 0.57 kWh before efficiency losses, under 1% SoC per 100 m. Brisbane and Coffs Harbour are both coastal, so net elevation is about zero. **[inference]**

### Gaps
- OpenRouteService and OSRM elevation support, licensing, and free limits were not researched in this pass.
- Google Routes free quota and pricing were not checked.

## 6. Fixed-rate rule of thumb: realistic Model Y LR consumption at 100–110 km/h in mild/warm Australian conditions, usable capacity, and sensitivities

### Takeaway
Use battery-side consumption of about **160 Wh/km at 100 km/h, about 180 Wh/km at 110 km/h with A/C, and about 205 Wh/km as a conservative figure** (120 km/h, or 110 km/h into a headwind or rain). Speed is the dominant variable: 90 to 120 km/h raises consumption by about 38–40%. Usable capacity for AU Model Y LR variants is **uncertain, roughly 75–79 kWh (EV Database, EU spec)**. Later AU cars may have a larger pack (84.85 kWh per Korean certification, gross or usable unclear). Do not hard-code it: learn % per km (§2). **Brisbane→Coffs Harbour (~385–393 km) at 100–110 km/h sits right at the edge of a single 100% charge with a 10% arrival buffer**, so a short en-route Supercharger stop is the robust plan.

### Cited Findings
**Usable capacity (AU variants)**
- Model Y Long Range AWD (Juniper), ordered Feb–Oct 2025 (EU listing): nominal 78.1 kWh, **usable 75.0 kWh**, 4,416 LG "5L" cylindrical NMC cells, unladen 2,072 kg (EU), WLTP 586 km (TEL) / 533 km (TEH). **[3rd-party DB]** — [EV Database: Model Y LR AWD (Juniper)](https://ev-database.org/car/3104/Tesla-Model-Y-Long-Range-AWD)
- Model Y Premium AWD (Juniper successor listing; EV Database shows "Available since October 2026", EU markets only): nominal 82.0 kWh, **usable 79.0 kWh**, LG "5M" cells, WLTP 622 km (TEL) / 600 km (TEH). **[3rd-party DB]** — [EV Database: Model Y Premium AWD](https://ev-database.org/car/3843/Tesla-Model-Y-Premium-AWD)
- Australia, 14 Jul 2025: the dual-motor Long Range got a larger battery, "expanded from 81.65kWh to 84.85kWh" according to Tesla Korea certification data shared on X. Gross vs usable is not stated. AU WLTP is "600km … up from 551km". The move to LG 2170 cells is per "previous overseas reports" only. **[press]** — [CarExpert](https://www.carexpert.com.au/car-news/2025-tesla-model-y-gets-range-boost-new-colour-in-australia)
- The capacity figures above **conflict** (EV DB says 78.1/82.0 kWh nominal; Korean certification as reported by CarExpert says 81.65/84.85 kWh). Tesla AU's spec page could not be fetched (HTTP 403).

**Highway consumption**
- EV Database, Juniper LR AWD: Highway Mild **176 Wh/km** (425 km), Highway Cold 231 Wh/km (325 km), Combined Mild 143 Wh/km, overall 165 Wh/km. Assumptions: highway = constant 110 km/h, mild = 23 °C with no A/C, cold = −10 °C with heating. **[3rd-party DB]** — [EV Database 3104](https://ev-database.org/car/3104/Tesla-Model-Y-Long-Range-AWD)
- EV Database, Premium AWD: Highway Mild **178 Wh/km** (445 km), Highway Cold 229 Wh/km, overall 166 Wh/km. **[3rd-party DB]** — [EV Database 3843](https://ev-database.org/car/3843/Tesla-Model-Y-Premium-AWD)
- Bjørn Nyland range test, Made-in-China Model Y LR AWD, summer. Stock 19" with aero caps: **90 km/h 142 Wh/km (493 km), 120 km/h 201 Wh/km (348 km)**, about 27% less range and 38% more consumption at 120. On 18" wheels: 90 km/h 148 Wh/km, 120 km/h 206 Wh/km. Removing the aero caps cost about 3% of range. The InsideEVs write-ups disagree slightly on the 18" range at 120 km/h (340 vs 359 km). **[measured data]** (via press) — [InsideEVs](https://insideevs.com/news/531104/bjorn-range-mic-tesla-modely/)
- Bjørn, same car in cold weather (stock 19"): 90 km/h 155 Wh/km, 120 km/h 214 Wh/km. **[measured data]** (via press) — [InsideEVs cold test](https://insideevs.com/news/581011/mic-tesla-modely-cold-range-test/)
- On the same corridor (M1/Pacific Hwy), a Model Y **RWD** drove Coffs Harbour→Sydney→Coffs Harbour in 2024: 1,145 km, about 175 kWh, **about 15.3 kWh/100 km (153 Wh/km)**, A/C on throughout, Autosteer about 90% of the time, speeds not stated, two charging stops at Raymond Terrace totalling about 50 min. These are owner-reported figures. **[measured data]** (single owner) — [EV Curve Futurist](https://evcurvefuturist.com/?p=463)
- Brisbane→Coffs Harbour road distance is about 384–393 km, roughly 3 h 45 min to 4 h 34 min via the Pacific Motorway (M1), depending on source and start point. **[press/travel guides]** — [distancefrom.co](https://distancefrom.co/distance/brisbane-to-coffs-harbour/); [Travellers Autobarn](https://www.travellers-autobarn.com.au/blog/brisbane-to-coffs-harbour-road-trip); [Pretraveller](https://pretraveller.com/australian-2wd-road-trips-sydney-to-brisbane-part-2-of-2/)

### Inferences
- **Speed interpolation:** linear between Bjørn's 90 and 120 km/h points gives about 172–177 Wh/km at 105 km/h and about 181–187 at 110 km/h. That agrees with EV Database's 176–178 Wh/km at a constant 110 km/h, 23 °C, no A/C. Aero drag grows with v², so the true curve sits slightly below linear in the middle. **[inference]**
- **Brisbane summer HVAC:** EV DB "mild" excludes A/C. On a 30 °C+ day assume roughly 0.5–1.5 kW of cabin cooling, which is about 5–15 Wh/km at 100 km/h. This figure is **unsourced, so treat it as an assumption to be replaced by learned data**. **[inference]**
- **Working rates (battery-side, LR AWD, Brisbane conditions):** optimistic 160 Wh/km (100 km/h, calm, mild); central 180 Wh/km (105–110 km/h, A/C); conservative 205 Wh/km (120 km/h-equivalent: headwind, rain, roof box, or a heavy load). As % per km on a 75 kWh usable pack: 0.213 / 0.240 / 0.273 %/km. On 79 kWh: 0.203 / 0.228 / 0.259 %/km. **[inference]**
- **Brisbane→Coffs worked example (390 km):** trip energy is 62.4 / 70.2 / 80.0 kWh, which is **83% / 94% / 107%** of a 75 kWh pack and 79% / 89% / 101% of a 79 kWh pack. Adding a 10% arrival buffer gives **93% / 104% / 117%** (75 kWh) or 89% / 99% / 111% (79 kWh). Conclusion: even the central case needs 100% (and only works on the larger pack). The controller should flag this trip as "charge to 100% (raise your limit) **and** expect one short en-route Supercharger stop". It should not promise a non-stop arrival. **[inference]**
- **Elevation:** both endpoints are coastal (net climb about zero), and the M1 has only modest grades, so the elevation term is small compared with speed and wind. Not quantified from a source. **[inference]**
- **Wind/rain:** unquantified here. Fold them into the conservative factor rather than modelling them. **[inference]**
- Wh/km figures from car trip meters and EV DB are **battery-side** (excluding charging losses), which is the correct basis for SoC math. Wall-side figures run higher and must not be used. **[inference]**

### Gaps
- Not found: authoritative usable capacity for 2025–2026 **AU-delivered** Model Y LR/Premium AWD. Tesla AU's page returned 403, and EV DB lists only EU markets. Resolve empirically by checking Tessie's `energy_used/ΔSoC` on the owner's car.
- Not found: an AU-specific measured Model Y LR **AWD** highway efficiency at 100–110 km/h in summer. The data used comes from Norway (Bjørn), an EV DB model, and an RWD owner on the same corridor.
- Not found: a quantified A/C draw for Model Y in 30 °C+ conditions.

## 7. Formula recommendation, safety margins, round trips and en-route charging

### Takeaway
Compute the departure target in **SoC %** from a learned highway rate in % per km, apply a trip-energy margin and an arrival buffer, then clamp to 100%. **Never set the car's limit.** If the required SoC is above the car's own limit, alert the owner to raise it. If it cannot be reached by departure from free or solar energy, offer the opt-in paid top-up. Treat Tesla's `active_route_energy_at_arrival` as an optional morning cross-check and TomTom as an optional destination-aware refinement.

### Cited Findings
- The car's charge limit is the single source of truth for target SoC, and the controller never removes the car's own backstops (project invariants 2–3). **[official docs]** (project) — [CLAUDE.md](../../../../CLAUDE.md)
- Speed changes between 90 and 120 km/h move consumption by about 38–40% (Bjørn), and owners report 10–15 extra battery-% per leg from driving about 80 instead of 65 mph. **[measured data]** — [InsideEVs](https://insideevs.com/news/531104/bjorn-range-mic-tesla-modely/); **[forum]** — [TMC](https://teslamotorsclub.com/tmc/threads/navigation-battery-prediction-doesnt-factor-in-my-driving-habits.147004)
- Tesla's planner has missed by about 8 SoC points on a single AU leg (49% predicted vs 41% actual). Owners use at least 6% displayed arrival as a minimum when leaving chargers. **[forum]** — [TMC Bathurst–Auburn](https://teslamotorsclub.com/tmc/threads/weird-prediction-from-bathurst-to-auburn.308623/post-7757282); [TMC 6% thread](https://teslamotorsclub.com/tmc/threads/dont-leave-unless-it-shows-6-or-more-arrival.146662/)

### Inferences
**Recommended approach, in tiers (all [inference])**
0. **Target % entered by the owner:** `required = target%`. No estimation needed.
1. **Distance entered (default):**
   `required% = clamp( B + D_km × r × (1 + M) + I , 0, 100 )`, then `effective_target = min(required%, car.charge_limit_soc)`. Raise an alert if `required% > charge_limit_soc` or `required% ≥ 100` (an en-route charge is needed).
   - `r` = learned highway rate in **% per km**: P75–P80 of distance-weighted Tessie highway drives (§2), preferring same-route drives if they exist. Before enough data exists, use the seed **0.24 %/km** (180 Wh/km ÷ 75 kWh). On a hot day (forecast ≥ 30 °C) or with an announced load (roof box, towing), use the conservative **0.275 %/km**.
   - `M` = trip-energy margin: **+10%** with a learned `r`, **+15%** with the seed constant.
   - `B` = arrival buffer: **10%** by default, **15%** for an unfamiliar or remote destination with sparse chargers. This exceeds the about-6% minimum owners use at chargers, to cover planner and model error.
   - `I` = idle allowance between end of charging and departure: about `phantom_drain_percent/day × days` plus Sentry if enabled. Usually under 1–2% overnight. Preconditioning while plugged in draws from the wall, not the pack.
2. **Destination entered:** geocode the destination, call TomTom Calculate Route with the electric consumption model (curve seeded from §4, scaled to the learned `r`), and use `D_km` and `batteryConsumptionInkWh`. Convert to % using the learned capacity (`energy_used/ΔSoC` from Tessie), then apply the same `B`, `M` and `I`. Fall back to tier 1 if TomTom fails, so the feature degrades to "slightly suboptimal" (invariant 2).
3. **Tesla cross-check (optional):** on departure morning, if the car is awake and `active_route_destination` is set, compute `tesla_required = B + (battery_level − active_route_energy_at_arrival)` and alert if it exceeds the plan. Never use it to lower the plan.

**Round trips and en-route or destination charging**
- No charging until home: `D = 2 × one-way` (plus any local driving at the destination). For Coffs, that is about 780 km, far beyond one charge, so the feature should say so.
- Charging at the destination or en route: size only to the **first planned charge point**: `D = km to first charger`, with `B` kept at ≥ 10% because charger outages happen. For Brisbane→Coffs, a target of about 90–100% plus one top-up stop is the practical answer. A plan that relies on arriving at 0–5% is never acceptable.
- Learned `r` already includes pack degradation and the car's displayed-% semantics, so there is no separate degradation term. Keep the 10–15% `M`, because per-trip variance (speed, wind, rain, A/C) is larger than the estimation error.

**Worked example (Brisbane→Coffs, 390 km, seed rate, no history)**
`10 + 390 × 0.24 × 1.15 + 1 ≈ 118.6%` → clamp to 100% → flag "needs 100% limit **and** one en-route stop". With a learned r of 0.22 %/km and M = 10%: `10 + 94.4 + 1 ≈ 105%` → same verdict. A 200 km trip at the seed rate: `10 + 55.2 + 1 ≈ 66%`.

### Gaps
- No authoritative source was found for the "10–20% arrival buffer" convention, and ABRP's default arrival SoC is unverified. The 10%/15% values above are engineering judgement, informed by the about-6% minimum owners use and the about-8-point planner misses reported.
- The margins should be re-tuned once the owner has logged a few real highway trips. Compare `required` with the actual `ending_battery` and log every decision's inputs, per the project's decisions-table convention.
