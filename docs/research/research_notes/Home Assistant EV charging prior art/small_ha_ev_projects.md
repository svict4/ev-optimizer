# Smaller Home Assistant EV smart-charging projects: departure/ready-by times and home batteries

Researched 2026-12-18. Method: the repos were shallow-cloned and their source read, then checked against
READMEs, changelogs and HA community forum threads. The GitHub REST API and github.com HTML were blocked
from the research sandbox, so star, issue and release counts come from shields.io JSON badges, which call
the GitHub API on our behalf, on 2026-12-18. Each finding carries a verification tag:

- **[code]**: read in the source at the linked commit
- **[README]** / **[docs]** / **[changelog]**: the project's own documentation, not checked against code
- **[forum]**: an HA community thread (author claims unless noted)
- **[inference]**: my conclusion, not stated by the project

Design these are compared against ("the design"): a TypeScript Cloudflare Worker on a Brisbane house with
a FoxESS 15 kW hybrid inverter, a 42 kWh battery, 6.6 kW PV and a Tesla Model Y LR on 11 kW three-phase AC
via Tessie (start/stop/amps). Grid power is free 11:00–14:00. Each morning the Worker moves home-battery
energy above a forecast house reserve into the car, then charges free in the window, then soaks PV. The
planned "ready by departure" feature has: a departure time plus a target % or trip km; battery-only by
default, with an optional paid grid top-up; the car's own charge limit is never overridden; nothing goes
into the car before ~05:30; maybe Google Calendar later.

Commits read: HESC/EV-Control Pro `c2fdf124`, EV Trip Planner `1281ac77`, EV Smart Charging (jonasbkarlsson)
`d74bb852`, EV Smart Charger (antbald) `e557e311`, evSolarCharger `bba86119`, SolarCharger `25e9eb09`,
TeslaSolarCharger `e342e39d`.

## Q1. HESC / EV-Control Pro (satscan1): what does it do, and how does it plan, use departure times and treat the home battery?

### Takeaway
HESC was renamed **EV-Control Pro** in v5.0.0 (15 Dec 2026). It is a very active, large (~21k lines of Python) but
barely-adopted (2 stars) HACS integration. It plans grid charging into the cheapest 15-minute slots before a
per-weekday ready time, after crediting forecast solar. The home battery gets priority on the sun. The car only
takes battery energy that a separate SatScan app ("Batterijplan Pro") releases, and that is an experiment that is
off by default. It controls the wallbox, not the Tesla. It has the best planning UI of the group (weekly rhythm,
one-off overrides, vacation) and a clean "battery planner releases kWh per quarter to the EV planner" interface.

