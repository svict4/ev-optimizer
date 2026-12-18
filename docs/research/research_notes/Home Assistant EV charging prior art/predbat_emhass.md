# Predbat (springfall2008/batpred) and EMHASS (davidusb-geek/emhass) as prior art for EV "ready by" planning, house-battery protection and inverter control

Researched 2026-12-18. Both repos were cloned and read at these commits, and the code and doc links below point to them:
Predbat `b8d0eda` (2026-12-15, v10.0.3); EMHASS `175921d` (2026-12-18, a commit after release v0.20.0).
The docs files in each repo are the sources of the published sites
(springfall2008.github.io/batpred and emhass.readthedocs.io).

Each claim carries a verification tag:
**[SRC]** read in the source code, **[DOCS]** official project docs (as committed), **[README]** a README or repo landing page,
**[FORUM]** a forum post or GitHub issue/discussion, **[SNIPPET]** seen only in a search-result snippet and not opened, **[INF]** my inference.

Code and doc links are pinned to those commits, with line anchors, so they stay valid as the repos move on.

## Predbat: how does car charging planning work (ready time, smart slots, slot sensor, from-battery hold, load-history exclusion, limit/SoC/size, Octopus Intelligent, multiple cars)?

### Takeaway
Predbat-led car planning is a simple greedy heuristic that runs before the battery optimiser and separately from it. It takes the tariff's low-rate windows before one daily "ready time" (default 07:00, shared by all cars), cheapest first, at a fixed charger kW, until `car_charging_limit` is reached. The resulting slots become a fixed load in the battery plan and a `binary_sensor.predbat_car_charging_slot` that the user's own automation (or one of five supported chargers) uses to start and stop charging. With `car_charging_from_battery` Off, Predbat stops the battery from feeding the car by **writing to the inverter**: it sets the discharge rate to 0, or a timed discharge pause, and/or moves the reserve to the current SoC +1%. It never plans the home battery as a deliberate *source* for the car.

