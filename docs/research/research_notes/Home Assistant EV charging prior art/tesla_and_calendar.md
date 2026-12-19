# Tesla vehicle integration in Home Assistant (cloud + local BLE), Tesla scheduled charging/departure semantics, and Google Calendar-driven automations

Researched 2026-12-18. Every page below was fetched that day unless marked otherwise. Each finding has a verification tag:
**[code]** source/config file in the project repo · **[official]** vendor's own docs (home-assistant.io, developer.tesla.com, Tesla manual on service.tesla.com, developer.tessie.com / help.tessie.com, teslemetry.com) · **[README]** project README on GitHub · **[forum]** community forum / user report · **[snippet]** seen only in a search-result snippet, page not fetched · **[inference]** my reasoning, not a sourced fact.
"The design" means this repo's Worker: it reads Tessie cached state, sends start/stop/set_amps, never stops a charge it didn't start, never writes the charge limit, needs the car at home before any command, and keeps a native Tesla 11:00–14:00 schedule as a dead-controller backstop (SPEC.md).

## 1. Tessie official HA integration (core `tessie`)

### Takeaway
The core Tessie integration can do everything the Worker does today: a "Charge" switch, "Charge current" and "Charge limit" numbers, battery and charging sensors, and location. It polls Tessie's cache every 10 s. It has **no action to set scheduled departure or charge schedules**, and the feature request has been open since Jan 2024. The Tessie REST API does support schedule commands, so HA would have to call them with `rest_command`.