### Cited Findings
- **Identity/maturity.** README title "EV-Control Pro — Smart EV Charging Management … the successor of HESC". v5.0.0 "No Stress" (15-12-2026): "HESC is now EV-Control Pro … settings, entities and history stay". Latest v5.0.1 (18-12-2026). The integration domain is still `hesc_v4` [README/changelog] — [README](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/README.md), [CHANGELOG](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/CHANGELOG.md), [manifest.json](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/manifest.json)
- satscan1/ev-control-pro: 2 stars, 1 open issue, release v5.0.1 [shields.io] — [stars](https://img.shields.io/github/stars/satscan1/ev-control-pro.json), [release](https://img.shields.io/github/v/release/satscan1/ev-control-pro.json?include_prereleases)
- License GPL-3.0 [code] — [LICENSE](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/LICENSE)
- No tests are published. Module docstrings cite parity tests (`tests/integration/test_plan_parity.py`, `test_kickstart_parity.py`) that are not in the repo [code] — [plan.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/plan.py)
- HA forum thread: first post 7 Oct 2026 (v1.4.0 → v3.1.1 by 25 Oct). All 4 replies are by the author. "Only the Wallbox has been tested in practice." "HESC never controls the home battery itself." [forum] — [HESC thread](https://community.home-assistant.io/t/hesc-home-ev-solar-control-charge-your-ev-the-cheapest-way-with-sun-and-grid/1027740)
- **Planning algorithm** [code, `plan.compute`]. The plan is a line-by-line port of the v2 Jinja template:
  - `need_kwh = max(goal − soc, 0)/100 × capacity`.
  - Solar credit: walk the Solcast `detailedForecast` half-hours between now and the deadline, using **`pv_estimate10`** (P10, the pessimistic forecast). Count a slot only when it passes start/hold hysteresis (`p_start` default 2000 W, `p_hold` 1500 W). Credit `min(max(pv_kW − 0.4, 0), charge_kW) × 0.5 h`, i.e. a fixed 0.4 kW house baseload is subtracted.
  - `solar_kwh = min(credit, need)`, `grid_kwh = need − solar_kwh`, `n = ceil(grid_kwh/(kW×0.25))` quarters.
  - Pick the `n` cheapest quarters ending before the deadline from today+tomorrow prices. Beyond known prices, use a price forecast with a `penalty` added to sort order (default 0.02).
  - Output includes `short_of_time` (`n` > quarters available), `prices_complete` and `deadline`.
  — [plan.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/plan.py)
- **Ready time UI** [README + code]:
  - "Rhythm": a standard ready time and battery %, with each weekday on/off or given its own time/%.
  - "This time only": skip the next time, another time or %, or "charge now".
  - "Calendar": single days off/extra and vacation ranges.
  - "Reminder: not plugged in" in the evening.
  - In code, `planning.py` has `day_plan`, `next_moment`, `set_once`, `set_vacation`, `expire` (one-offs expire after use).
  — [README §6](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/README.md), [planning.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/planning.py)
- HESC's only use of an HA calendar entity: it finds the Workday integration's calendar and reads holidays via `calendar.get_events` (blocking, `return_response=True`). Ready times do not come from a calendar [code] — [coordinator.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/coordinator.py), [pricefetch.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/pricefetch.py)
- **Trip distance:** none. Targets are % only. For cars without an SoC sensor there is a learned `need_kwh` [code] — [plan.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/plan.py)
- **Home battery, "kickstart"** [code]:
  - `home_need = (100 − home_soc)/100 × kWh`.
  - `sun_left_today` is the sum of the remaining P10 forecast minus 0.4 kW.
  - `spare = sun_left_today − 1.2 × home_need`.
  - The charger in solar mode is released only when `spare` ≥ a minimum EV kWh, at most `maxDay` releases/day (default 1), 30 min apart. It pauses when the sun left is "only just enough for the home batteries".
  - So the home battery has priority on PV, and the car never drains it in this path.
  — [kickstart.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/kickstart.py)
- **Home battery, "car from home battery" experiment** (off by default) [code]:
  - Batterijplan Pro publishes `ems_vrij_voor_auto`, the kWh the car may take tonight, per quarter, 23:00–07:00.
  - HESC only *labels* its planned quarters `thuisbatterij` (home battery) versus `net` (grid). It "never changes the charge plan … never delivers anything from the battery: Pro steers the battery".
  - The value is used only if quality == `actueel`, health == `gezond` and age ≤ 30 min. Otherwise HESC falls back to all-grid.
  — [auto_batterij.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/auto_batterij.py)
- **Safety:** a hard rule that HESC never writes installer/house settings (ICP max, fuse, circuit limits). It only writes the charging current and the chosen charger mode/switch [code] — [safety.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/safety.py)
- **Integrations:** plug-and-play chargers are Wallbox, Peblar, Alfen, go-e, Wattpilot, SMA, evcc and Ohme. Zappi and Easee need extra setup; "Other" is manual. Price sources include Amber (Australia), Tibber, Nord Pool, Octopus and others, plus a "Price list in a sensor" option. There is shadow mode [README]. Tesla appears only as a regex for auto-finding SoC sensors; no Tesla car control [code] — [README §3](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/README.md), [ev_soc_finder.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/ev_soc_finder.py)
- **Tariffs:** a contract model with dynamic or fixed prices and day/night off-peak hours (NL 23–07, BE 22–07, weekend/holiday rules) [code] — [contract/daluren.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/contract/daluren.py)

### Inferences
- A fixed 11:00–14:00 free window could probably be expressed via "Price list in a sensor" (a template sensor with price 0 in the window). The planner would then pick those quarters if the deadline is after 14:00. The built-in contract model has no "free midday" concept.
- GPL-3.0 means code can't be copied into this repo without relicensing implications. Borrow ideas only.
- The Pro→HESC "kWh released for the car per quarter, with freshness/health gating" contract is a good template if battery planning later moves into HA (e.g. Predbat) while EV control stays in the Worker.

### Gaps
- How Batterijplan Pro computes `vrij_voor_auto` (its house reserve logic) is not in this repo. Batterijplan Pro's source was not located.
- The current open-issue count on the old repo name is unknown (shields covers the renamed repo only).

## Q2. EV Trip Planner (informatico-madrid): trip model, km→kWh, EMHASS link

### Takeaway
A trip-centric planner: recurring weekly and one-off trips with km or kWh feed a backward-propagating energy chain. The output is an
EMHASS deferrable-load profile (168 h). It is the only project here that converts **trip km → kWh**. It does no charge control
of its own (the README says vehicle control is "not yet connected end-to-end") and has no home-battery logic, which is left to EMHASS. It is tiny in
adoption (4 stars) and its codebase is openly AI-generated.

### Cited Findings
- 4 stars, 0 open issues, latest release v0.8.2 (tag 27 Oct 2026) [shields.io/git]. Last commit 27 Oct 2026 [code] — [stars](https://img.shields.io/github/stars/informatico-madrid/ha-ev-trip-planner.json), [CHANGELOG](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/CHANGELOG.md)
- MIT license. Project started 18 Nov 2025 (Milestone 0). The README calls it "an AI-assisted development laboratory … 12,000+ lines". v0.8.2 changelog: "2762 Python tests passed". The repo has 152 `test_*.py` files plus Playwright E2E [README/changelog/code] — [README](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/README.md), [ROADMAP](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/ROADMAP.md)
- **Trip input:** services `ev_trip_planner.add_recurring_trip` (`dia_semana`, `hora`, `km`, `kwh`, `descripcion`) and `add_punctual_trip` (`datetime`, `km`, `kwh`), plus edit/delete/pause/resume and a native panel. Roadmap M3.2 adds "consumption profiles by trip type (urban / highway / mixed)" and auto-cleanup of past one-off trips [README/roadmap] — [README Usage](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/README.md), [ROADMAP](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/ROADMAP.md)
- **km→kWh** [code]:
  - `_trip_energy` uses an explicit `kwh` when present (including 0). Otherwise `calcular_energia_kwh(km, consumption_kwh_per_km)` = km × kWh/km.
  - Defaults: `DEFAULT_CONSUMPTION = 0.15` kWh/km, `DEFAULT_SAFETY_MARGIN = 10` % of capacity, `DEFAULT_CHARGING_POWER = 11.0` kW. There is also a charging efficiency and a standby SoC-loss-per-hour term.
  — [energy_chain.py](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/custom_components/ev_trip_planner/calculations/energy_chain.py), [utils.py](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/custom_components/ev_trip_planner/utils.py), [const.py](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/custom_components/ev_trip_planner/const.py)
- **Chained trips** [code]. `_departure_targets` walks trips backward:
  - `reserve = capacity × safety_margin%`.
  - `carry = max(reserve, following + idle_loss − next_window_charge)`.
  - `target[i] = energy[i] + carry`.
  - Demand that the next charging window can't supply is pushed onto earlier windows. Targets may exceed capacity, and the shortfall is kept rather than hidden.
  — [energy_chain.py](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/custom_components/ev_trip_planner/calculations/energy_chain.py)
- **Degradation-aware SoC cap** [code]: `risk = t_hours × (soc_post_trip − 35)/65`; `limit = 35 + 65/(1 + risk/t_base)`, clamped to 35–100 %, with `t_base` default 24 h. Long idle at high SoC lowers the cap — [core.py](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/custom_components/ev_trip_planner/calculations/core.py)
- **EMHASS link** [code + README]:
  - Per trip: `total_hours = kWh/power_kW`, `end_timestep = min(hours until deadline, 168)`, `is_single_constant: True`.
  - Publishes `sensor.emhass_perfil_diferible_{vehicle}` with `power_profile_watts` (168 values), plus per-index sensors (pool 0–49).
  - The user POSTs this to EMHASS `dayahead-optim` from a `shell_command`.
  — [schedule.py](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/custom_components/ev_trip_planner/calculations/schedule.py), [README EMHASS](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/README.md)
- **Control status:** "Vehicle Control (4 strategies: switch, service, script, external) … implementation code exists but automatic charge control is not yet connected end-to-end." Roadmap M3: "Presence monitor logic … is NOT connected to vehicle control" [README/roadmap] — [README](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/README.md)
- v0.8.2 fixed past one-off trips consuming the measured SoC a second time and requesting a full recharge ("next trip requests two charging hours instead of eight") [changelog] — [CHANGELOG](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/CHANGELOG.md)
- No home-battery or calendar code found. A grep for home/house battery and calendar entities in `custom_components` found nothing relevant [code] — [repo](https://github.com/informatico-madrid/ha-ev-trip-planner/tree/1281ac7745d67077cffedaba769ab7987b76aee7/custom_components/ev_trip_planner)

### Inferences
- Home battery and tariff handling happen only through EMHASS's own optimiser. The project has no reserve logic and no fixed-window tariff of its own.
- The trip model (explicit kWh overrides km; consumption per trip type; % safety margin; efficiency; expiring past trips) is the most reusable part for "target % or trip km".

### Gaps
- Not checked: whether EMHASS's treatment of a deferrable EV load with a battery-SoC floor matches the design's reserve semantics. That belongs to EMHASS research.

## Q3. EV Smart Charging (jonasbkarlsson): completion time and price-based scheduling

### Takeaway
The mature, widely used price scheduler: 336 stars, MIT, about 148 tests, active (commits 13 Dec 2026). It
picks the cheapest 15-minute slots between an earliest-start time and a completion time to reach the **car's own
charge-limit entity**. It has **no solar and no home-battery logic**. The relevant parts are the clean
start-time/completion-time model, using the car's limit as target, and a generic price format that can encode a
free window.

### Cited Findings
- 336 stars, 72 open issues, latest release v2.6.1 (tag 31 Oct 2026). Commits continue to 13 Dec 2026 ("Avoid frequent low SOC charging sessions"). MIT (2022). The repo has a pytest suite across HA versions (45 test files) [shields/git/code] — [stars](https://img.shields.io/github/stars/jonasbkarlsson/ev_smart_charging.json), [issues](https://img.shields.io/github/issues/jonasbkarlsson/ev_smart_charging.json), [LICENSE](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/LICENSE)
- **Inputs** [README]:
  - `select.…_charge_start_time` is "the earliest time of the day for the charging to start". `select.…_charge_completion_time` is "the latest time of the day for charging to reach the target". Both are a single daily value in 15-minute steps, settable by `select.select_option`.
  - `number.…_charging_speed` is in %/hour (e.g. 11/77 × 100 = 14.3).
  - Optional minimum SoC "independently of the electricity price", price limit, "low SOC charging" and "keep charger on" for preconditioning.
  — [README](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/README.md)
- **Target = the car's limit.** "EV target SOC entity … If not provided, 100 is assumed." Config flow auto-detects the Tesla Fleet SoC and "Target SOC (Charge Limit)" sensors [README + code] — [README](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/README.md), [helpers/config_flow.py](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/custom_components/ev_smart_charging/helpers/config_flow.py)
- **Algorithm** [code]:
  - `quarters = f(soc, target, %/h)`. The window runs from max(now, start time) to the completion time.
  - Continuous mode: slide a window of `quarters` and take the minimum price sum.
  - Non-continuous mode: sort by price and take the cheapest `quarters`. On a price tie in the same hour, prefer quarters adjacent to already-selected ones.
  - If the window is shorter than needed, select every quarter in it.
  - A separate min-SoC schedule ignores the price limit. Whichever schedule has more charging quarters wins.
  — [helpers/coordinator.py](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/custom_components/ev_smart_charging/helpers/coordinator.py)
- The schedule is computed when tomorrow's prices arrive, or when before the completion time; "When the automatic charging has started, changes of settings will not have any effect." [README] — [README](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/README.md)
- **Control:** sets a switch/input_boolean `on`/`off`, or "Charging control by EV integration" with an `ev_connected` switch driven by automation. It optionally verifies a "Charging state entity" and retries the start if not charging. Auto-connects to VW We Connect ID, **Tesla Fleet** and OCPP [README] — [README](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/README.md)
- **Low-SoC hysteresis:** "After a low SOC charging session, a new session is only started if the SOC drops 2 percentage points below the low SOC charging level … A new connection always allows a new session" [README] — [README](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/README.md)
- **Tariff:** native Nord Pool, Energi Data Service, GE-Spot, Entso-e, TGE and Strømligning, or a "generic price format" template sensor that "can be used … to construct other special price information"; 15- or 60-minute intervals [README] — [README](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/README.md)

### Inferences
- A fixed free 11:00–14:00 window can be expressed with a generic-format template sensor (price 0 in the window, the flat rate elsewhere). With completion time 14:00 or later it would then charge in the window.
- No home-battery awareness at all. If used on this site with the FoxESS in Self-Use, its "cheap" night slots would silently drain the house battery (the same masking problem antbald fixes in v2.4.0, below).
- The "earliest start time" select maps directly onto the design's "nothing before 05:30" rule.

### Gaps
- Open issue themes (72 open) were not reviewed, because of the GitHub API block.

## Q4. EV Smart Charger (antbald): solar plus home-battery-aware charging with a car-ready deadline

### Takeaway
The closest HA analogue to the design. "Night Smart Charge" charges the car **from the home battery overnight**
when tomorrow's PV forecast is good. There are per-weekday "Car Ready" flags with a deadline, a deadline-feasibility check
with battery→grid escalation, grid-outage pause/resume, and a Priority Balancer with daily EV/home SoC targets. Active
(v2.18.0, 10 Dec 2026), MIT, about 428 tests, 24 stars. **Key contrast:** since v2.17.0, Car Ready *overrides* the home-battery
minimum (drains to the inverter floor). The design does the opposite (house reserve first). The reserve is also a flat %, not a forecast.

### Cited Findings
- 24 stars, 4 open issues, v2.18.0 (10 Dec 2026), MIT. 41 test files and about 428 `test_` functions, plus a GitHub Actions test workflow [shields/git/code] — [stars](https://img.shields.io/github/stars/antbald/ha-ev-smart-charger.json), [LICENSE](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/LICENSE), [tests](https://github.com/antbald/ha-ev-smart-charger/tree/e557e31175840c6f33c68d89faaf223a6d561941/tests)
- Forum thread first post 6 Nov 2025, little engagement (2 visible replies, last May 2026). The author says Tesla vehicles were tested "using the standard API to monitor battery SOC" [forum] — [EV Smart Charger thread](https://community.home-assistant.io/t/ev-smart-charger-intelligent-solar-battery-aware-ev-charging-for-home-assistant-hacs/948089)
- **Control surface:** the wallbox needs an on/off switch (or Start+Stop buttons) and a current entity (`number`/`input_number`/`select`/`input_select`). It writes only the charger: the only `services.async_call` sites are the charger controller, boost, manual stop and notifications. There are no inverter writes [README + code] — [README](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/README.md), [charger_controller.py](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/custom_components/ev_smart_charger/charger_controller.py)
- **Priority order:** Stop(0) > Force(1) > Boost(2) > Smart Charger Blocker(3) > Night Smart Charge(4) > Priority Balancer(5, advisory) > Solar Surplus(6). Lower priorities act only when no higher one "holds ownership" [docs] — [user-guide](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md)
- **Night Smart Charge mode selection** [docs + code]:
  - Activates at `evsc_night_charge_time` (default 01:00).
  - **Battery mode** applies if PV forecast ≥ `evsc_min_solar_forecast_threshold` (default 20 kWh) AND `use_home_battery` AND NOT `preserve_home_battery` AND home SoC > `evsc_home_battery_min_soc` (default 20 %). Otherwise **Grid mode**.
  - "Battery mode" just runs the charger at the night amps and lets the inverter cover it from the battery, monitored every 15 s.
  — [user-guide §Night Smart Charge](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md), [night_smart_charge.py](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/custom_components/ev_smart_charger/night_smart_charge.py)
- **Departure model** [docs + code]:
  - One `evsc_car_ready_time` (default 08:00), with per-weekday `evsc_car_ready_<day>` switches (Mon–Fri on, Sat/Sun off) and per-weekday EV targets `evsc_ev_min_soc_<day>`.
  - "The flag (and the EV target) read are those of the target day — the day of the car-ready deadline — so a window opening Saturday 23:00 uses Sunday's flag and Sunday's EV target."
  - Late plug-in after the night start triggers an immediate session.
  — [user-guide](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md)
- **Feasibility** [code]:
  - `_estimate_hours_to_target(amps)`: energy = (target − soc)% × capacity; power = amps × voltage × **0.9**.
  - `_check_deadline_feasibility`: warns once per session, "EV may not reach X% by HH:MM", and never blocks charging.
  - `_escalate_to_grid_if_deadline_at_risk`: if battery mode was throttled below the night amps and the estimate exceeds the hours left, it stops and restarts in grid mode, unless `grid_available` is false.
  — [night_smart_charge.py](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/custom_components/ev_smart_charger/night_smart_charge.py)
- **Home battery reserve vs car-ready** [code + docs]. With Car Ready ON for the target day, "the minimum is ignored and battery mode starts anyway … the inverter's own floor ends the drain". One notification is sent per session when home SoC reaches the minimum. With Car Ready OFF, the minimum protects the battery (skip, or wait for solar) — [night_smart_charge.py](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/custom_components/ev_smart_charger/night_smart_charge.py), [user-guide §Car-ready guarantee](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md)
- **"Masking" protection (v2.4.0, issue #33)** [code]: on "battery first" hybrids, grid mode can drain the home battery (the inverter covers the EV load). If battery discharge > threshold AND grid import < threshold AND home SoC ≤ min, it is treated as masking and grid mode stops, except on Car Ready days. Fail-safe: an unavailable SoC reads as 100 — [night_smart_charge.py](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/custom_components/ev_smart_charger/night_smart_charge.py)
- **Grid outage (v2.6.0/v2.15.0/v2.16.3)** [code + docs]. An optional `grid_available` binary sensor pauses grid mode when off for the sustain delay. It resumes only after the grid has been stable ON for 3 min; "an 'unknown' reading never counts as stable". Grid mode never starts while the grid is absent. There is a separate off-grid amperage ceiling — [night_smart_charge.py](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/custom_components/ev_smart_charger/night_smart_charge.py), [user-guide](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md)
- **Priority Balancer** [docs]: states `EV` (EV below today's target), `Home` (EV met, home below target, so Solar Surplus pauses) and `EV_Free`. It uses per-weekday `evsc_home_min_soc_<day>` (default 50 %). Disabled by default; a persistent warning is raised if home targets are set but the balancer is off — [user-guide §Priority Balancer](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md)
- **Daytime battery support** [docs]: `evsc_home_battery_min_soc` gates battery-assisted solar charging at `evsc_battery_support_amperage` (16 A). `evsc_battery_support_sunset_buffer` (60 min) blocks battery support near sunset "to prevent draining the home battery in the last minutes of fading solar" — [user-guide](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md)
- **Smart Charger Blocker** [docs]: stops any charger start between sunset and the night charge time (or sunrise), unless Force, Night or Boost owns the session — [user-guide](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md)
- **Solar Surplus** [docs]:
  - Amp ladder [6, 8, 10, 13, 16, 20, 24, 32] A at 230 V. Start at ≥ 6.5 A of surplus for 60 s; stop below 5.5 A.
  - Asymmetric response: "fast-down / slow-up". A consumption spike steps down in one move after 10 s, with at most one fast action per 30 s.
  — [user-guide §Solar Surplus](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md)
- **Tariff:** none. Night mode is time-based (sunset/sunrise/night start), with no price input [docs/forum] — [user-guide](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md)

### Inferences
- Tessie exposes `switch.tessie_charge` and `number.tessie_charge_current` (see the Tessie blueprint in Q7). antbald could therefore probably drive the Tesla as if it were the "wallbox". Untested here.
- The masking problem antbald describes is exactly the design's "one-sentence model" (EV load in Self-Use discharges the battery). antbald found it as a bug; the design uses it on purpose.
- Its reserve is a flat % with no house-load forecast and no "decaying reserve". Car Ready deliberately sacrifices the house battery, which conflicts with design invariant 1.

### Gaps
- Its PV forecast threshold uses a total-kWh forecast for tomorrow only. Not checked whether it also counts tomorrow's house load.

## Q5. flashg1 evSolarCharger → SolarCharger: Tesla-first solar charging with just-in-time ready-by

### Takeaway
evSolarCharger, a single 2,000-line blueprint, is **end-of-life** ("Support for evSolarCharger is ending … use
SolarCharger"; last commit Feb 2026). Its successor **SolarCharger** (HACS integration, MIT, v0.13.x, ~333 tests,
22 stars) is by an Australian author and supports **Tessie, Teslemetry, Tesla Fleet, Tesla Custom and local Tesla BLE**.
It has just-in-time "ready by" charging to the charge limit. Its home battery handling is only a **power** cap on a
"supply" source, with no energy reserve.

### Cited Findings
- evSolarCharger: README header "Support for evSolarCharger is ending … Please use SolarCharger". v3.0 dated 22/12/2025. Last commits Jan–Feb 2026 ("Ending support", "Updated doc"). 17 stars, 0 open issues, MIT [README/git/shields] — [evSolarCharger README](https://github.com/flashg1/evSolarCharger/blob/bba861198c344b891f11ee05676a726a0f516325/README.md), [stars](https://img.shields.io/github/stars/flashg1/evSolarCharger.json)
- evSolarCharger features: 7-day charge-limit schedule (default: use the car's limit), "just-in-time schedule charging to required charge limit using solar and grid if charge completion time is set", "charge more today if … next 3 days have higher charge limit", and "top up from secondary power source (eg. grid, battery)" via a power offset [README] — [README](https://github.com/flashg1/evSolarCharger/blob/bba861198c344b891f11ee05676a726a0f516325/README.md)
- SolarCharger: 22 stars, 3 open issues, latest v0.13.4. The changelog dates it 2026-10-18; the tag is on a 2026-12-06 commit. Status badge "work in progress"; MIT; about 333 test functions [shields/git/code] — [stars](https://img.shields.io/github/stars/flashg1/SolarCharger.json), [CHANGELOG](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/CHANGELOG.md), [tests](https://github.com/flashg1/SolarCharger/tree/25e9eb09b14db72010b3431b0d159e48191cd76e/custom_components/solarcharger/tests)
- **Integrations:** Tesla Custom (used by the author), Tesla BLE MQTT and ESPHome Tesla BLE (local), OCPP, Tesla Fleet, **Tessie** ("community tested"), Teslemetry (beta), plus several non-Tesla brands. There is a per-device implementation `tessie_charger.py` [README + code] — [README](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/README.md), [chargers/](https://github.com/flashg1/SolarCharger/tree/25e9eb09b14db72010b3431b0d159e48191cd76e/custom_components/solarcharger/chargers)
- **Just-in-time ready-by algorithm** [code, `scheduler.py`]:
  - `one_percent_duration = 3600 / max_charge_speed(%/h)`.
  - `need = (limit − soc) × one_percent + one_percent` (because "charge can decrease by 1% during charging at the beginning"), plus `6 × one_percent` if limit ≥ 100 ("SOC can be incorrect by 6%").
  - `propose_start = end_time − need`.
  - `max_charge_now` is set when `propose_start − 30 min × started_max_charge ≤ now`. That is a 30-minute grace once full-power charging has begun "to avoid time drift stopping charge". Before that, it charges on solar surplus only.
  - It can calibrate the max charge speed from observed charging.
  — [scheduler.py](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/custom_components/solarcharger/state_machine/scheduler.py)
- **Look-ahead:** "always consider tomorrow's charge limit as well as 3 days ahead" to reduce day-to-day limit differences (v0.13.1) [changelog] — [CHANGELOG](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/CHANGELOG.md)
- **Home battery = "supply cap"** [code]. If the supply net power sensor shows the source outputting more than `supply_power_limit`, the device is de-powered by the excess. A negative limit means "accept whatever output power". There is no SoC or energy reserve concept — [allocator.py](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/custom_components/solarcharger/modules/allocator.py)
- **Midnight behaviour (v0.13.3):** "Start charger at midnight to check today's new charge limit if 'Schedule charge' is enabled … set 'Start state' to 'Auto' and disable 'Fast charge mode' to avoid unexpected charging at midnight." [changelog] — [CHANGELOG](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/CHANGELOG.md)
- **Car presence:** ping/ICMP or Nmap device tracker as "Device presence sensor", updating HA up to 15 times on presence change [changelog/README] — [CHANGELOG](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/CHANGELOG.md)
- **Tariff:** no price model. "Compatible with night-time off-peak charging" through the min-current-between-times configuration [README] — [README](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/README.md)

### Inferences
- The 7-day charge-limit feature writes the car's charge limit (it is optional; the default uses the car's limit). On this site it must stay off to respect invariant 3.
- The midnight start-to-check behaviour would violate the design's "nothing into the car before 05:30" rule unless configured exactly as the changelog warns.
- Its JIT model is "latest start at full power", not a cost optimiser. That is fine for a site whose cheapest energy (battery surplus, free window) is time-fixed.

### Gaps
- `tessie_charger.py` entity mappings were not traced in detail (they inherit from `charger_chargeable_base.py`).

## Q6. TeslaSolarCharger (pkuehnel): HA-adjacent Tesla project with forecast-based home-battery reserve and charging targets

### Takeaway
Not an HA integration but a standalone Docker app (HA can be a data source). Since 2025 it is under a **proprietary,
source-available licence**: ideas only, no code reuse, and running it needs a licence. Algorithmically it is the
**closest match to the design's house reserve**. Its "dynamic home battery min SoC" is the SoC needed to bridge, on predicted
(solar − house) surplus, to the first hour after sunrise with positive surplus. Charging targets (SoC + date/time +
weekday repeats) carry a per-target `DischargeHomeBatteryToMinSoc` flag, which hands the car battery energy above that
dynamic floor.

### Cited Findings
- 166 stars, 82 open issues, v2.49.0 [shields] — [stars](https://img.shields.io/github/stars/pkuehnel/TeslaSolarCharger.json), [issues](https://img.shields.io/github/issues/pkuehnel/TeslaSolarCharger.json)
- License: "TeslaSolarCharger Proprietary License … source code … made available for inspection and transparency purposes. This software is not free to use … requires explicit permission from PK Software Service GmbH" [code] — [LICENSE](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/LICENSE)
- **Dynamic min SoC** [code, `HomeBatteryEnergyCalculator`]:
  - The target time is the next sunrise, advanced hour by hour "until first positive surplus". Optionally it is sunset (`ForceFullHomeBatteryBySunset`).
  - Uses hourly predicted surplus slices for up to 26 h.
  - `CalculateRequiredInitialStateOfChargePercent` simulates the battery from the minimum energy. It tracks the max energy shortfall below the minimum, applies charge power/efficiency limits, adds `DynamicMinSocCalculationBufferInPercent` and clamps to `HomeBatteryMaxDynamicMinSoc`.
  - A periodic job writes the result as the current `HomeBatteryMinSoc`.
  — [HomeBatteryEnergyCalculator.cs](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Server/Services/HomeBatteryEnergyCalculator.cs)
- **Charging targets** [code]: `DtoCarChargingTarget { TargetSoc?, DischargeHomeBatteryToMinSoc, TargetDate?, TargetTime, RepeatOnMondays…Sundays }`. Validation: either a date or a repetition is required, and if there is no TargetSoc then `DischargeHomeBatteryToMinSoc` must be true — [DtoCarChargingTarget.cs](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Shared/Dtos/Home/DtoCarChargingTarget.cs)
- **Battery → car energy for a target** [code]: `homeBatteryEnergyToCharge = (estimatedHomeBatterySocAtTime(target) − homeBatteryMinSocAtTime(target)) × HomeBatteryDischargingEnergy`. That is the battery energy projected to be above the dynamic floor at the departure time. If the target time has passed, it charges at full power immediately — [ChargingScheduleService.cs](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Server/Services/ChargingScheduleService.cs)
- **Surplus reservation for the battery** [code]: `ReserveHomeBatteryChargingEnergyFromSurplus` takes predicted surplus slices first for the home battery, up to `(minSoc − soc) × charging energy` and capped per slice at the battery's max charge power, before the car may plan on them — [ChargingScheduleService.cs](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Server/Services/ChargingScheduleService.cs)
- **Car limit handling** [code]: `GetActualTargetSoc` returns target+1 when the car-side limit equals the target while charging, "to force car to stop charging by itself". TSC also has set-charge-limit calls for Fleet API and BLE — [ChargingScheduleService.cs](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Server/Services/ChargingScheduleService.cs), [TeslaBleService.cs](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Server/Services/TeslaBleService.cs)
- Tests: about 150 C# files under `TeslaSolarCharger.Tests`, including `HomeBatteryEnergyCalculatorTests` and `ReserveHomeBatteryChargingEnergyFromSurplusTests` [code] — [tests](https://github.com/pkuehnel/TeslaSolarCharger/tree/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger.Tests)

### Inferences
- TSC's model is the design's model (a decaying house reserve with the bank above it glided into the car) generalised with a solar-surplus forecast. The design's reserve horizon is fixed at the free-window start (11:00). TSC's horizon is "first positive-surplus hour". On this site the right horizon is probably the earlier of the two.
- The proprietary licence and the Docker/C# stack rule out code reuse. Reading the algorithm for ideas is fine.
- TSC writes the Tesla charge limit, which conflicts with invariant 3.

### Gaps
- The house-consumption prediction behind `GetPredictedSurplusPerSlice` (history-based? profile?) was not traced.
- Tessie support in TSC was not verified (it talks to Fleet API and BLE directly).

## Q7. Other HA projects seen that combine EV + home battery + solar (only briefly checked)

### Takeaway
Three more were found. None is a strong match: forum-only claims, no Tesla car control, or no departure logic. SEM's
SoC-zone strategy and the PID "battery power as feedback" controller are worth knowing about as alternative control ideas.

### Cited Findings
- **SEM — Solar Energy Management** (traktore-org/sem-community), HACS [forum]:
  - Per-charger "Charge-by" deadline that fills from grid only when needed.
  - 4-zone home-battery SoC strategy: < 30 % the EV is blocked; 30–70 % surplus only; 70–90 % the battery may assist the EV in dips; > 90 % the EV may start without solar.
  - Tariffs: static, dynamic (Tibber/Nordpool/aWATTar), calendar-based HT/NT, and Amber beta (v1.4.6).
  - No Tesla car integration listed.
  - The author claims v1.5.0 "Quality Scale Platinum" and 1,648 tests. Threads run Apr–Aug 2026 (v1.7.5).
  - Not code-verified.
  — [SEM thread](https://community.home-assistant.io/t/solar-energy-management-sem-smart-solar-ev-battery-orchestration/1003701)
- **Solar Energy Flow Controller** (isystemsautomation/hm-solar-energy-controller) [forum]:
  - A PID loop on **home-battery charge/discharge power** instead of computing surplus. Target e.g. +500 W charging; a negative target deliberately discharges the battery at about that rate into the EV.
  - Anti-windup, output rate limit and a grid-import limiter.
  - Known issue: a positive target fails at 100 % SoC.
  - No departure logic. Tested on one Deye + Duosida setup. Posted 31 Aug 2026.
  — [PID thread](https://community.home-assistant.io/t/ev-solar-charging-without-calculating-solar-surplus-a-closed-loop-pid-approach-using-your-battery/1023316)
- **"Tesla Car and Tesla Powerwall – charge on solar – via Tessie" blueprint** (forum, Nov 2025, "v7c") [forum]:
  - amps = floor(export kW × 1000 / 230), clamped 6–32 A. Start at ≥ 1.2 kW export; stop at ≤ 0.2 kW for 30 s.
  - Uses `switch.tessie_charge`, `number.tessie_charge_current`, `sensor.tessie_charging`, `sensor.tessie_battery_level`.
  - No Powerwall SoC or reserve logic and no departure. The author calls it "semi workable".
  — [Tessie blueprint thread](https://community.home-assistant.io/t/tesla-car-and-tesla-powerwall-charge-on-solar-via-tessie-integration/952121)
- Car-side alternative: the Teslemetry integration has a `teslemetry.set_scheduled_departure` action, so the car itself finishes charging/preconditions for a departure time. This was seen in search results only; the page was not fetched — [Teslemetry action docs](https://www.home-assistant.io/actions/teslemetry.set_scheduled_departure/)

### Inferences
- The PID-on-battery-power idea is a candidate GLIDE variant for the design. Instead of computing `carRoomW` from PV − house, servo the car amps so FoxESS battery power tracks a target (e.g. the decaying-reserve slope). This is a hypothesis, not tested.

### Gaps
- SEM and the PID controller code were not read. Their claims are the authors'.
- Not covered here (other researchers' scope): evcc, EMHASS, Predbat.

## Q8. Fit and gaps against the design, and concrete ideas worth borrowing

### Takeaway
No project does the whole design: departure + km/% target + **forecast house reserve** + **battery-first with optional paid grid**
+ **car limit untouched** + **not-before time** + **fixed free window** + Tesla via Tessie. antbald has the best HA-native deadline and
outage mechanics. TSC (proprietary, ideas only) has the best reserve and battery-to-car maths. HESC has the best departure-planning UX.
EV Trip Planner has the km→kWh trip model. jonasbkarlsson shows the cleanest start/completion-time and car-limit-as-target pattern.

### Cited Findings
Fit/gap summary (✓ has it, ~ partial, ✗ absent):

| Need in design | HESC/EV-Control Pro | EV Trip Planner | EV Smart Charging (jonas) | EV Smart Charger (antbald) | SolarCharger (flashg1) | TeslaSolarCharger |
|---|---|---|---|---|---|---|
| Departure time | ✓ weekly rhythm + one-off + vacation | ✓ trips | ~ one daily completion time | ✓ one time + per-weekday flags | ✓ end time | ✓ targets w/ repeats |
| Target % / trip km | % | ✓ km or kWh | % (car limit) | % per weekday | % (car limit default) | % |
| Forecast house reserve | ✗ (delegated to Batterijplan Pro) | ✗ (EMHASS) | ✗ | ✗ flat % min | ✗ power cap only | ✓ dynamic min SoC |
| Battery-first, optional paid grid | ~ experiment, label only | ✗ | ✗ | ~ battery or grid mode; car-ready overrides min | ~ supply cap | ✓ per-target flag |
| Car limit never overridden | ✓ (charger-side) | n/a | ✓ reads it | ✓ (own target, charger-side) | ✓ default (7-day limits optional) | ✗ writes limit |
| Not-before time | ✗ seen | ✗ | ✓ earliest start | ✓ night start / blocker | ~ sun triggers; midnight check | ? |
| Fixed free window | ~ price sensor | via EMHASS | ~ generic price sensor | ✗ | ✗ | ? (spot prices) |
| Tesla via Tessie | ✗ | ✗ | ~ Tesla Fleet | ~ forum: tested | ✓ | ✗ (Fleet/BLE) |
| Grid-outage behaviour | ✗ seen | ✗ | ✗ | ✓ pause, 3-min stable resume | ✗ seen | ? |
| Licence | GPL-3.0 | MIT | MIT | MIT | MIT | Proprietary |

Sources for the table are the per-project findings in Q1–Q6 above, e.g. [antbald user-guide](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md), [TSC ChargingScheduleService](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Server/Services/ChargingScheduleService.cs), [jonas README](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/README.md). "?" means not checked.

Concrete ideas worth borrowing (each traced to its source above):
1. **Battery energy for a departure = projected battery SoC at departure − reserve at departure** (TSC `DischargeHomeBatteryToMinSoc`) — [ChargingScheduleService.cs](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Server/Services/ChargingScheduleService.cs). Maps to "battery-only by default": the car may take exactly the bank above the decaying house reserve at the departure time. Make "allow paid grid top-up" a per-departure flag, as TSC makes battery discharge a per-target flag.
2. **Reserve horizon = first hour with positive forecast surplus after sunrise**, with a buffer % and a max clamp (TSC dynamic min SoC) — [HomeBatteryEnergyCalculator.cs](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Server/Services/HomeBatteryEnergyCalculator.cs). For a ready-by before 11:00, the reserve is whatever bridges to min(free-window start, first positive-surplus hour).
3. **Deadline feasibility with a single alert**: hours_needed = Δ% × capacity / (A × V × 0.9) versus hours_left, a one-time "EV may not reach X% by HH:MM", and escalate to grid only when allowed and the grid is up (antbald v2.17.0) — [night_smart_charge.py](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/custom_components/ev_smart_charger/night_smart_charge.py). This fits invariant 2 (never a silent miss).
4. **"Target day" rule**: read the flag and target of the day the deadline falls on, not the day the window opens (antbald) — [user-guide](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md). Avoids weekend/overnight off-by-one errors and works naturally with local-time/DST handling.
5. **Grid-restore hysteresis**: after an outage, resume only once the grid has been stable ON for 3 min; an unknown reading never counts as stable (antbald) — [night_smart_charge.py](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/custom_components/ev_smart_charger/night_smart_charge.py). This strengthens invariant 1's "start nothing until it's back".
6. **JIT margins**: +1 % for the early-session SoC dip, +6 % when the target is 100 % (taper), a 30-min grace once at full power so clock drift doesn't stop a needed session, and calibrate %/h from observed sessions (SolarCharger) — [scheduler.py](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/custom_components/solarcharger/state_machine/scheduler.py).
7. **Earliest-start + completion-time pair** as the core departure inputs, with "min SoC regardless of price" as a separate floor and a 2-point re-trigger hysteresis for low-SoC sessions (jonasbkarlsson) — [README](https://github.com/jonasbkarlsson/ev_smart_charging/blob/d74bb8527ed077e69405a57ff2f15749020887d9/README.md). The design's 05:30 rule is the earliest start.
8. **Trip km → kWh**: explicit kWh overrides km; consumption per trip type; a safety margin as % of capacity; charging efficiency; drop past trips before planning; carry unmet demand backward to earlier charge windows (EV Trip Planner) — [energy_chain.py](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/custom_components/ev_trip_planner/calculations/energy_chain.py), [CHANGELOG 0.8.2](https://github.com/informatico-madrid/ha-ev-trip-planner/blob/1281ac7745d67077cffedaba769ab7987b76aee7/CHANGELOG.md).
9. **Departure UX**: a weekly "rhythm" (default time + %, per-weekday on/off/own value), "this time only" (skip / other time / charge now), vacation ranges, and an evening "not plugged in" reminder (HESC) — [README §6](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/README.md), [planning.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/planning.py).
10. **Conservative solar credit**: plan on the Solcast P10 forecast minus a baseload, with start/hold hysteresis; expose `short_of_time` and `prices_complete` in the plan output (HESC) — [plan.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/plan.py).
11. **Calendar input via `calendar.get_events` (blocking, `return_response=True`)**, the pattern HESC uses for the Workday calendar. Google Calendar entities in HA expose the same service, so a later "departures from calendar" feature in HA can use it — [coordinator.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/coordinator.py).
12. **Planner-to-planner contract with freshness/health gating**: a battery planner publishes "kWh released for the car per quarter" with `quality`, `health` and `updated`, and the EV side uses it only if fresh (≤ 30 min) and healthy, else falls back (HESC ⇄ Batterijplan Pro) — [auto_batterij.py](https://github.com/satscan1/hesc-home-ev-solar-control/blob/c2fdf12419a7bc5a26310419f9b75a302e8a9959/custom_components/hesc_v4/auto_batterij.py). A good seam if the Worker and HA later split responsibilities.

Anti-patterns to avoid (seen in these projects):
- Overriding the house-battery minimum to guarantee the car (antbald Car Ready, v2.17.0) — [user-guide](https://github.com/antbald/ha-ev-smart-charger/blob/e557e31175840c6f33c68d89faaf223a6d561941/docs/user-guide.md). This contradicts invariant 1. Alert instead.
- Writing the Tesla charge limit (TSC target+1 trick; flashg1 7-day limits) — [ChargingScheduleService.cs](https://github.com/pkuehnel/TeslaSolarCharger/blob/e342e39d820812568aea3954d2875a4eb4125bd1/TeslaSolarCharger/Server/Services/ChargingScheduleService.cs). This contradicts invariant 3.
- Starting the charger at midnight to "check" a new limit (SolarCharger v0.13.3) — [CHANGELOG](https://github.com/flashg1/SolarCharger/blob/25e9eb09b14db72010b3431b0d159e48191cd76e/CHANGELOG.md). This conflicts with the not-before-05:30 rule.

### Inferences
- Adopting an off-the-shelf HA integration for this site would mean losing the forecast house reserve, which none of the HA-native projects have. A better path is to keep the reserve/state machine in the Worker (or port it into an HA custom integration later) and borrow the UX and mechanics listed above.
- antbald is the HA project to watch if a turnkey HA option is ever wanted. It would need: a forecast-based reserve instead of a flat %, Car Ready respecting the reserve, a fixed free window, and Tessie as the "charger". Each is a plausible feature request or fork.

### Gaps
- No project was run live. All behaviour claims are from code reading or docs.
- Issue trackers (open bugs, maintainer responsiveness) could not be browsed because of the GitHub API/HTML block; only counts via shields.io are available.