### Cited Findings
- [DOCS] `num_cars` must be set correctly even if Octopus controls charging, "or else Predbat could start discharging your battery when the EV is charging". `car_charging_exclusive` marks cars that share one charger, so only one charges at once. — [car-charging.md L20-27](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L20)
- [DOCS] `car_charging_plan_enable` (default true): with `car_charging_from_battery` Off, Predbat holds the battery during a *planned* slot. If nothing actually starts the charger, "the battery is held for a charge that never comes and the house imports from the grid instead". Setting it false plans no slots, but still holds while `car_charging_now` reports charging. — [car-charging.md L37-50](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L37)
- [DOCS] Load-history exclusion: `switch.predbat_car_energy_reported_load` (default On = charger inside the CT clamp) and `switch.predbat_car_charging_hold` (default On) strip car energy out of the historical house load. The source is `car_charging_energy`, a daily-resetting kWh sensor (or a list of them, which can also exclude other loads such as a heat pump). Without one, any load above `input_number.predbat_car_charging_threshold` (default 6 kW) counts as car, and `car_charging_rate` is subtracted. Users without an EV must turn the hold off, or the plan loses real load. — [car-charging.md L62-140](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L62)
- [DOCS] `car_charging_now` (an on/off sensor, or a power sensor where ≥500 W counts as charging): while it reports charging, Predbat applies "Hold for car" within about 15 s rather than at the next 5-minute cycle. It "never adds a charging slot of its own", so a manually started charge is held for but not extended. — [car-charging.md L269-284](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L269)
- [DOCS] Car inputs: `car_charging_battery_size` defaults to 100 kWh; `car_charging_limit` (a % sensor, "If you don't specify a sensor Predbat will default to 100%"); `car_charging_soc` (a % sensor, default 0%); and an optional `car_charging_max_rate` cap for the on-board charger. — [car-charging.md L296-330](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L296)
- [DOCS] Without a car SoC sensor, Predbat can track the car's kWh itself (`input_number.predbat_car_charging_manual_soc_kwh`) from the charger's energy and a plugged-in sensor. The tracked value resets to 0 ten minutes after unplugging. — [car-charging.md L793-813](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L793)
- [DOCS] `select.predbat_car_charging_plan_time`, `switch.predbat_car_charging_plan_smart` and `input_number.predbat_car_charging_plan_max_price` are "single settings shared by all cars, so every car is planned to be ready by the same time". Each car gets its own `binary_sensor.predbat_car_charging_slot_N` and `predbat.car_soc_N` / `predbat.car_soc_best_N`. — [car-charging.md L364-380](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L364)
- [SRC] The ready-time entity is a `select` over `OPTIONS_TIME`, default `"07:00:00"`, a daily wall-clock time (there is no date and no per-weekday value). — [config.py L1473-1480](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/config.py#L1473)
- [DOCS] Predbat-led mode: `plan_smart` On uses the cheapest slots before the charge-by time. Off uses the low-rate slots in time order. "Low-rate" means below `input_number.predbat_rate_low_threshold`, which is auto-derived from future rates by default. `plan_max_price` = 0 disables the price cap. Predbat sets `binary_sensor.predbat_car_charging_slot`, and "you will need to write a Home Assistant automation based upon this sensor to control when your car charges". — [car-charging.md L817-875](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L817)
- [SRC] `plan_car_charging(car_n, low_rates)`:
  - With smart on, windows are sorted by price; otherwise they are taken in time order.
  - The ready time is parsed as `%H:%M:%S`. It falls back to 07:00 if invalid, and rolls to tomorrow if it is earlier than now.
  - Each window is clipped to [now, ready] and skipped if its price is above `max_price`.
  - Energy per window is `car_charging_rate × hours × car_charging_loss`. The loop stops when `car_soc + 0.1 ≥ car_charging_limit`, and the last window is shortened to the needed length (rounded to 5 min).
  - Slots are returned in time order with `kwh`, `average` price and `cost`.
  — [plan.py L7146-7234](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/plan.py#L7146)
- [SRC] The car planner gets `self.low_rates_tariff`: windows from `rate_scan_window(self.rate_import, …, self.rate_import_cost_threshold, …)`. It runs only when the car is plugged in (`car_charging_planned`) or charging (`car_charging_now`), and is skipped for cars whose slots Octopus Intelligent supplies. — [fetch.py L2095-2130](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/fetch.py#L2095), [fetch.py L3936](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/fetch.py#L3936)
- [DOCS] `switch.predbat_car_charging_from_battery`: when On, "the car can drain the home battery, Predbat will manage the correct level of battery accordingly". When Off, "home battery discharge will be prevented when your car charges… achieved by setting the battery discharge rate to 0 during car charging and to the maximum otherwise". The docs say to use it only if Predbat knows the car's plan. It has no effect when the charger is outside the CT clamp. — [car-charging.md L1000-1007](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L1000)
- [SRC] The hold in `execute_plan`:
  - Conditions: `set_charge_window` is on and `car_charging_from_battery` is off. Then for each car, either `car_charging_now` is true, or now is inside the car's first slot with kWh > 0, not cancelled for export, and the car is below its limit.
  - Action on inverters with a timed pause: `adjust_pause_mode(pause_discharge=True)`.
  - Action otherwise: `discharge_rate = 0`, plus (if `set_reserve_enable`) `adjust_reserve(hold_reserve_percent(…, no_discharge=True))`, which is SoC% + 1 on most inverters.
  - It is skipped while that inverter is force-exporting. On inverters without a timed pause it is deferred while the inverter is grid-charging (comments cite GivEnergy issues #5419 and #3899).
  — [execute.py L1329-1395](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/execute.py#L1329), [execute.py L62-82](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/execute.py#L62)
- [SRC] In the prediction model, any step with car load and from_battery off sets the battery discharge rate to 0, so the plan assumes the car and the house run from grid/PV during car slots. — [prediction.py L1046-1050](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/prediction.py#L1046)
- [DOCS] `switch.predbat_car_charging_cancel_for_export` (default Off) lets an export cancel a car slot. The cancelled car energy is valued at 1.1 × the highest base import rate, so in practice "only an exceptional export, such as a saving session, wins". `input_number.predbat_car_charging_cancel_export_rate` lowers that bar, with a warning that the car "may miss charge it needs before it leaves". — [car-charging.md L880-997](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L880)
- [DOCS] Octopus-led (Intelligent Octopus Go) mode: Predbat reads the dispatches, ready time and charge target from Bottlecap Dave's Octopus Energy integration or from its own "Octopus direct" API client.
  - It builds the car plan from the dispatches and caps them with `octopus_slot_max` (12 half-hours per midday-to-midday period, shared across cars).
  - It checks that the car really charges in each dispatch (`switch.predbat_octopus_intelligent_dynamic`): from 3 minutes in, after 2 minutes of not charging, it cancels that dispatch and the battery hold.
  - Multiple Intelligent-enrolled cars are supported, one sensor per car.
  — [car-charging.md L149-170](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L149), [car-charging.md L612-700](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging.md#L612)
- [DOCS] Solar: "Predbat plans car charging from energy rates. It will not start your car because the sun came out." Instead it publishes `predbat.solar_surplus_power` (kW a load could take "without importing or draining the battery") for user automations. — [car-charging-solar.md L1-10](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/car-charging-solar.md#L1)
- [DOCS] Direct charger control exists only for the GivEnergy EV charger, Ohme, myenergi Zappi, Wallbox and Hypervolt, each opt-in via a `*_control` flag. — [ev-chargers.md L324-342](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/ev-chargers.md#L324)
- [DOCS] Tesla support is only a note that the alandtse/tesla HA integration "can be used to extract the car's current SoC and Charge limit. Also can be used to control the cars charging with an automation linked to the Predbat slot sensor". — [devices.md L271-283](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/devices.md#L271)

### Inferences
- [INF] Predbat has no departure-specific "target % / trip km" input. Its "ready by" is one daily time shared by all cars, and the target is always the car's own limit sensor. This matches this repo's invariant 3 (the car's charge limit is the source of truth), but gives nothing for "+N km by 07:30 tomorrow only".
- [INF] The car plan is grid-tariff-driven. On this site it would put the car into the 11:00–14:00 free window (or another low-rate band). It would never choose a morning "battery → car" transfer, because morning is not a low-rate window and the car planner never treats the home battery as a source. The pre-11:00 battery dump that is this controller's core behaviour has no equivalent in Predbat.
- [INF] Predbat's from-battery hold is a direct precedent for a future local-control "car hold". On a FoxESS without a timed pause it amounts to writing `minSocOnGrid` = SoC+1% (and a force-discharge power of 0, which is likely inert in Self-Use) while the car charges, then restoring the reserve. This repo deliberately does the opposite (it *wants* the battery to feed the car and never writes the inverter).
- [INF] Predbat controls the car only with on/off slots at a fixed `car_charging_rate`. There is no amp modulation in the planner, so it cannot express "spread the surplus at 7 A until 11:00" (GLIDE / `carRoomW` here). Surplus tracking would be a separate user automation on `predbat.solar_surplus_power`.
- [INF] Predbat's load-history car exclusion is the same idea as this repo's nightly charge-history removal (and the TeslaFi spike-dropping fallback, `spikeSlots`). Its 6 kW threshold fallback is close to the spike heuristic.

### Gaps
- I did not read the Octopus-led code paths (dispatch parsing, `octopus_slot_max` accounting); only the docs. They are not relevant to Australia.
- I did not read exactly how `rate_low_threshold` auto-derivation treats a 0 c/kWh window next to flat rates, so whether 11:00–14:00 would always be classed "low" is unverified (it very likely is: [INF]).
- I could not confirm whether Predbat-led charging works with the HA Tessie integration (the docs only name alandtse/tesla). Any HA integration exposing SoC/limit sensors and a charge switch should work through the slot-sensor automation [INF].

## Predbat: how does it protect house energy (best_soc_keep, best_soc_min, reserve) and does it have an outage/backup reserve?

### Takeaway
House protection in Predbat is cost-based. `best_soc_keep` is a *soft* penalty, `best_soc_min` is a hard minimum for charge targets, and `set_reserve_min` (min 4%) is the reserve written to the inverter. Outage protection is manual (raise `set_reserve_min`) or automatic only through a Meteo-Alarm weather feed, which is European. There is no time-of-day "don't discharge before 05:30" construct, and no forecast-load-until-a-time reserve like this repo's.

### Cited Findings
- [DOCS] `input_number.predbat_best_soc_keep`: an absolute kWh level the plan "will try to keep the battery above". It is "a soft constraint": the plan is charged shortfall × import rate × `best_soc_keep_weight` (default 0.5) per hour below it. It fades in over the first 4 hours of the plan, except once a forced export has started. The docs recommend 0 kWh or "reserve plus 0.3-0.5kWh". — [customisation.md L424-436](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/customisation.md#L424)
- [DOCS] `input_number.predbat_best_soc_min` (expert, default 0): the minimum charge level for each charge slot and the minimum force-export level. — [customisation.md L438-440](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/customisation.md#L438)
- [DOCS] `input_number.predbat_set_reserve_min`: the reserve % written to the inverter, default and minimum 4. "If you want to pre-prepare the battery to retain extra charge in the event of a high likelihood of a grid power outage such as storms predicted, you can increase set_reserve_min… and then change it back afterwards". It is "not used in planning battery charging". — [customisation.md L614-627](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/customisation.md#L614)
- [DOCS] Weather alerts: Predbat can read the Meteo-Alarm feed and, for matching events, "keep your battery at the percentage level specified by keep (default 100%)". This is "a much stronger version of best_soc_keep but only for that time period". The example feed is the UK Meteo-Alarm Atom feed. — [apps-yaml-advanced.md L435-470](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/apps-yaml-advanced.md#L435)
- [DOCS] There are manual per-slot overrides: `select.predbat_manual_freeze_charge` ("the battery will not discharge and will hold at the current level"), `manual_demand`, `manual_charge`, `manual_import_rates`/`export_rates` (selectable for the next 48 h; they do not repeat). — [customisation.md L1001-1017](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/customisation.md#L1001)
- [SRC] The car hold's reserve write uses `hold_reserve_percent(...)` = target+1% on most inverters. A Powerwall (which grid-charges up to a reserve above SoC) uses SoC rounded down instead. — [execute.py L62-82](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/execute.py#L62)

### Inferences
- [INF] Predbat's model differs from this repo's. This repo reserves forecast house energy until 11:00 (×1.3) *on top of* `minSocOnGrid`, with that reserve shrinking through the morning. Predbat instead optimises cost over a ~48 h horizon and protects the house only through a soft keep penalty and the inverter reserve. Its battery can legitimately run down to the reserve whenever the cost model says that is cheapest.
- [INF] The design rule "nothing into the car before ~05:30 so the house survives an overnight outage" has no direct Predbat feature. The nearest equivalents are (a) an HA automation that keeps `car_charging_from_battery` Off until 05:30, (b) manual freeze-charge slots, or (c) a time-varying `best_soc_keep` driven by automation.
- [INF] Meteo-Alarm does not cover Australia. A Bureau of Meteorology warning feed would need a custom template or automation to raise `set_reserve_min`.

### Gaps
- No Predbat equivalent of "grid offline → stop the car immediately" was found in the docs searched. I did not search the code for a grid-loss handler.

## Predbat: what FoxESS support exists (integration used, what it writes, H3 three-phase issues)?

### Takeaway
There are two paths. (1) A community Modbus template on top of nathanmarlor/foxess_modbus, which drives the HA `select.foxess_work_mode` (Force Charge / **Back-up** / Self Use / Force Discharge / Feed-in First) plus force-charge/discharge power and `min_soc_on_grid`. (2) Predbat's own built-in Fox **Cloud** component, which uses the same FoxESS Open API this repo uses. It writes the inverter **scheduler** (work-mode groups carrying `fdSoc`, `maxSoc`, `fdPwr`, `minSocOnGrid`) and settings such as MinSocOnGrid and ExportLimit. Both paths write to the inverter continuously. No H3-specific Predbat issue was found. One July 2026 forum report blames the Modbus path for putting a KH7 into "Backup" mode.

### Cited Findings
- [DOCS] The inverter table lists "Fox" → foxess_modbus with the `fox.yaml` template, and "Fox Cloud" → "Predbat" (built-in) with `fox_cloud.yaml`. — [inverter-setup.md L47-48](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/inverter-setup.md#L47)
- [DOCS] The Fox Modbus template was contributed by @PeterHaban (ECS4100h7, UK Octopus Cosy). It "runs off the work modes and charge/discharge rates" and needs helper template sensors. Fox Cloud "requires a battery that supports the scheduler mode". — [inverter-setup.md L408-457](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/inverter-setup.md#L408)
- [SRC/template] Fox Modbus mapping:
  - `charge_start_service` sets `select.foxess_work_mode` to "Force Charge"; `charge_freeze_service` to **"Back-up"** ("does not exist on older firmware versions"); `charge_stop_service` to "Self Use".
  - `discharge_start_service` sets "Force Discharge"; `discharge_freeze_service` sets "Feed-in First".
  - `charge_rate`/`discharge_rate` are `number.foxess_force_charge_power`/`force_discharge_power`; `reserve` is `number.foxess_min_soc_on_grid`.
  - The template also documents that Fox does not auto-calibrate and should reach 100% at least weekly.
  — [templates/fox.yaml L60-150](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/templates/fox.yaml#L60)
- [SRC] Inverter capabilities:
  - `FoxESS` (Modbus): `has_reserve_soc: True`, `has_timed_pause: False`, `has_target_soc: False`, `support_charge_freeze`/`support_feedin_first: True`, `can_span_midnight: True`.
  - `FoxCloud`: charge/discharge enable times and target SoC True, `can_span_midnight: False`, `target_soc_used_for_discharge: True`.
  - A comment notes that FoxESS "Feed-in first" does not hold SoC flat: PV above the export limit still charges the battery (#4207).
  — [config.py L2436-2503](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/config.py#L2436)
- [SRC] The Fox Cloud component is a "Cloud API client for Fox ESS inverters with scheduler-based charge/discharge control. Manages work mode scheduling (SelfUse, ForceCharge, ForceDischarge, Feedin)". Settings handled: `ExportLimit, MaxSoc, GridCode, WorkMode, MinSoc, MinSocOnGrid`. — [fox.py L10-15, L91-92](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/fox.py#L10)
- [SRC] Scheduler writes always keep a baseline group across the day (default `SelfUse`). Every group carries `fdSoc`, `maxSoc`, `fdPwr` and `minSocOnGrid` = the reserve. EVO-series devices (productType "812") must use the v2/v3 scheduler API because v1 returns errno 41200. The code notes that errno 41200 "doubles as a transient rate-limit code". — [fox.py L132-139, L279-321](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/fox.py#L132)
- [SRC] "The Fox scheduler read is eventually consistent". Confirmed live on an EVO 10-5-H: a write succeeded, a read 3 s later still returned the old schedule, and one 18 s later returned the new one. Predbat treats disagreeing reads within 60 s of its own write as stale. — [fox.py L78-89](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/fox.py#L78)
- [SRC] Endpoints used include `/op/v1/device/real/query`, `/op/v0/device/setting/get|set`, `/op/v0/device/battery/forceChargeTime/get|set`, `/op/v0/device/detail` and `/op/v0/device/report/query`. — [fox.py L957-1358](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/fox.py#L957)
- [SRC] Fox Cloud auth supports a personal API key or `auth_method: oauth` via an OAuth mixin (provider "fox_ess"). The Teslemetry docs say OAuth is "handled for you by predbat.com - the same way the Fox integration works". — [fox.py L495](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/fox.py#L495), [components-inverters.md L607](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/components-inverters.md#L607)
- [DOCS] Fox Cloud polls live data every 300 s by default (60–1800 s). "Fox Cloud itself only receives new data from the inverter about every 5 minutes… a reading can be close to 10 minutes old". Predbat logs its own API usage and "stops retrying failed requests while that rate is above 60 an hour". — [components-inverters.md L551-561](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/components-inverters.md#L551)
- [DOCS] With `fox_automatic: true`, the model sets `inverter_hybrid`: "on for an H1, H3 or KH". — [components-inverters.md L540](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/components-inverters.md#L540)
- [FORUM] FoxESS Community, "Predbat forcing KH7 inverter into Backup mode" (2026-07-07 to 07-18): Predbat in FrzChrg put the KH7 into Backup, and switching back to Self-Use reverted immediately. The user blamed foxess_modbus's handling of Force Charge. There was no resolution; the only workaround was Predbat read-only mode. — [foxesscommunity.com p=17783](https://foxesscommunity.com/viewtopic.php?p=17783)
- [FORUM] HA Community (April 2026), "Controlling Fox ESS KH7 inverter from HA/Predbat": a reply recommends foxess_modbus ("no cloud!") over the cloud-API integration, which has slower refresh and "the API server is often down". — [community.home-assistant.io](https://community.home-assistant.io/t/controlling-fox-ess-kh7-inverter-from-ha-predbat/1005076)
- [README] foxess_modbus supports H1/AC1/AIO-H1, **H3 (incl. AC3, AIO-H3), H3 PRO**, KH, Kuara H3 and others. It needs a Modbus-to-Ethernet or Modbus-to-USB adapter wired to the inverter. "Depending on your inverter model, you can also set charge periods, work mode, min/max SoC", and it offers a raw Modbus write service. The README does not mention Predbat. — [nathanmarlor/foxess_modbus](https://github.com/nathanmarlor/foxess_modbus)
- [SNIPPET] foxess_modbus discussion #685, "H3-Pro Modbus Connection Issues": a connection is made, then times out after about a minute (not opened). — [foxess_modbus discussions/685](https://github.com/nathanmarlor/foxess_modbus/discussions/685)

### Inferences
- [INF] The KH7 "Backup mode" report is most likely Predbat's own Modbus-template mapping (charge freeze / hold → `select.foxess_work_mode = "Back-up"`) working as designed, not a foxess_modbus bug. Anyone using the Modbus template on a 15 kW H3 should expect Predbat to cycle work modes, including Back-up, through the day.
- [INF] Predbat's Fox Cloud component is the most directly reusable *reference* for this repo's FoxESS client (endpoint list, v1/v2/v3 scheduler quirks, read-after-write staleness, the errno 41200 ambiguity, 5-minute upload cadence). Its licence (see deployment) forbids copying code, but its documented behaviour is useful.
- [INF] Running Predbat on this site means giving up the "controller never writes inverter settings" invariant. Predbat's whole control model is writing work mode, reserve and charge windows.

### Gaps
- I found no Predbat GitHub issue specific to FoxESS H3 / three-phase. The GitHub API was not reachable from this session, so I could not do a structured issue search; one web search surfaced none.
- I did not verify whether foxess_modbus's H3 "work mode" select actually offers "Back-up" and "Feed-in First" on H3 firmware, or whether it uses the remote-control (force charge/discharge) registers on H3.

## Predbat: can it model a fixed daily zero-price window (11:00–14:00) and an evening export window, and is it used in Australia (Amber, Localvolts, fixed TOU)?

### Takeaway
Yes for the rate shape. Manual `rates_import`/`rates_export` bands (HH:MM:SS, covering 24 h, optional day-of-week) can express 0 c from 11:00–14:00 and an 18:00–21:00 export rate. Australia is not a documented target: there is no Amber or Localvolts mention, the template defaults are UK, and the licence grants use "within the United Kingdom" only. I found no daily export-energy cap (the first-15-kWh/day feed-in rule).

### Cited Findings
- [DOCS] Rate bands: `rates_import`/`rates_export`/`rates_gas` lists of `{start, end, rate}`. Times are "HH:MM:SS" aligned to the plan interval, bands "must cover the whole 24 hour period with no gaps", and "If there are any gaps… a zero rate will be assumed". `day_of_week` and `utc: true` are supported. — [energy-rates.md L514-575](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/energy-rates.md#L514)
- [DOCS] `rates_import_override`/`rates_export_override` are for events on top of the tariff, not for describing the tariff itself. — [energy-rates.md L613-625](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/energy-rates.md#L613)
- [DOCS] Other spot-rate integrations can be fed in through template sensors exposing `raw_today`/`raw_tomorrow` (Czech and Frank Energie examples). — [energy-rates.md L439-450](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/energy-rates.md#L439)
- [DOCS] `currency_scale` exists for minor currency units worth much less than a penny. Thresholds are "in pence" by default. — [apps-yaml.md L318-330](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/apps-yaml.md#L318)
- [SRC] A grep of `docs/*.md` for "amber", "localvolts" and "australia" found no tariff integration (the only "Amber" hits are Meteo-Alarm warning colours). The Fox Cloud template defaults to `timezone: Europe/London`. — [templates/fox_cloud.yaml L13](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/templates/fox_cloud.yaml#L13)
- [DOCS] The licence: "Licensor grants you a non-exclusive, non-transferable, revocable license to use the Software solely for your personal, non-commercial purposes within the United Kingdom… You may not distribute or sublicense this Software outside its GitHub repository without prior written permission." — [License.md L7-14](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/License.md#L7)
- [README/web] PowerSync is a separate unofficial HA integration (Powerwall, FoxESS, Sigenergy, Sungrow with Amber/Octopus/AEMO pricing); it is not part of Predbat. — [Artic0din/PowerSync](https://github.com/Artic0din/PowerSync) (search result only, not opened: [SNIPPET])

### Inferences
- [INF] A Brisbane free-window plan is configurable as: import 0 from 11:00–14:00, the normal rate elsewhere; export rate X from 18:00–21:00, low or 0 elsewhere. Predbat would then grid-charge the battery in the free window and force-export in the evening on its own.
- [INF] Predbat's model has no "15 kWh/day at the feed-in rate, then a lower rate" export structure. Evening export would be over-valued unless the export rate is averaged or the export is capped some other way.
- [INF] The UK-only licence clause is a real blocker for an Australian install, independent of technical fit. Copying Predbat code into this MIT/unspecified-licence repo is not allowed.

### Gaps
- I did not verify whether the Predbat community has Australian users on GitHub Discussions; only one general web search was done.

## Predbat: deployment options, paid/cloud offering and maintenance status (December 2026)

### Takeaway
Predbat runs as a Home Assistant app (formerly called an add-on), in Docker (a community fork image), or, deprecated, in AppDaemon. Predbat.com is a paid hosted product (around £100/yr) that also brokers OAuth logins to inverter clouds. The project is extremely active: v10.0.0 shipped 2026-12-06, v10.0.3 on 12-12, and there were about 1,100 commits in the three months to mid-December, dominated by the author, Trefor Southwell.

### Cited Findings
- [DOCS] "The simplest way to install Predbat now is with the Predbat app. The Predbat-Appdaemon app and Appdaemon install methods… have been retired." The app repo is springfall2008/predbat_addon. — [install.md L84-104](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/install.md#L84)
- [DOCS] Docker: the image `nipar44/predbat_addon` is "a fork of the Predbat app with updates so it will run directly as a Docker container". — [install.md L105-111](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/install.md#L105)
- [DOCS] "From Home Assistant 2026.11 HACS has been replaced by the built-in Marketplace, which no longer manages AppDaemon apps." AppDaemon installs keep running but no longer get updates. — [install.md L113-120](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/install.md#L113)
- [DOCS] "Predbat.com product is expected to charge around £100 a year" (from the annual-prediction docs). OAuth partner connections for GivEnergy, Fox and Teslemetry go through Predbat.com. — [annual-prediction.md L331](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/annual-prediction.md#L331), [components-inverters.md L31-32](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/components-inverters.md#L31)
- [SRC] `THIS_VERSION = "v10.0.3"`. Commit history shows version bumps v9.12.0 (2026-12-04), v10.0.0 (2026-12-06), v10.0.1/10.0.2 (12-11) and v10.0.3 (12-12). The latest commit was 2026-12-15. `git rev-list` counts 1,117 commits since 2026-09-18 (Trefor Southwell 530, CI 242, Rik Allen 183). — [predbat.py L32](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/predbat.py#L32)
- [SRC] The repo now includes a web UI, an AI chat component, ML load prediction (`load_ml_component.py`) and many cloud inverter components (GivEnergy, Fox, Solis, SolaX, Sigenergy, Deye, Sunsynk, Growatt, Enphase, Teslemetry). — [apps/predbat/](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat)

### Inferences
- [INF] Predbat is healthy and fast-moving, but heavy: tens of thousands of lines of Python, UK-tariff-centric (Octopus first), a single primary maintainer, and a restrictive licence. As a dependency for this site it brings a lot of surface area for a UK-optimised feature set.

### Gaps
- I could not get GitHub repo metadata (stars, open issues) because GitHub API access was blocked in this session.

## EMHASS: how are EVs modelled as deferrable loads (start/end timesteps, hours vs energy, semi-continuous vs continuous, minimum power, MPC runtime params)?

### Takeaway
EMHASS is a MILP/LP optimiser (CVXPY + HiGHS). It models an EV as a "windowed deferrable load": an energy requirement (hours × nominal power, or whole timesteps) that must be met before `end_timesteps_of_each_deferrable_load`, with the window, energy and SoC recomputed and POSTed by HA on each `naive-mpc-optim` call. The official EV page (still marked "early draft") is careful about deadline indexing, infeasibility and fixed-power steps. Recent releases (Oct–Nov 2026) added continuous loads with minimum power, charger overhead, per-step availability masks, and EV-as-battery availability windows.

### Cited Findings
- [DOCS] The EV page is an "Early-draft page… EV charging in EMHASS is an active community topic (discussion #789)". It treats the charger as "a fixed energy amount that must be delivered before some end time, with charging power up to the charger's rated nominal power". — [study_cases/ev.md L1-15](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/study_cases/ev.md#L1)
- [DOCS] Runtime payload per MPC call:
  - `operating_timesteps_of_each_deferrable_load[k] = ceil(kWh_remaining / (charger_kW × step_hours))`.
  - `end_timesteps_of_each_deferrable_load[k] = floor((deadline − first_step)/step)`, counted in elapsed seconds from the first step (`method_ts_round: first`), never by wall-clock subtraction (DST).
  — [ev.md L40-70](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/study_cases/ev.md#L40)
- [DOCS] Pitfalls:
  - "`end_timesteps_of_each_deferrable_load = 0` means no limit, not 'stop now'".
  - If the energy does not fit before the deadline, the problem is infeasible: "EMHASS returns `Infeasible` and publishes no plan, which also stops every other load". The example script caps the steps and sends a notification instead.
  - `maximum_power_from_grid` defaults to 9000 W, "below an 11 kW charger".
  — [ev.md L65-66, L181-183](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/study_cases/ev.md#L65)
- [DOCS] Do not mix `operating_timesteps_…` and `operating_hours_…` in one call: when timesteps are passed, hours are ignored for *every* load. — [ev.md L127-130](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/study_cases/ev.md#L127)
- [DOCS] "Known limits" on the EV page:
  - "Power modulation is not supported… Modulating chargers (e.g. Tesla 3.6–11 kW continuous) cannot be cleanly expressed".
  - `def_current_state` does not force continuation mid-session (#605).
  - "No native vehicle-API integration… you provide kWh-remaining via a sensor".
  - Surplus-only charging "is awkward… the optimizer treats the kWh-target as mandatory".
  — [ev.md L171-179](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/study_cases/ev.md#L171)
- [DOCS] **This conflicts with the configuration reference:** `treat_deferrable_load_as_semi_cont: False` makes a load continuous ("can take any values between their maximum and minimum"). `overhead_power_of_deferrable_loads` is documented for an EV charger (about 300 W of electronics), with the advice to set `minimum_power_of_deferrable_loads` to "the power at the lowest current it accepts". `deferrable_power_change_cost` applies to "ordinary modulating electric loads". — [config.md L149-165](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/config.md#L149)
- [DOCS] `start_timesteps_of_each_deferrable_load` and `end_timesteps_of_each_deferrable_load` are step indices relative to the first optimisation step. 0 disables each one, and with a positive start, an end of 0 "also drops the start restriction". — [config.md L116-147](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/config.md#L116)
- [DOCS] `operating_hours_of_each_deferrable_load` accepts fractions. A semi-continuous load gets whole steps at nominal power plus one fractional "interval-average" remainder step. — [config.md L113](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/config.md#L113)
- [DOCS] Changelog:
  - 0.18.8 (2026-11-01): "per-battery availability windows (EV / V2G battery that is not always connected)".
  - 0.18.9 (2026-11-14): "per-step availability mask for deferrable loads… (def_availability)" and "count EV deadlines in elapsed steps".
  - An older release added "minimum power value for each deferrable load".
  — [CHANGELOG.md L143-201, L840](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/CHANGELOG.md#L143)
- [DOCS] EV-as-battery: with `number_of_batteries > 1`, one battery can be a V2G/V2H EV with `battery_availability` per step (0 = disconnected/frozen SoC) and a departure target. This is aimed at bidirectional chargers. — [passing_data.md L416-445](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/passing_data.md#L416)
- [DOCS] There is an evcc cookbook recipe: "EMHASS as planner, evcc as executor". EMHASS decides the slots and evcc talks to the car and holds current limits, and "evcc must NOT control the house battery". — [cookbook/ev_evcc_executor.md L1-30](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/cookbook/ev_evcc_executor.md#L1)

### Inferences
- [INF] A Tesla on 5–16 A three-phase maps best to a *continuous* deferrable load: nominal 11,000 W, minimum ≈3,450 W (5 A × 3 × 230 V), operating hours = kWh_needed / 11. The EV page's "no modulation" warning appears out of date relative to config.md.
- [INF] EMHASS's deadline maths (elapsed-step indexing, "0 = no limit" trap, infeasibility kills every load) is directly relevant to a "ready by" feature here. The same edge cases (departure less than one step away, a target that cannot be reached) need explicit handling and an alert rather than silent stretching.
- [INF] EMHASS has no notion of the car's own charge limit. The caller must compute kWh_remaining from (limit − SoC) × capacity, which fits invariant 3 if computed fresh each tick.

### Gaps
- I did not test whether a continuous deferrable with `minimum_power_of_deferrable_loads` behaves as "off or between min and max" (semi-continuous with a range) or forces min-power whenever ON; the docs suggest the latter, via the overhead logic.
- Discussion #789 was not opened; the calendar-driven SoC-target fork is only described secondhand on the EV page.

## EMHASS: battery modelling (SoC min/max, final target, battery-to-load) and can it express "no battery discharge before 05:30"?

### Takeaway
Yes. Since v0.19.0 (2026-11-25), `naive-mpc-optim` accepts per-step `battery_discharge_availability` (0 = may not discharge, charging still allowed; fractions cap discharge power) and a per-step soft `soc_floor`, in addition to static min/max SoC, a soft `soc_final`, a hard `soc_target` at a chosen step, and `set_nodischarge_to_grid`. These directly express "no discharge before 05:30" and a decaying house reserve. By default the battery serves any load, including deferrable loads.

### Cited Findings
- [DOCS] Static battery bounds: `battery_minimum_state_of_charge` defaults to 0.3, `battery_maximum_state_of_charge` to 0.9, and `battery_target_state_of_charge` to 0.6 ("desired battery state of charge at the end of each optimization cycle"). — [config.md L497-499](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/config.md#L497)
- [DOCS] `set_nocharge_from_grid` makes the battery charge "only… from excess PV". `set_nodischarge_to_grid` forbids battery export; hybrid inverters "block battery discharge whenever PV is exporting". — [config.md L315-316](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/config.md#L315)
- [DOCS] Runtime battery inputs:
  - `soc_init` (a fraction).
  - `soc_final` (a soft target "The plan can miss").
  - `soc_target` + `soc_target_timestep` (a hard minimum at one step; infeasible if unreachable).
  - `battery_availability` and `battery_discharge_availability` (per step, `0` = may not discharge).
  - `soc_floor` (minimum SoC per step, soft).
  — [passing_data.md L136-146](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/passing_data.md#L136)
- [DOCS] `battery_discharge_availability` "works for any battery, not only an EV… With `0` in a step the battery may not discharge there but can still charge". A fraction caps discharge "so the battery does not feed [a deferrable] load (issue #552)". If load > PV + `maximum_power_from_grid` in a blocked step, the problem is infeasible. A short list repeats its last value. — [passing_data.md L446](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/passing_data.md#L446)
- [DOCS] `soc_floor` is soft, with "a high penalty… for every step it lasts", so the plan "normally keeps the reserve" rather than selling it at a price spike. Starting below it does not force an immediate recharge (an "effective floor" from `soc_init`). A future floor is charged for at the cheapest earlier steps. — [passing_data.md L383-412](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/passing_data.md#L383)
- [DOCS] The 0.19.0 changelog: "feat: soft soc_floor with hold and battery_discharge_availability for naive-mpc-optim (#1348)". — [CHANGELOG.md L56-70](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/CHANGELOG.md#L56)

### Inferences
- [INF] This repo's morning logic maps onto EMHASS inputs:
  - `battery_discharge_availability` = 0 for steps before 05:30 (or, better, a fraction capped at house load so the house still runs on battery but the car cannot draw from it).
  - `soc_floor` = this repo's decaying reserve trajectory (minSocOnGrid + forecast load to 11:00 × 1.3) per step.
  - Import price 0 from 11:00–14:00 and an export price from 18:00–21:00.
  - The car as a continuous deferrable with `end_timesteps` = departure, or 11:00.
  The LP would then choose battery→car in the morning whenever it lowers cost, which is the economic core of this controller, without hand-written state logic.
- [INF] The "battery-only by default, optional paid top-up" rule is awkward in EMHASS because a deferrable's energy target is mandatory. Battery-only would need the caller to cap the requested hours at what the battery surplus can supply (or make grid import in those steps very expensive), then re-request with grid allowed if the user opts in.
- [INF] A blocked-discharge step with house load above PV + grid cap makes the run infeasible and publishes nothing. So a controller built on EMHASS needs a deterministic fallback, matching this repo's invariant 2.

### Gaps
- I did not find how to cap *daily export energy* (first 15 kWh at the feed-in rate). `battery_discharge_energy_max` caps battery discharge per horizon, not grid export, and there is a per-step `maximum_power_to_grid` (default 9000 W). Modelling a tiered daily export price looks unsupported [INF].

## EMHASS: does it control anything itself, and what are its maintenance status and setup complexity?

### Takeaway
EMHASS only plans and publishes. It writes HA sensors (`sensor.p_deferrableN`, `sensor.p_batt_forecast`, `sensor.soc_batt_forecast`, PV/load forecasts) and a `/api/v1/plan` JSON. HA automations, Node-RED or evcc must actuate the inverter and charger, and EMHASS keeps no state between calls. It is MIT-licensed, very active (v0.20.0 on 2026-12-06, about 1,180 commits Sep–Dec 2026, several contributors), and installs as an HA app, in Docker, or in a legacy venv. Setup is heavier than Predbat for control (you write all the actuation glue), but the model is more general.

### Cited Findings
- [DOCS] `publish-data` pushes `sensor.p_deferrable0…N`, `p_pv_forecast`, `p_load_forecast`, and with a battery `p_batt_forecast` and `soc_batt_forecast` (future values as attributes). `/api/v1/plan` is "the supported full-plan interface". — [publish_data.md L1-30](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/publish_data.md#L1)
- [DOCS] EV output: "`sensor.p_deferrable2` carries the optimized EV charging power per timestep. An HA automation drives the charger". — [ev.md L145-165](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/study_cases/ev.md#L145)
- [DOCS] "EMHASS keeps no state between calls, so a stale plan is simply replaced by the next call." The caller must pass the remaining energy measured at the load. — [advanced_math_model.md L165](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/advanced_math_model.md#L165)
- [DOCS] An opt-in "coordinated backend" (`optimization_backend: dantzig_wolfe`) plans each device separately and models sub-panel and breaker limits. — [coordinated_backend.md L1-12](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/coordinated_backend.md#L1)
- [DOCS] Install: the HA app (amd64/aarch64 only; API token required for port 5000), Docker, or a legacy Python venv. — [installation_methods.md L34-50, L183](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/installation_methods.md#L34)
- [SRC] MIT licence. Python ≥3.12, `cvxpy>=1.6,<1.10`, `highspy>=1.10`. — [LICENSE L1](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/LICENSE#L1), [pyproject.toml L6-29](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/pyproject.toml#L6)
- [DOCS] Releases: 0.20.0 on 2026-12-06 (security hardening, private data folder, signed state, Host/Origin guards; migration needed for iframe cards and shared data paths), 0.19.0 on 2026-11-25 (new web UI, federated multi-site), and 0.18.x roughly weekly from Sep to Nov 2026. — [CHANGELOG.md L1-60](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/CHANGELOG.md#L1)
- [SRC] `git rev-list` counts 1,181 commits since 2026-09-18. The top authors are MMicieli 338, David (maintainer) 250, Carl Snauwaert 129 and LesIT1 124. The latest commit is 2026-12-18. — [repo HEAD](https://github.com/davidusb-geek/emhass/commit/175921d6d49e59b567049d3f80e4ae4d36699142)

### Inferences
- [INF] EMHASS fits "HA as the integration bus, local Modbus later" well. EMHASS plans; an HA automation (or this Worker) writes FoxESS work mode / minSocOnGrid through foxess_modbus and commands the car through the Tessie/Tesla integration. The inverter-write decision stays with the user's code, so this repo's safety invariants can remain the outer guard.
- [INF] The setup burden is large: forecasts, load-sensor hygiene (deferrable loads subtracted from `sensor_power_load_no_var_loads`), MPC orchestration every 5–30 min, runtime payload templating and infeasibility handling. Expect weeks of tuning before trusting it to run unattended at 05:30.

### Gaps
- I did not measure EMHASS solve times for a 48-step horizon with continuous EV + battery + floor constraints on HA hardware (the changelog claims about 0.1 s per iteration for standard cases after vectorisation).

## Fit and gaps against this repo's "ready by departure" design (Worker + FoxESS cloud read-only + Tessie; HA and local Modbus later)

### Takeaway
Neither project replicates this controller's core move: deliberately draining surplus home battery into the car before a free grid window, while keeping a decaying forecast house reserve. Predbat is the wrong shape for that. It is a tariff-driven car planner, holds the battery *away* from the car, writes the inverter constantly, is UK-centric, and its licence is UK-only. EMHASS's LP can express it through per-step `soc_floor`, `battery_discharge_availability`, a continuous EV deferrable and a zero-price window, but needs substantial HA glue, and it treats the car's energy as a hard requirement. Both are rich sources of *patterns* and *pitfalls* rather than drop-in replacements.

### Cited Findings
- [SRC] Predbat car slots come only from `low_rates_tariff`, the tariff's low-rate windows. — [fetch.py L2129](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/fetch.py#L2129)
- [SRC] With `car_charging_from_battery` off, Predbat holds the battery by writing a 0 discharge rate / a timed pause / reserve = SoC+1%. — [execute.py L1329-1395](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/apps/predbat/execute.py#L1329)
- [DOCS] EMHASS per-step `battery_discharge_availability` and `soc_floor`. — [passing_data.md L136-146](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/passing_data.md#L136)
- [DOCS] EMHASS EV deferrable: the energy target is mandatory, and an infeasible run publishes nothing. — [ev.md L171-183](https://github.com/davidusb-geek/emhass/blob/175921d6d49e59b567049d3f80e4ae4d36699142/docs/study_cases/ev.md#L171)
- [DOCS] Predbat licence: "within the United Kingdom". — [License.md L7-8](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/License.md#L7)
- [DOCS] Fox Cloud data can be about 10 minutes old, which applies to this repo's FoxESS cloud polling too. — [components-inverters.md L553](https://github.com/springfall2008/batpred/blob/b8d0edaedc072913ae164a63e9bac19b9242e0a7/docs/components-inverters.md#L553)

### Inferences
- [INF] **Ideas worth borrowing from Predbat:**
  1. A "Hold for car" primitive for when local Modbus control arrives (minSocOnGrid = SoC+1% while the car charges from grid) as the mechanism for a *paid grid top-up* that must not drain the house battery.
  2. The `car_charging_now` fast path (react within about 15 s to the car starting outside the plan). Here, invariant 6 already treats an unplanned start as a manual override.
  3. The `cancel_for_export` valuation (car energy priced at 1.1 × peak buy-back) as a way to decide between evening export and car charge.
  4. Its Fox Cloud scheduler quirks list (v1 vs v3, read-after-write staleness, errno 41200 doubling as a rate limit) as a checklist if this repo ever writes Fox settings.
  5. Load-history car exclusion with a threshold fallback, already present here.
- [INF] **Ideas worth borrowing from EMHASS:**
  1. Elapsed-step deadline indexing that is DST-safe, and the explicit "0 = no limit" / "do not stretch the deadline; alert" rules for "ready by".
  2. An infeasibility → alert pattern rather than silently missing the deadline.
  3. Per-step availability masks as the clean representation of "no battery to car before 05:30".
  4. EV as a continuous load with a minimum power (5 A) plus an overhead term.
- [INF] **Gaps neither covers:**
  - Trip-km targets (both need kWh or % computed by the caller).
  - Departure-specific one-off targets (Predbat has one daily ready time; EMHASS takes whatever the caller sends).
  - Daily tiered export caps (the first 15 kWh/day).
  - "Grid offline → stop car, start nothing" as a first-class rule.
  - A non-European weather-alert feed (BoM) for outage reserve.
- [INF] **Migration path implied:** HA + foxess_modbus (H3 is listed as supported, connected through an RS485-to-Ethernet adapter) gives local telemetry and control. This Worker, or a port of its pure state machine, could keep deciding. EMHASS could optionally serve as the planner, with this repo's invariants as the guard. Predbat would only make sense if the owner accepted handing over inverter control and the licence question were resolved.

### Gaps
- No live test of either tool on this site's data; all fit conclusions are from code and docs reading.
- Whether HA's Tessie (or Tesla Fleet) integration exposes charge-amps control that EMHASS or Predbat automations could drive was not checked here (out of scope for these two projects).