### Cited Findings
- Vehicle entities include Number "Charge current", "Charge limit", "Speed limit". Switch "Charge". Sensors "Battery level", "Battery range", "Charge energy added", "Charge rate", "Charger current", "Charger power", "Charger voltage", "Energy remaining". Disabled by default: "Charge cable", "Charge port latch". Binary sensors "Battery charging", "Preconditioning enabled", "Scheduled charging enabled", "Trip charging enabled". Plus a device tracker (location + nav destination), a "Wake" button, and drive sensors including "State of charge at arrival", "Distance to arrival", "Time to arrival" [official] — [HA Tessie docs](https://www.home-assistant.io/integrations/tessie/)
- The docs list no Tessie-specific actions. Control goes through standard entity services (`switch.turn_on`, `number.set_value`, etc.) [official] — [HA Tessie docs](https://www.home-assistant.io/integrations/tessie/)
- Vehicles are polled "every 10 seconds using cached responses from Tessie". Energy sites are polled every 30 s live and 60 s for history. Streaming isn't mentioned, and the docs don't say whether polling wakes the car [official] — [HA Tessie docs](https://www.home-assistant.io/integrations/tessie/)
- Prerequisites: an active Tessie subscription, a Tessie access token, and a Tesla Virtual Key (command signing is required on Model 3/Y of all years). Tesla scopes required include Vehicle Charging Management [official] — [HA Tessie docs](https://www.home-assistant.io/integrations/tessie/)
- Feature request "Add schedule charging/departure features to Tessie integration" was opened 2024-01-04. On 2024-01-18 Brett_Adams replied "Will add this to my to-do list", adding that the car blocks charging when a schedule is set, "which can be useful". On 2024-03-05 his workaround for departure was an automation that turns on climate 10 min before leaving. A user asked again 2025-05-15 with no reply [forum] — [HA community thread](https://community.home-assistant.io/t/add-schedule-charging-departure-features-to-tessie-integration/666371)
- Tessie REST API endpoints exist for Start/Stop Charging, Set Charging Amps, Set Charge Limit, Set Scheduled Charging, Set Scheduled Departure, Add/Remove Charge Schedule, Add/Remove Precondition Schedule, Wake, Get Vehicle, and Get Status. No "list charge schedules" endpoint appears in the index [official] — [Tessie llms.txt](https://developer.tessie.com/llms.txt)
- `POST /{vin}/command/set_scheduled_departure` takes `enable` (req), `departure_time` (req, "minutes past midnight local time"), `preconditioning_enabled`, `preconditioning_weekdays_only`, `off_peak_charging_enabled`, `off_peak_charging_weekdays_only`, `end_off_peak_time` (minutes), `wait_for_completion` (default true), and `max_attempts` (1–3, default 3). Tessie advises vehicles on 2024.26+ to use add_charge_schedule / add_precondition_schedule instead [official] — [Tessie set-scheduled-departure](https://developer.tessie.com/reference/set-scheduled-departure.md)
- `POST /{vin}/command/add_charge_schedule` takes `days_of_week` (req, e.g. "Thursday,Saturday", "All", "Weekdays"), `enabled` (req), `start_enabled` and `end_enabled` (req), `start_time`/`end_time` (minutes into the day; 1:05 AM = 65), `one_time`, `id` (to modify an existing schedule), and `lat`/`lon` (req; "Approximate latitude the vehicle must be at"). It returns `{"result": true}` [official] — [Tessie add-charge-schedule](https://developer.tessie.com/reference/add-charge-schedule.md)
- Tessie's own legacy "Charging Schedules" automation: "If the vehicle starts charging outside of your schedule, it will be stopped within a minute." Pressing Start/Stop Charging in the Tessie app overrides it, and "Charging schedules will resume the next time you plug in." Tessie says Tesla built this schedule automation into firmware 2024.26, and the newer native feature is under "Schedule" in Tessie [official] — [Tessie help: Charging Schedules](https://help.tessie.com/article/72-charging-schedules)

### Inferences
- [inference] Fit: the HA Tessie entities line up 1:1 with the Worker's current Tessie calls: Charge switch = start/stop, Charge current = set_charging_amps, plus battery level, charge limit and location. An HA-side port of the controller could use them unchanged. The Tessie poll is 10 s, faster than the 5-minute cron.
- [inference] Gap: a "ready by departure" feature that wants the car's native departure scheduling has to call the Tessie REST endpoints directly (HA `rest_command` or the Worker itself). The integration won't do it.
- [inference] Pitfall: if a legacy *Tessie* charging-schedule automation is active on the account, Tessie's server stops any charge outside its window "within a minute". That would kill the Worker's morning DUMPING/GLIDE sessions and look like a failed `start_charging` verification. Worth checking the owner has none.

### Gaps
- No Tessie subscription price found (search returned only a help article on monthly vs annual billing). Not verified whether API/HA use costs extra.
- The HA docs don't state whether the 10 s poll can wake the car. The repo's own live test (SPEC.md, 2026-07-04) confirms Tessie cached `/state` doesn't wake it, but HA's exact call wasn't checked in source.
- Not verified whether Tessie's state response exposes the car's native schedule data (`charge_schedule_data` / `preconditioning_schedule_data` / `scheduled_departure_time`).

## 2. Teslemetry HA integration (core `teslemetry`)

### Takeaway
Teslemetry is the most complete HA option for schedules. It has first-class actions `teslemetry.set_scheduled_departure`, `set_scheduled_charging`, `add_charge_schedule`, `remove_charge_schedule`, `add_precondition_schedule` and `remove_precondition_schedule`. It streams Fleet Telemetry with no per-update cost, doesn't wake the car for data, and can send some charging controls over local Bluetooth. Cost starts at US$32.10/yr per vehicle.

### Cited Findings
- Actions: `teslemetry.add_charge_schedule`, `remove_charge_schedule`, `add_precondition_schedule`, `remove_precondition_schedule`, `set_scheduled_charging` ("sets the time the vehicle should start charging"), `set_scheduled_departure`, `speed_limit`, `valet_mode`, `navigation_gps_request`, plus energy-site actions [official] — [HA Teslemetry docs](https://www.home-assistant.io/integrations/teslemetry/)
- Exact action fields from HA core `services.yaml`:
  - `set_scheduled_departure`: `device_id` (req), `enable` (default true), `preconditioning_enabled`, `preconditioning_weekdays_only`, `departure_time` (time), `off_peak_charging_enabled`, `off_peak_charging_weekdays_only`, `end_off_peak_time` (time)
  - `set_scheduled_charging`: `device_id`, `enable` (req), `time`
  - `add_charge_schedule`: `device_id`, `days_of_week` (req, multi-select), `enable` (req), `location`, `start_time`, `end_time`, `one_time`, `id`, `name`
  - `add_precondition_schedule`: same shape, with `precondition_time` (req)
  - `remove_charge_schedule`: `id` (req)

  [code] — [home-assistant/core teslemetry/services.yaml (dev)](https://raw.githubusercontent.com/home-assistant/core/dev/homeassistant/components/teslemetry/services.yaml)
- The action page describes set_scheduled_departure as "Sets a departure time so the vehicle schedules charging and preconditioning". The car "uses this to finish charging and to warm up or cool down the cabin so it's ready by your departure time". `end_off_peak_time` is "The time by which charging should finish… Required when you enable off-peak charging". `departure_time` is required when preconditioning is enabled. Times are `HH:MM`. The page says nothing on deprecation or firmware [official] — [HA action: teslemetry.set_scheduled_departure](https://www.home-assistant.io/actions/teslemetry.set_scheduled_departure/)
- Charging entities, with data path and Bluetooth support:
  - Enabled by default, Bluetooth-capable: Number "Charge current", Number "Charge limit", Switch "Charge", Lock "Charge cable lock", Cover "Charge port door"
  - Enabled by default, not Bluetooth: "Charge on solar" switch and "Charge on solar lower limit"; sensors "Charging", "Charger current/power/voltage", "Time to full charge"; binary sensor "Charge cable"
  - Disabled by default: "Scheduled charging start time", "Scheduled charging mode" (streaming only), "Scheduled departure time", binary "Scheduled charging pending", binary "Charge enable request"

  [official] — [HA Teslemetry docs](https://www.home-assistant.io/integrations/teslemetry/)
- Streaming: most vehicles stream in real time, and streaming "has no per-update cost". Legacy pre-2021 S/X poll Teslemetry's cache about every 15 min (about 90 s if discounted). Each plan has a per-vehicle streaming allowance, and going over raises an HA repair issue. The integration "does not wake a sleeping vehicle to fetch data", but commands do wake it. A virtual key is needed for streaming and signed commands. Bluetooth pairing is optional [official] — [HA Teslemetry docs](https://www.home-assistant.io/integrations/teslemetry/)
- Pricing (USD, incl. 7% tax, billed yearly, per vehicle): Access $32.10/yr with 500 command credits/month; Pro $96.30/yr (5× streaming allowance, 2,500 credits); Max $214/yr (20×, 10,000 credits). Command = 1 credit, forced data refresh up to 2 credits, wake = 20 credits. Credits are charged on any Tesla response <500, 4xx included. Top-up is $2.67 per 2,000 credits. 7-day trial [official] — [Teslemetry pricing](https://teslemetry.com/pricing)

### Inferences
- [inference] Fit: Teslemetry is the only HA integration found that can both read the car's native schedule state (scheduled departure time, scheduled charging pending/start time) and write departure/charge schedules from an automation. That is the shortest path if "ready by departure" is built by driving Tesla's native scheduler.
- [inference] Streaming makes state much fresher than Tessie's cache, which helps confirm-after-command (invariant 4): "Charging" and "Charger current" are streamed. Budget: about 5 commands/day ≈ 150/month fits the Access plan's 500 credits. A wake costs 20 credits, so avoid wakes.
- [inference] Switching the Worker from Tessie to Teslemetry would be a new CarClient provider with Fleet-API-shaped endpoints. Not researched further here.
- [inference] The Bluetooth column means Teslemetry-in-HA can send charge start/stop/amps/limit locally when the cloud is down. Useful for the local-control goal, but it needs an HA host within BLE range of the car.

### Gaps
- Didn't verify that the HA Teslemetry code maps `set_scheduled_departure` to the deprecated Fleet `set_scheduled_departure` command (versus add_precondition_schedule), or how it behaves on firmware ≥2024.26.
- Streaming latency in seconds and the exact field list Teslemetry subscribes to weren't documented on the pages fetched.

## 3. Tesla Fleet official HA integration (core `tesla_fleet`) and Fleet API costs

### Takeaway
The integration is free apart from Tesla's own pay-per-use billing, but setup is heavy: a developer app, a domain with a hosted public key, OAuth, and a virtual key per car. It polls every 10 min while the car is awake, and has Charge switch, Charge current and Charge limit but **no schedule/departure actions**. Fleet API has billed per use since 2025-01-01, with a $10/month discount per account.

### Cited Findings
- Setup:
  1. Create an app at developer.tesla.com ("Authorization Code and Machine-to-Machine", your domain as allowed origin, My-HA or own redirect URI).
  2. Enter Client ID/Secret as application credentials, then complete OAuth.
  3. Enter a domain with valid SSL and host the public key at `.well-known/appspecific/com.tesla.3p.public-key.pem` (NGINX add-on, or FleetKey.net / MyTeslamate.com).
  4. Install the virtual key on each car via `https://tesla.com/_ak/YOUR_DOMAIN`. Cars made since late 2023 need signed commands.

  The docs report `ddns.net` origins being silently rejected. China region isn't supported [official] — [HA Tesla Fleet docs](https://www.home-assistant.io/integrations/tesla_fleet/)
- Polling is every 10 minutes while awake, "designed to stay within Tesla's $10 monthly credit for most users". There is a Wake button. Pre-2021 S/X polling stops after 15 min of inactivity so they can sleep [official] — [HA Tesla Fleet docs](https://www.home-assistant.io/integrations/tesla_fleet/)
- Entities: Charge switch, Charge current number, Charge limit number, Charge cable lock, charger sensors. For schedules only a "Scheduled charging pending" binary sensor is listed. Actions are navigation only: `tesla_fleet.navigate_to_coordinates/…destination/…waypoints` [official] — [HA Tesla Fleet docs](https://www.home-assistant.io/integrations/tesla_fleet/)
- Fleet API rates (USD): Streaming signals 150,000 per $1; Commands 1,000 per $1; Data 500 per $1; Wakes 50 per $1. "Each account receives a $10 monthly discount", which Tesla says covers roughly streaming + 100 commands + 2 wakes/day for two vehicles [official] — [developer.tesla.com home](https://developer.tesla.com/)
- Billing began 2025-01-01 (announced 2024-11-27). The same announcement advises moving from polling `vehicle_data` to Fleet Telemetry and using wakes sparingly [official] — [Fleet API announcements](https://developer.tesla.com/docs/fleet-api/announcements)
- **New 2026-11-11:** a `vehicle_data_cached` endpoint "returns the last data the vehicle reported, without waking the vehicle" [official] — [Fleet API announcements](https://developer.tesla.com/docs/fleet-api/announcements)
- Rate limits, per device per account (shared across apps on the same car): realtime data 60/min, cached data 60/min, wakes 3/min, commands 30/min [official] — [Fleet API billing & limits](https://developer.tesla.com/docs/fleet-api/billing-and-limits)
- `charge_start` errors: `complete`, `is_charging`, `disconnected`, `no_power`, `requested`. `charge_stop` returns `not_charging`. `set_charge_limit` returns `already_set` [official] — [Fleet API vehicle commands](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-commands)
- Fleet Telemetry fields include Soc, BatteryLevel, ChargeLimitSoc, ChargeAmps, ChargeCurrentRequest(Max), ChargeState, DetailedChargeState, ChargerPhases, ChargePortDoorOpen, ChargePortLatch, FastChargerPresent, ChargingCableType, EstBatteryRange, PreconditioningEnabled, ScheduledChargingMode, ScheduledChargingStartTime, ScheduledChargingPending, Location and GpsState. The page warns timestamp fields "report incorrectly": treat them as Pacific Time to get vehicle local time. ScheduledDepartureTime wasn't found on that page [official] — [Fleet Telemetry available data](https://developer.tesla.com/docs/fleet-api/fleet-telemetry/available-data)

### Inferences
- [inference] Cost for this design: about 5 commands/day plus no wakes is about 150 commands/month ≈ $0.15. Streaming the few charging fields is far below the $10 discount, so Fleet API direct is effectively free at this scale. The real cost is setup: domain, key hosting, a developer app. A Cloudflare Worker could host the `.well-known` public key on the owner's domain, which removes the NGINX step.
- [inference] `vehicle_data_cached` (Nov 2026) is the official no-wake read the Worker gets from Tessie's cache today. A direct-Fleet CarClient is now viable without Tessie.
- [inference] Pitfall: the ScheduledChargingStartTime timestamp quirk (Pacific Time) would break naive time handling (invariant 5) if these fields are consumed.

### Gaps
- No official per-endpoint statement on whether a schedule-pending car accepts `charge_start`. See section 6.

## 4. alandtse/tesla custom integration (HACS)

### Takeaway
It still exists (dev branch, 35 open issues), but it's legacy: a fork of the removed official integration, built on the deprecated Owner API. Commands on most cars need the "complex" Tesla HTTP Proxy add-on. Prefer one of the core integrations.

### Cited Findings
- README: "A fork of the previous official Tesla integration in Home Assistant which has been removed due to Tesla login issues." "Tesla has deprecated the Owner API for most vehicles in favor of a new Fleet API with end-to-end encryption." Affected users "will need to install the Tesla HTTP Proxy add-on… This requires a complex setup." 649 commits, 35 open issues, 5 open PRs, no deprecation/archive notice [README] — [alandtse/tesla](https://github.com/alandtse/tesla)
- The wiki shows scheduled charging and departure set through the integration's API service (`SCHEDULED_CHARGING` with `time` in minutes after midnight; `SCHEDULED_DEPARTURE` with `departure_time`, `end_off_peak_time`, and weekday flags), plus `wake_if_asleep`, which "Will wake up the vehicle". Page last modified 2023-01-05 (old) [README/wiki] — [alandtse/tesla wiki mirror](https://github-wiki-see.page/m/alandtse/tesla/wiki/Scheduled-Charging-and-Departure)

### Inferences
- [inference] No fit advantage over Tessie, Teslemetry or Tesla Fleet. Its schedule service relies on the legacy commands Tesla no longer recommends on fw ≥2024.26.

### Gaps
- Latest release version and date weren't visible on the fetched page.

## 5. Local BLE control (ESPHome / HA BLE / HTTP proxy / official SDK)

### Takeaway
Over BLE you can reliably **command** charge start/stop, set amps, set limit, wake, and (via TeslaBleHttpProxy) add/remove charge schedules. You can also **read** battery level, charging data, sleep state and user presence. Charging data comes from the infotainment domain, which only answers while the car is awake: automatic polls never wake it, so values go stale or cached while it sleeps. Range is a few metres to ~10 m. BLE reachability doubles naturally as a "car is home" signal. ha-tesla-ble exposes exactly that as a presence entity.

### Cited Findings
- **yoziru/esphome-tesla-ble (ESP32)**
  - Commands: wake, set charging amps, set charge limit, start/stop charging. Role DRIVER (default) also allows locks, climate, trunk, etc. Role CHARGING_MANAGER is limited to charging, charge port and basic info. Changing role needs re-pairing.
  - Reads: asleep/awake, locked, user presence, charge port, BLE signal, IEC 61851, battery level, charge rate, energy added, time to full, charger phases.
  - Boards: M5Stack NanoC6, AtomS3, generic `esp32dev` (not C3/S3 with the generic package).
  - Pairing: HA "Pair BLE key" button, then tap the NFC key card, then confirm on screen.

  381★, AGPL-3.0 [README] — [yoziru/esphome-tesla-ble](https://github.com/yoziru/esphome-tesla-ble)
- esphome-tesla-ble wake and freshness: "Automatic telemetry never sends wake commands, including initial/reconnect probes"; "VCSEC status polling is low-power and does not affect vehicle sleep"; "Explicit **Force data update** and controls can still wake the vehicle"; "Retained values are not proof of freshness"; "Successful controls refresh the affected state after 1.5 seconds". Polling: VCSEC 10 s, infotainment 30 s awake / 10 s charging, idle timeout 660 s. Encrypted OTA needs ESPHome ≥2026.9.0 [README] — [esphome-tesla-ble README](https://raw.githubusercontent.com/yoziru/esphome-tesla-ble/main/README.md)
- **yoziru/ha-tesla-ble (HA integration, no custom firmware)**
  - Connection: uses HA's local Bluetooth adapter or a stock ESPHome Bluetooth proxy "with **active connections** enabled".
  - Access levels: Vehicle controls / Charging controls / Read-only monitoring.
  - Controls: charging, charge limit/current. Data: battery, range, charging, sleep state, energy added.
  - Presence entity "Location" (`not_home` when away): "Bluetooth presence is not GPS location". Telemetry goes unavailable about 2 min after the car leaves BT range.
  - Polling: status 60 s, awake 30 s, charging 10 s, asleep 660 s. "Automatic polling does not send wake commands."

  17★, AGPL-3.0, small project [README] — [yoziru/ha-tesla-ble](https://github.com/yoziru/ha-tesla-ble)
- **wimaha/TeslaBleHttpProxy (Go, Docker)**
  - API: Fleet-API-shaped HTTP→BLE, e.g. `/api/1/vehicles/{VIN}/command/charge_start`. Commands: wake_up, charge_start, charge_stop, set_charging_amps, set_charge_limit, add/remove_charge_schedule, and more. Commands "automatically wake up the vehicle if it is asleep". Requests are queued, one BLE connection at a time.
  - Data: returned in Fleet API format. Default endpoints are `charge_state` and `climate_state`; `drive_state` is optional. Data does not wake the car unless `wakeup=true`. `body_controller_state` (lock state, `vehicleSleepStatus`, `userPresence`) doesn't wake. Cache is 30 s.
  - Keys: recommends the Charging Manager role (wake, charge_start/stop, set_charging_amps).
  - Range and reliability: keep within "~5-10 meters". The car may drop connections after about 30 s (auto-reconnect). The README claims Teslas accept at most 3 BLE keys.
  - Release 2.5.0, 138★, Apache-2.0. Mainly used with evcc.

  [README] — [wimaha/TeslaBleHttpProxy](https://github.com/wimaha/TeslaBleHttpProxy)
- evcc's `tesla-ble` vehicle template points at TeslaBleHttpProxy (port 8080) and offers `wakeupdisabled`, "useful for vehicles that refuse to charge after repeated wake-ups" [official (evcc)] — [evcc tesla-ble](https://docs.evcc.io/en/vehicles/tesla-ble)
- **teslamotors/vehicle-command (official SDK)**
  - `tesla-control` can "Send commands to a vehicle over BLE or the Internet". BLE isn't available on Windows. Key enrolment over BLE: `tesla-control -ble add-key-request public_key.pem owner cloud_key`, confirmed by tapping the NFC card [README] — [vehicle-command](https://github.com/teslamotors/vehicle-command), [tesla-control README](https://raw.githubusercontent.com/teslamotors/vehicle-command/main/cmd/tesla-control/README.md)
  - PR #330 "Support vehicle data over BLE" was merged 2024-11-18. Some data is "not available prior to 2024.38". Location wasn't supported over BLE at the time. A user reports charge state works over BLE [code/PR] — [vehicle-command PR #330](https://github.com/teslamotors/vehicle-command/pull/330)
- FOSDEM 2025 talk by yoziru: simple VCSEC data (lock state, sleep status, user presence) is available over BLE, while charging lives in INFOTAINMENT: "Can only talk to INFOTAINMENT when car is awake" [snippet] — [FOSDEM 2025 slides (search result)](https://fosdem.org/2025/events/attachments/fosdem-2025-4664-interacting-with-tesla-vehicles-locally-over-ble-using-esphome/slides/237047/20250201_ZQpnYZm.pdf)
- Teslemetry's HA integration marks Charge current, Charge limit, Charge switch, Charge cable lock and Charge port door as Bluetooth-capable [official] — [HA Teslemetry docs](https://www.home-assistant.io/integrations/teslemetry/)

### Inferences
- [inference] Commands: all three Worker commands (start, stop, set amps) are available over BLE in every project above. So are set-limit and (TeslaBleHttpProxy) charge schedules, though the design never writes the limit.
- [inference] Reads: SoC, charge limit, charging state and amps come from infotainment and are only fresh while the car is awake. A sleeping car gives retained/cached values, which "are not proof of freshness". The controller would need to treat stale BLE reads as unknown, the same as Tessie cache age. Plugged-in/charge-port and sleep state come from VCSEC and are available without waking.
- [inference] Wake: BLE *can* wake the car (explicit wake / commands). Commands auto-wake in TeslaBleHttpProxy, so "command over BLE while asleep" works with no cloud dependency.
- [inference] Presence: a BLE link or ha-tesla-ble's "Location" entity is a strong "car within ~10 m of the bridge" signal. That is effectively the repo's existing bluetooth presence feed (`scripts/ble-presence.py`, `POST /presence`) and could replace it. Note it is proximity to the bridge, not GPS. If the ESP32 sits near the garage, a car parked on the street might still count.
- [inference] Architecture gap: a Cloudflare Worker can't reach BLE. Local control needs an on-prem bridge (HA + ESPHome proxy, or TeslaBleHttpProxy). The Worker would call it through a tunnel (e.g. Cloudflare Tunnel) or HA would host the controller logic. Nothing found covers that hosting decision.
- [inference] Pairing a BLE key with the CHARGING_MANAGER role is the safest scope for this design: it can't unlock or drive, but can start/stop/set amps.

### Gaps
- No official Tesla documentation found listing which `charge_state` fields are available over BLE, or confirming that infotainment reads need the car awake beyond the FOSDEM snippet.
- The "max 3 BLE keys" claim is from one README and is unverified. Tesla's own key limit wasn't checked.
- Real-world BLE reliability through a garage wall wasn't quantified beyond "~5–10 m".

## 6. Tesla Scheduled Departure vs Scheduled Charging: semantics, API, and pitfalls with an external controller

### Takeaway
Since firmware 2024.26, Tesla's native scheduler is "charge schedules" (Start at and/or End by, per location, repeat or one-time) plus "precondition schedules" (departure time). The legacy `set_scheduled_charging` / `set_scheduled_departure` commands are "not recommended" from 2024.26. With only End by set, the car computes its own start time and **can start immediately on plug-in** if time is short, or when the next schedule is more than 18 h away. Those would be charges the controller didn't start. Tesla gives no official statement on whether an API `charge_start` overrides a pending schedule. One forum report says it does.

### Cited Findings
- Charge schedule semantics (Model Y manual):
  - "Start at" only: the vehicle "begins charging at the specified time and continues until your charge limit is reached".
  - "End by" only: the vehicle "briefly draws power when plugging in for scheduled charging (you may hear clicking)" to calculate its start. Example: End by 2 AM with 2 h needed, plugged in at 9 PM, starts at midnight.
  - "Tesla recommends that you charge until your planned departure time" by setting it as End by.

  [official] — [Tesla Model Y manual: Scheduled Precondition and Charge](https://service.tesla.com/docs/Public/diy/modely/en_us/GUID-9C2F6258-81FB-484C-B16A-AF4238EDF028.html)
- "There are scenarios where Scheduled Charging starts immediately… when Model Y is plugged in":
  - "During a scheduled charge."
  - "Up to 6 hours after the start of a scheduled charge, if there is no specified End by time."
  - "When the next scheduled charge is more than 18 hours away and not the current day."
  - "When you haven't configured a Start at time and there is not enough time to reach the charge limit by the End by time."

  It also won't auto-start if plugged in within 6 h after an End by time, "unless there is another scheduled charge" [official] — [Tesla Model Y manual](https://service.tesla.com/docs/Public/diy/modely/en_us/GUID-9C2F6258-81FB-484C-B16A-AF4238EDF028.html)
- Other schedule rules [official] — [Tesla Model Y manual](https://service.tesla.com/docs/Public/diy/modely/en_us/GUID-9C2F6258-81FB-484C-B16A-AF4238EDF028.html):
  - Overlapping schedules merge: "the vehicle uses the largest block of time for charging"; e.g. 2:00–2:30 + 3:00–5:00 becomes 2:00–5:00.
  - Schedules are saved per location and "can only be used when you return to the same approximate physical location".
  - Without Repeat Weekly a schedule runs once, then is disabled "until you manually re-enable" it.
  - Schedules are ignored at fast chargers.
  - Schedules are accessible in the Tesla app v4.34.5+.
- Preconditioning: "Model Y automatically calculates when it needs to start preconditioning… so that the cabin climate and Battery are preconditioned by your departure time". Unplugged, preconditioning runs unless in Low Power Mode [official] — [Tesla Model Y manual](https://service.tesla.com/docs/Public/diy/modely/en_us/GUID-9C2F6258-81FB-484C-B16A-AF4238EDF028.html)
- Older (pre-2024.26) Model 3/S manuals: with off-peak charging the car aims to finish by the end of off-peak (default 6 am), and "If given sufficient time to charge, charging may stop at 6am, even if your scheduled departure is later" [snippet, older] — [Tesla manual search results](https://www.tesla.com/ownersmanual/2012_2020_models/en_au/GUID-76995CEC-6402-4BFF-99FA-CEFA36E64A19.html)
- 2024-08-30: charging and preconditioning schedule commands added to Fleet API; "These should be preferred over the scheduled charging and departure commands"; requires firmware 2024.26+ [official] — [Fleet API announcements](https://developer.tesla.com/docs/fleet-api/announcements)
- `set_scheduled_departure` and `set_scheduled_charging`: "not recommended beginning with firmware version 2024.26". Times are minutes after midnight, vehicle local (120 = 2:00). Existing schedules are read via `vehicle_data` with `charge_schedule_data` / `preconditioning_schedule_data` [official] — [Fleet API vehicle commands](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-commands)
- Sources disagree on the legacy `set_scheduled_charging` time: Tesla's docs describe it as "a time at which charging should be completed" [official — [Fleet API vehicle commands](https://developer.tesla.com/docs/fleet-api/endpoints/vehicle-commands)]. HA's Teslemetry docs describe it as "the time the vehicle should start charging" [official — [HA Teslemetry](https://www.home-assistant.io/integrations/teslemetry/)].
- API start vs schedule: a TMC user on fw 2024.20.1 reports Octopus "would trigger the charge by sending an API call, and the car starts charging, overriding the car settings" [snippet/forum] — [TMC thread](https://teslamotorsclub.com/tmc/threads/intelligent-octopus-go-fails-to-start-the-change.329521). No official Tesla statement found.
- Other forum anecdotes [forum/snippet] — [TMC thread](https://teslamotorsclub.com/tmc/threads/charges-whenever-plugged-in-regardless-of-scheduled-charging-or-stopping-it.287545/):
  - After tapping "Stop Charging", the car restarted on its own at a scheduled time.
  - The car may start early "if it thinks extra time is needed" at reduced amperage.
- The Tessie HA maintainer notes the car "blocks charging when a schedule is set" [forum] — [HA community](https://community.home-assistant.io/t/add-schedule-charging-departure-features-to-tessie-integration/666371)
- Repo context: SPEC.md keeps the native 11:00–14:00 schedule and resolves the two-schedulers conflict with an adoption rule. In-window charging nobody claimed is adopted as a system session, and the app schedule's END time bounds the backstop at 14:00 [code] — [SPEC.md](../../../../SPEC.md) (Tessie section)

### Inferences
- [inference] Native "ready by departure" (End by = departure) won't respect this design's constraints. It knows nothing of the FoxESS reserve, the "nothing before ~05:30" rule, or the free 11:00 window. It may start at whatever hour it computes, or immediately on plug-in when time is short. Those are charges the controller didn't start, so invariant 6 forbids stopping them, and they draw house battery or paid grid. **Recommendation:** compute "ready by departure" in the controller and command start/amps itself. Leave any native End-by schedule off, and keep only the Start-at/End-by 11:00–14:00 backstop.
- [inference] Pitfall check for the kept 11:00–14:00 daily schedule:
  - Plug-in 14:00–20:00 is covered by the "6 h after End by" rule (no auto-start).
  - After 20:00 the next schedule (11:00) is <18 h away, so the car waits.
  - So a *daily* schedule is safe. A weekday-only or one-time schedule is not: e.g. Friday evening with the next schedule on Monday is >18 h away and "not the current day", so an immediate paid/house-battery charge would start on plug-in.
  - A one-time schedule also silently disables itself after one run, which kills the backstop.
- [inference] If "ready by departure" were done with native features anyway, the modern route is `add_charge_schedule` (one_time=true, start/end at home lat/lon) via Tessie or Teslemetry. It would be a new class of car write (schedule state) that must be cleaned up, and Tessie requires lat/lon.
- [inference] Reading the owner's native departure time (set in the Tesla app) as an *input* is lower risk than writing it. Teslemetry exposes "Scheduled departure time", and Fleet `vehicle_data` exposes `preconditioning_schedule_data`, so the owner sets departure in the Tesla app and the controller plans around it.
- [inference] A schedule-pending car plus API `charge_start` evidently works in this repo today: morning DUMPING runs with the native 11:00 schedule kept, per SPEC. That is design evidence, not a Tesla guarantee, and needs re-verification after firmware updates.

### Gaps
- No official Tesla statement on: whether API/app "Start Charging" overrides a pending charge or precondition schedule, and for how long (until unplug? until next schedule?); and whether `charge_stop` during a schedule window lets the schedule restart it.
- Didn't verify whether Tessie `/state` returns `charge_schedule_data` / `preconditioning_schedule_data` or the legacy `scheduled_departure_time` fields.
- Tesla's owner-manual pages on tesla.com return 403 to automated fetches. The Model Y text above came from the service.tesla.com mirror (current firmware version not stated on page).

## 7. Google Calendar-driven automations in HA (triggers, event fields, travel time, prior art)

### Takeaway
HA provides everything needed:
- the Google Calendar integration (one entity per calendar)
- calendar triggers with offsets, exposing summary, description, location and start/end
- `calendar.get_events` for look-ahead planning
- Waze (free, cloud-polled) or Google Routes API travel time actions that return data

No ready-made blueprint sets an EV departure time from calendar events. Existing community builds precondition the cabin or bump the charge limit, not ready-by charging.

### Cited Findings
- Google Calendar integration:
  - Credentials: OAuth "Web Auth" application credentials. Publish the Google app, else "your credentials will expire every 7 days"; new credentials can take "up to five hours" to activate. Read/Write (default) or Read-only. Action `google.create_event`.
  - Entity attributes: `message`, `description`, `location`, `start_time`, `end_time`, `all_day`.
  - Each calendar entity tracks a single upcoming event and "can't handle multiple events with the same start time, or overlapping events".
  - Legacy `google_calendars.yaml` (`search`, `offset` default `!!`) is "no longer automatically populated" and not recommended.

  [official] — [HA Google Calendar](https://www.home-assistant.io/integrations/google/)
- Calendar trigger: `trigger: calendar`, `event: start|end`, `entity_id`, optional `offset: -00:15:00`. "Calendars are read once every 15 minutes", so events <15 min away may not fire. Use mode `queued`/`parallel`. The official keyword-filter example is `value_template: "{{ 'Front Lights' in trigger.calendar_event.summary }}"` [official] — [HA Calendar](https://www.home-assistant.io/integrations/calendar/)
- Trigger variables: `trigger.offset`, `trigger.calendar_event.summary/start/end/all_day/description/location/status/uid/rrule/recurrence_id`. "The time zone of start and end depends on the calendar integration" [official] — [HA automation templating](https://www.home-assistant.io/docs/automation/templating/)
- `calendar.get_events`: `start_date_time` (default now), `end_date_time` (exclusive) **or** `duration` (e.g. `hours: 24`). It takes calendar entities as target and needs a response variable. The response is keyed by entity, with `events[]` of `summary`, `description`, `start`, `end`, `location` [official] — [HA action calendar.get_events](https://www.home-assistant.io/actions/calendar.get_events/)
- Waze Travel Time: cloud polling every 5 min (polling can be disabled and the update driven by automation). Origin/destination accept an address, "lat, lon", an entity with a location (`device_tracker`, `person`, `zone.home`) or a zone friendly name. Action `waze_travel_time.get_travel_times` returns route alternatives and travel times. Region examples are US/EU [official] — [HA Waze Travel Time](https://www.home-assistant.io/integrations/waze_travel_time/)
- Google Maps Travel Time:
  - Uses the Routes API and needs an API key with billing.
  - Traffic-aware sensors update every 10 min (~144 calls/day), "cannot be decreased" unless polling is disabled and updates are automation-driven.
  - Free tiers: Compute Routes Pro 5,000/month, Essentials 10,000/month; suggested quota ≤161/day for Pro.
  - Actions `google_travel_time.get_travel_times` and `get_transit_times` return data.

  [official] — [HA Google Travel Time](https://www.home-assistant.io/integrations/google_travel_time/)
- Prior art, posted 2023-11-15, updated code privately 2025-01-24 [forum] — [HA community: Tesla / Google Calendar show and tell](https://community.home-assistant.io/t/tesla-google-calendar-integration-show-and-tell/641068):
  - Stack: Tesla Custom (HACS) integration plus an external Python cron script.
  - Calendar: reads the next events across several Google calendars. Skips events with no location, all-day events, events ≤07:30, events with description flag `ha_no_precondition`, and events within 250 m of the car. `ha_no_linger` uses the event end instead.
  - Departure: geocodes with Google and gets travel time from Google directions from the car's location. Departure = start − travel − 5 min.
  - Car action: writes `input_datetime.tesla_next_journey_preheat_time` and preconditions climate. It cancels when `user_present` turns on, and it **does not set departure or charge**.
  - Author: Google API auth was "the faffiest part".
- Prior art, posted 2024-09-17 [forum] — [HA community: charge if appointment coming up](https://community.home-assistant.io/t/i-built-this-charge-the-car-and-ignore-energy-prices-if-theres-an-appointment-coming-up/771824):
  - Daily at 00:05, `calendar.get_events` 24 h ahead.
  - Matches `location` containing "hamburg", requires car within 50 km and plugged in with SoC <65%.
  - Then sets the charge limit to 80% and switches the wallbox out of eco mode.
  - Never restores the settings.
- No single ready-made blueprint found that maps calendar events to a Tesla departure time. Related: "Calendar Notifications & Actions" blueprint (HA 2024.6+), "Smart travel" blueprint (next-day events with location), "Energy Management System for Car Charging (Surplus, Trip, Calendar)" [snippet] — [Calendar Notifications & Actions](https://community.home-assistant.io/t/612326), [Smart travel blueprint](https://community.home-assistant.io/t/smart-travel-blueprint/1010503), [EMS for car charging](https://community.home-assistant.io/t/energy-management-system-for-car-charging-surplus-trip-calendar/744069)

### Inferences
- [inference] Pattern that fits the design: a nightly (e.g. 21:00) HA automation that does the following.
  1. Run `calendar.get_events` over a dedicated "Car" calendar (one entity per calendar, which avoids the single-upcoming-event limit) for the next day.
  2. Take the first timed event with a location.
  3. Call `waze_travel_time.get_travel_times` (free) from `zone.home` to the event location for duration and distance.
  4. Compute departure = start − travel − buffer, and trip energy from distance.
  5. POST {departure, target % or km} to the Worker with a bearer key, mirroring the existing `/presence` route.

  The Worker keeps all safety logic. HA is just an input source.
- [inference] Calendar trigger offsets suit the "nudge the owner" side (e.g. a notification 12 h before), but planning should use `get_events`. The 15-min calendar poll and single-event entity state make triggers poor for computing a plan.
- [inference] The Worker could also read Google Calendar directly via the Google Calendar API and skip HA. That needs a published OAuth app and refresh-token storage in a Worker secret. Prior art says Google OAuth setup is the painful part either way.
- [inference] Keyword/description conventions from prior art worth copying: an opt-out flag in the description (`ha_no_precondition` style), skipping all-day events, skipping events near home, and using event end for drop-off trips.

### Gaps
- Waze region list (whether "AU" is a valid region) wasn't confirmed on the fetched page.
- Teslemetry/Tessie travel features weren't checked: Tessie exposes "State of charge at arrival" for the active nav route only.
- The "EMS for Car Charging (Surplus, Trip, Calendar)" thread wasn't fetched. It may contain a calendar→trip-energy implementation worth reading.
- kWh-per-km for the Model Y LR (to convert trip km into a target %) wasn't researched here.
