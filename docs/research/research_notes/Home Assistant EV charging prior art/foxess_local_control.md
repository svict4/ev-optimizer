# Local (non-cloud) monitoring and control of FoxESS hybrid inverters: Home Assistant, Modbus and cloud fallbacks

Researched 2026-12-18. Written for this repo's controller: a Cloudflare Worker that today reads FoxESS only
through the cloud Open API and never writes inverter settings. The site has a 15 kW three-phase hybrid
(exact model not confirmed), a 42 kWh usable battery and 6.6 kW PV, in Brisbane.

Verification tags used on every claim:
- **[code]**: read directly in the project's source at the pinned commit (cloned 2026-12-18).
- **[official doc]**: FoxESS's own document (the Open API document, FoxESS AU PDFs).
- **[README/wiki]**: the project's README, wiki or release notes. Some were read through search snippets only, and those say so.
- **[forum]**: a community post (foxesscommunity.com, HA community). Usually a single user's report.
- **[inference]**: my own reasoning from the above. It has not been verified.

Pinned sources (cloned and read locally):
- nathanmarlor/foxess_modbus @ `94252f0` (2026-11-06): https://github.com/nathanmarlor/foxess_modbus/tree/94252f0610028f323cd86c1c6051b6aeaf8e866d
- foxess_modbus wiki @ `49562a6` (2026-12-08): https://github.com/nathanmarlor/foxess_modbus/wiki
- TonyM1958/FoxESS-Cloud @ `5f48c70` (v2.9.21, 2026-11-01): https://github.com/TonyM1958/FoxESS-Cloud/tree/5f48c70bf0561896852ae19b0e52e8b0be84d8ce
- TonyM1958/HA-FoxESS-Modbus @ `28fe6d3` (v1.6.9, 2026-09-18): https://github.com/TonyM1958/HA-FoxESS-Modbus/tree/28fe6d30f2ef2a49450ab3c6fb702fb4113359a1
- macxq/foxess-ha @ `a444bc1` (v0.61.3, 2026-12-01): https://github.com/macxq/foxess-ha/tree/a444bc10d8e0f83b23c1749d55087a52e1e40a0e
- evcc-io/evcc meter templates @ `98b5c06` (master, 2026-12-18): https://github.com/evcc-io/evcc/tree/98b5c06415837b2d46884ef0183c13398d5bd7cb/templates/definition/meter

---

## 1. Which FoxESS three-phase models are plausible for this install, and which does foxess_modbus support?

### Takeaway
A 15 kW three-phase FoxESS hybrid sold in Australia is almost certainly an **H3 Smart (H3-15.0-Smart)** or an **H3 Pro (H3-Pro-15.0)**. A legacy H3 is less likely. foxess_modbus supports all three, but each uses a **different register map**: legacy H3 uses the 3xxxx/41xxx/44xxx registers, while H3 Pro and H3 Smart use the 37xxx/39xxx/46xxx/49xxx registers. The first practical step is to read the exact model string and the "Manager" firmware version off the inverter.

### Cited Findings
- FoxESS launched the H3 Pro in Australia in February 2026 as a 15–30 kW three-phase hybrid with dual independent battery inputs **[README/wiki-grade press coverage]**: [Energy Matters H3 Pro review](https://www.energymatters.com.au/fox-ess/h3-pro-hybrid-inverter-review/), [RenewEconomy release](https://reneweconomy.com.au/fox-ess-enhances-versatile-energy-storage-solutions-with-the-new-h3-pro-hybrid-inverter/). The AU datasheet is at [au.fox-ess.com H3 PRO datasheet AU V1.3](https://au.fox-ess.com/Public/Uploads/uploadfile/files/20260828/ENH3PRODatasheetAUV1.320260820.pdf); its text was not machine-readable, so I could not verify which sizes are sold in AU.
- The H3 Smart is described as a "5–15 kW | Three-Phase", fanless hybrid **[third-party review]**: [Energy Matters H3 Smart review](https://www.energymatters.com.au/fox-ess/h3-smart-series-hybrid-inverter-review/). A user on the HA forum owns an **H3-15.0-Smart** **[forum]**: [HA community thread](https://community.home-assistant.io/t/h3-15-0-smart-inverter-home-assistant-with-lan-port/962870).
- foxess_modbus lists these supported models: H1 (incl. AC1, AIO-H1, G2), H3 (incl. AC3, AIO-H3), H3 PRO, P1, KH, Kuara H3, Sonnenkraft SK-HWR, STAR, Solavita SP, a-TroniX AX / AX Plus, Enpal, 1KOMMA5°, EKD Ampere.StoragePro E3, Solarwatt Vision, and WEG SIW200H US (read-only) **[README]**: [foxess_modbus README](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/README.md).
- The code detects the model from the inverter's model string with these regexes **[code]**: H3 Smart `^H3-([\d\.]+)-(?:(?i:Smart)|M)`, which must be matched before H3 (the "-M" suffix is an OEM H3-Smart variant confirmed by FoxESS, per issue #1023); P3 Smart `^P3-…-SH`; H3 `^H3-([\d\.]+)`; H3 Pro `^[HP]3-Pro-([\d\.]+)`. See [inverter_profiles.py L338–470](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/inverter_profiles.py#L338-L470).
- Each model maps to a register-map "Inv" family **[code]**. H3/AC3 select by Manager version (`<1.80 → H3_PRE180`, else `H3_180`). AIO-H3 splits at 1.01. H3 Pro splits at 1.22 (`H3_PRO_PRE122` / `H3_PRO_122`). H3 Smart has a single map (`H3_SMART`). Several rebadges (Solarwatt Vision, Enpal, 1KOMMA5, AX Plus, SK-HWR Smart, P3 Smart) reuse the H3 Smart map. See [inverter_profiles.py](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/inverter_profiles.py#L354-L470) and [common/types.py Inv enum](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/common/types.py).
- The wiki's version table **[wiki]**: H3 is supported by default at Manager v1.80 and older versions are selectable. AIO-H3 defaults to v1.01, H3 Pro to v1.22, KH to v1.33, and H3 SMART supports "All". The wiki also says: "FoxESS occasionally updates the inverter firmware in incompatible ways… The version which matters here is the Manager (or 'ARM') version." Source: [Supported-Versions](https://github.com/nathanmarlor/foxess_modbus/wiki/Supported-Versions).
- The feature matrix **[wiki]**. For H3/AC3/AIO there is read basic/BMS/energy/fault values, read/write work mode and min/max SoC, and Force Charge/Discharge, but **charge periods cannot be read or written**. These features are not supported on AIO-H3 or Kuara H3. The H3-Smart column shows the same, with no charge periods. Charge periods work **only on H1 over RS485**. Source: [Supported-Features](https://github.com/nathanmarlor/foxess_modbus/wiki/Supported-Features).

### Inferences
- **[inference]** For this site, the H3 Smart (5–15 kW) and the H3 Pro (15–30 kW) are the two families that include a 15 kW unit sold in AU. Both use the same newer register map (H3_PRO_SET / H3_SMART share most addresses), so most of the integration plan is the same either way. The legacy "H3-x.x-E" range is believed to top out around 12 kW (the Kuara H3 rebadges listed in the code are 6–12 kW), but I did not verify that against a FoxESS datasheet.
- **[inference]** The model string and Manager version show on the inverter display and in FoxCloud's device detail. The Open API `/op/v1/device/detail` call already used by this repo's ecosystem returns the model too. Record both before buying hardware.

### Gaps
- I could not machine-read the FoxESS AU H3 Pro or H3 Smart datasheets to confirm which sizes are sold in AU, or the battery-voltage class (needed to explain a 42 kWh usable bank).
- I found nothing on whether the AU H3 Smart's 16-pin COM connector exposes a "logger/EMS 485" pair the way the H3 and H3 Pro do. One forum user could not find an RS485 port on an H3-15.0-Smart (see Q5).

---

## 2. What does nathanmarlor/foxess_modbus provide: connections, entities, resolution, writable settings, services and caveats?

### Takeaway
foxess_modbus is the de facto local integration. It polls every **10 s by default** (configurable) over RS485 (USB or Ethernet/WiFi gateway) or native Modbus TCP. It exposes SoC (still **whole %** on H3-family registers), **BMS kWh remaining at 0.01 kWh**, and powers at W-level resolution. On H3/H3 Pro/H3 Smart it can write **work mode, min SoC, max SoC, min SoC on grid, max charge/discharge current**, and export limit (H3 Pro/Smart only). It also offers a watchdog-protected "remote control" force charge/discharge mode and a raw `write_registers` service. On H3-family inverters it **cannot read or write the FoxESS Mode Scheduler or charge periods**.

### Cited Findings
**Connections**
- Adapter types built into the config flow **[code]**: "direct" LAN (Modbus TCP to the inverter itself). Serial: DSD TECH SH-U10, RUNCCI-YUN, Waveshare USB-to-RS485 (B), and "other". Network: Elfin EW11, USR-TCP232-304 (RTU-over-TCP), USR-TCP232-410s, USR-W610, Waveshare RS485-to-ETH (B), Ebyte NA111, and "other" (TCP/UDP/RTU-over-TCP). See [inverter_adapters.py L123–205](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/inverter_adapters.py#L123-L205).
- Defaults: `_DEFAULT_POLL_RATE = 10` s and `_DEFAULT_MAX_READ = 20` registers per read. Good adapters get `max_read=100`. The USR-W610 is throttled to max_read 8, with poll 15 s on TCP and 10 s on UDP, and UDP is recommended **[code]**: [inverter_adapters.py L26–50](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/inverter_adapters.py#L26-L50). The poll rate can be changed in the options flow **[code]**: [flow/options_handler.py](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/flow/options_handler.py).
- Every model profile is defined for the AUX (RS485) connection type. A LAN connection falls back to the AUX profile ("If the inverter support LAN and AUX identically, just specify AUX"). Only H1/AC1/AIO-H1 have a separate, reduced LAN profile **[code]**: [inverter_profiles.py L266, L540–553](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/inverter_profiles.py#L540-L553).
- On H1, the direct LAN Modbus path was disabled by FoxESS from Manager 1.70. It "has always been unstable" and could not write settings, so the wiki recommends RS485 **[wiki]**: [Direct-Ethernet-Connection-to-Inverter](https://github.com/nathanmarlor/foxess_modbus/wiki/Direct-Ethernet-Connection-to-Inverter).
- H3 Smart native Modbus TCP: one user reports "My H3 smart has Modbus TCP and it works over WiFi", with no extra hardware, using the foxess_modbus beta (~v1.15) and inverter protocol setting "PROT-F" (May 2026). An earlier user on a VONETS LAN bridge could open TCP 502 but got no data (Dec 2025) **[forum]**: [HA community: H3-15.0-Smart with LAN port](https://community.home-assistant.io/t/h3-15-0-smart-inverter-home-assistant-with-lan-port/962870). A FoxESS-forum reply (seen in a search snippet only) says "Smart and WL inverters have a Modbus TCP server built in" and to use the direct LAN option with the latest beta **[forum, snippet only]**: [foxesscommunity p=12718](https://foxesscommunity.com/viewtopic.php?p=12718).
- evcc's H3-Pro/Smart template offers `modbus: tcpip` (port 502, id 247) as well as RS485 serial/TCP **[official evcc doc]**: [evcc FoxESS H3-Pro/Smart](https://docs.evcc.io/en/meters/foxess-h3-pro-smart-series-hybrid-inverter).

**Entities and resolution (H3 family)**
- Battery SoC: legacy H3 holding **31038**; H3 Pro/Smart **37612** (battery 1) and **38310** (battery 2). Neither applies a scale factor, so the value is **integer %**. Only the H1-US has a 0.1 % SoC register **[code]**: [entity_descriptions.py L2532–2542, L2642, L2698–2705, L2717–2729](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/entities/entity_descriptions.py#L2532-L2729).
- **"BMS kWh Remaining"**: scale 0.01 → **10 Wh resolution**. Read from H3 (Manager ≥1.80) holding **31123**, H3 Pro/Smart **37632** (battery 1) and **38330** (battery 2). It is not available on legacy H3 before 1.80 **[code]**: [entity_descriptions.py L2610–2621, L2681, L2698](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/entities/entity_descriptions.py#L2610-L2698). TonyM1958's YAML project has a `residual_handling` switch because on some firmware `bms_kwh_remaining` "returns current battery capacity" rather than the energy remaining **[README]**: [HA-FoxESS-Modbus README changelog v1.5.9](https://github.com/TonyM1958/HA-FoxESS-Modbus/blob/28fe6d30f2ef2a49450ab3c6fb702fb4113359a1/README.md).
- Powers are exposed in kW with scale 0.001 (W registers), rounded to 0.01 kW by default. H3 Pro/Smart grid-CT registers are in 0.1 W (scale 0.0001). There is an option to round and filter noisy sensors **[code/wiki]**: [entity_descriptions.py `_grid_ct`](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/entities/entity_descriptions.py#L735-L800), [FAQs](https://github.com/nathanmarlor/foxess_modbus/wiki/FAQs).
- "With a good adapter… we're able to read all registers in 2 read operations", and HA is only told a value changed when it actually changed **[wiki]**: [FAQs](https://github.com/nathanmarlor/foxess_modbus/wiki/FAQs).
- Five consecutive failed polls mark the sensors Unavailable **[code]**: [modbus_controller.py L47–48](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/modbus_controller.py#L47-L48).

**Writable settings (register, family) [code]**: [entity_descriptions.py `_configuration_entities` L2799–3082](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/entities/entity_descriptions.py#L2799-L3082)

| Setting | Legacy H3 / AC3 (not AIO-H3 <1.01) | H3 Pro / H3 Smart (and EVO) |
|---|---|---|
| Work mode | 41000: 0 Self Use, 1 Feed-in First, 2 Back-up, 4 Peak Shaving | 49203: 1 Self Use, 2 Feed-in First, 3 Back-up, 4 Peak Shaving |
| Max charge current | 41007 (0.1 A, 0–50 A) | 46607 |
| Max discharge current | 41008 (0.1 A) | 46608 |
| Min SoC (off-grid/EPS) | 41009 (10–100 %) | 46609 |
| Max SoC | 41010 | 46610 |
| Min SoC (On Grid) | 41011 (10–100 %) | 46611 |
| Export power limit (W, int32) | not mapped | 46616/46617 (H3 Pro, H3 Smart, KH ≥1.33) |
| Import power limit (W, int32) | not mapped | 46501/46502 (H3 Smart, KH ≥1.33; **not H3 Pro**) |
| Charge periods | **not supported** (H1/KH<1.19/H1-G2/EVO only) | **not supported** |

- Charge-period entities exist only for `H1_G1 | KH_PRE119 | H1_G2_SET | EVO` **[code]**: [charge_period_descriptions.py](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/entities/charge_period_descriptions.py).
- The Mode Scheduler "can only be used from the FoxCloud website… It is not possible to read or write the Mode Scheduler over Modbus". The wiki says this in the context of H1; I found nothing stating it for H3 **[wiki]**: [Force-Charge-and-Discharge](https://github.com/nathanmarlor/foxess_modbus/wiki/Force-Charge-and-Discharge).

**Remote control (force charge/discharge with an active-power setpoint)**
- Registers **[code]**, [remote_control_description.py](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/entities/remote_control_description.py):
  - Legacy H3/AC3: remote_enable **44000**, timeout **44001**, active power **44002–44003** (int32). The code notes that "The H3 doesn't support anything above 44005". This is **not supported on Kuara H3 or AIO-H3**.
  - H3 Pro/Smart: remote_enable **46001**, timeout **46002**, active power **46003–46004** (int32), and `Pwr_limit_Bat_up` at 46018–46019.
- Behaviour **[code]**, [remote_control_manager.py](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/remote_control_manager.py):
  - The watchdog timeout written is `poll_rate * 2`, so about 20 s at defaults (L288).
  - Before enabling, it writes a **fallback work mode**: Back-up for force charge, Feed-in First for force discharge. That way "if Home Assistant stops, the inverter will drop back" into that mode (wiki).
  - Code comment: "The inverter doesn't respect Max Soc", so HA turns force-charge off itself at SoC ≥ Max SoC (L124–140).
  - During daylight it runs a P-controller using `Pwr_limit_Bat_up` to avoid displacing PV, since grid import "will first displace PV (so PV generation falls to 0)".
  - Positive setpoint means discharge. Force discharge respects Min SoC and max discharge current.
- Wiki semantics **[wiki]**, [Force-Charge-and-Discharge](https://github.com/nathanmarlor/foxess_modbus/wiki/Force-Charge-and-Discharge): the power settings are "the power through the inverter's AC interface, not the battery power nor the power drawn from / supplied to the grid". "Min Soc (On Grid) and Max SoC are also respected". Force-charging in daytime makes PV "probably drop to 0".
- **Conflict with the FoxESS app scheduler [code comment]**: "The strategy periods feature of the foxess app use the remote control register internally. If we disable remote control when a strategy period is active, we'll end up disabling it." The integration therefore only clears 44000/46001 if it set them itself: [remote_control_manager.py L294–300](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/remote_control_manager.py#L294-L300).

**Services [code]**: [services.yaml](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/services.yaml)
- `read_registers` (start, count, input/holding).
- `write_registers` (start, comma-separated values; any address).
- `update_charge_period` and `update_all_charge_periods` (H1 only in practice).
- A websocket command `foxess_modbus/get_charge_periods`.
- Failed writes are raised as `HomeAssistantError` (PR #1272, Nov 2026).

**Other caveats**
- Invalid register ranges are hard-coded per family. Examples: H3 41001–41006, 41012–41013, 41015, and 41000–41999 read one register at a time. H3 Pro additionally 37633–37699 **[code]**: [inverter_profiles.py L80–104](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/inverter_profiles.py#L80-L104). A firmware change that removes a register produces "Inverter… has some registers which we expect to read, but can't" **[wiki]**: [Invalid-Registers](https://github.com/nathanmarlor/foxess_modbus/wiki/Invalid-Registers).
- **Cloud scheduler blocking Modbus writes [forum, single report]**: on an EVO10-H (H3 Pro register layout), "if the FoxESS app's Scheduler feature is enabled, it blocks external Modbus writes to register 46609 with exception 0x03 (Illegal Data Value)". Disabling the Scheduler restored writes (matthewsl, 2026-06-21). The same post says the EVO uses 0-based work-mode values for writes but 1-based for reads on 49203. Source: [foxesscommunity p=17918](https://www.foxesscommunity.com/viewtopic.php?p=17918).
- evcc's real-hardware notes **[code comment]**, [fox-ess-h3-smart.yaml](https://github.com/evcc-io/evcc/blob/98b5c06415837b2d46884ef0183c13398d5bd7cb/templates/definition/meter/fox-ess-h3-smart.yaml) and [fox-ess-h3.yaml](https://github.com/evcc-io/evcc/blob/98b5c06415837b2d46884ef0183c13398d5bd7cb/templates/definition/meter/fox-ess-h3.yaml):
  - "keeping remote control enabled with a 0W active power target… makes the inverter curtail PV production entirely instead of just holding the battery, confirmed on real hardware". evcc therefore blocks discharge with **max discharge current = 0** (46608 on H3 Pro/Smart, 41008 on H3).
  - "the inverter rejects a Maximum SoC at or below the On-Grid reserve", so 46611 is written before 46610.
  - "some H3 firmware rejects Remote Active Power (44002)".
- **EEPROM/flash wear**: I found **no FoxESS-specific statement** on whether 41xxx/46xxx setting writes go to non-volatile memory or how many cycles they tolerate. The only concrete guidance found is SolaX's ("most writeable parameters are written to EEPROM… typically 100000 write cycles"; their remote-control "Mode 8" commands are not stored). That is a different vendor **[README/wiki, other vendor]**: [homeassistant-solax-modbus Gen4 modes](https://homeassistant-solax-modbus.readthedocs.io/en/latest/solax-G4-operation-modes/). The foxess_modbus fault decoder does include "Inverter EEPROM Fault" and "ARM EEPROM Fault" codes **[code]**: [modbus_fault_sensor.py L78, L112](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/entities/modbus_fault_sensor.py#L78).
- The wiki's automation example "checks first that the work mode isn't already selected to minimise unnecessary writes to the inverter" **[wiki]**: [Setting-Inverter-modes-using-Automations](https://github.com/nathanmarlor/foxess_modbus/wiki/Setting-Inverter-modes-using-Automations).

### Inferences
- **[inference]** Local SoC on the H3 family is **no finer than the cloud's whole percent**. The real resolution gain comes from `BMS kWh Remaining` (10 Wh vs 420 Wh steps on 42 kWh), but its meaning must be checked on this unit, given Tony's `residual_handling` caveat. For a 2-battery H3 Pro, sum 37632 and 38330.
- **[inference]** Remote-control writes (44000–44003 / 46001–46004) are runtime commands protected by a watchdog: if HA or the bridge dies, the inverter falls back within about 2 poll periods. That makes them the safest control primitive under this repo's invariant 2. Persistent settings (work mode, min SoC, currents) do not revert if the controller dies, and their wear behaviour is unknown. Treat them as "write rarely, only on change".
- **[inference]** The FoxESS cloud scheduler and local Modbus control **should not both own the inverter**. The code comment and the forum report both show the cloud scheduler using or locking the same registers. Moving to local control means disabling the cloud Mode Scheduler and re-implementing 11:00–14:00 ForceCharge and 18:00–21:00 ForceDischarge locally, or keeping the cloud scheduler and doing read-only Modbus.

### Gaps
- No FoxESS statement on EEPROM persistence or write endurance for 41xxx/46xxx. This needs a question to FoxESS AU or an empirical test (does a write survive a power cycle?).
- Unknown whether H3 Pro/Smart firmware lets the Mode Scheduler be read over Modbus. The wiki statement is H1-specific.
- The foxess_modbus GitHub issues/discussions could not be queried through the API from this session (access refused), so issue-level caveats (e.g. discussion #685 "H3-Pro Modbus Connection Issues") were not read.

---

## 3. What do TonyM1958's HA-FoxESS-Modbus (YAML) and FoxESS-Cloud (Python) offer, and what is their status?

### Takeaway
HA-FoxESS-Modbus is a YAML package (`modbus:` platform plus templates) that the author marks as "limited maintenance". It still receives template and register updates (v1.6.9, 2026-09-17), but newcomers should use foxess_modbus. FoxESS-Cloud is an actively maintained Python library over the **cloud Open API** (v2.9.21, 2026-11-01). Its `charge_needed()` forecasts tomorrow's battery deficit and writes charge times or Mode-Scheduler segments, and it is the best reference implementation of the cloud scheduler v3 payloads.

### Cited Findings
- HA-FoxESS-Modbus README: "April 2023, this integration only has limited maintenance and is not being updated to support new inverter models. @nathanmarlor has mirrored and extended functionality in… foxess_modbus" **[README]**: [README](https://github.com/TonyM1958/HA-FoxESS-Modbus/blob/28fe6d30f2ef2a49450ab3c6fb702fb4113359a1/README.md).
- Recent changelog **[README]**: v1.6.9 (2026-09-17) added warranty/life template sensors. v1.6.8 (2026-08-18) added "BMS cell volt, temp, SoH and Residual for H3". v1.6.3 added "Remote Enable button and Remote Time and Remote Power inputs… automations… for remote control enable and disable". H3 YAML files are `modbusH3_RS485.yaml` and `modbusH3_RS485_LAN.yaml`, plus `modbusV2_*.yaml` for the "Modbus v2" register spec dated 2024-05-16 v1.05.
- Its wiring instructions for H3/AC3: "Connect RS485A to pin 1 and RS485B to pin 2 of the Meter/RS485 connector… set the slave ID for the inverter to 247 (the default is 000)" **[README]**.
- FoxESS-Cloud wraps the Open API. Endpoints found in code **[code]**, [openapi.py](https://github.com/TonyM1958/FoxESS-Cloud/blob/5f48c70bf0561896852ae19b0e52e8b0be84d8ce/src/foxesscloud/openapi.py):
  - `/op/v1/device/real/query`, `/op/v0/device/history/query`, `/op/v0/device/report/query`
  - `/op/v0/device/battery/soc/get|set` (minSoc, minSocOnGrid)
  - `/op/v0/device/battery/forceChargeTime/get|set` (two legacy charge periods)
  - `/op/v0/device/setting/get|set` (named settings)
  - `/op/v1/device/scheduler/get/flag`, `/op/v1/device/scheduler/set/flag`, `/op/v3/device/scheduler/get`, `/op/v3/device/scheduler/enable`
  - `/op/v0/device/peakShaving/get`, `/op/v0/device/batteryHeating/get|set`, `/op/v0/user/getAccessCount`
- Rate pacing in code: `query_delay = 1` s between calls to the same path and `update_delay = 2` s between setting updates **[code]**: [openapi.py L135, L207](https://github.com/TonyM1958/FoxESS-Cloud/blob/5f48c70bf0561896852ae19b0e52e8b0be84d8ce/src/foxesscloud/openapi.py#L135).
- `set_charge()` and `set_min()` map **errno 44096** to "cannot update settings when schedule is active". `set_min()` refuses, or with `force=1` disables the scheduler first, when a schedule is enabled **[code]**: [openapi.py L921–1003](https://github.com/TonyM1958/FoxESS-Cloud/blob/5f48c70bf0561896852ae19b0e52e8b0be84d8ce/src/foxesscloud/openapi.py#L921-L1003).
- Scheduler payload built by `set_period()` **[code]**: `{'startHour','startMinute','endHour','endMinute','workMode','isRemainMode','extraParam':{'minSocOnGrid', 'maxSoc' (ForceCharge, if supported), 'fdSoc', 'fdPwr', 'importLimit', 'exportLimit', 'pvLimit', 'reactivePower', 'secondWorkMode'}}`. `set_schedule()` POSTs `{'deviceSN','isDefault','groups'}` to `/op/v3/device/scheduler/enable`, then `{'deviceSN','enable'}` to `/op/v1/device/scheduler/set/flag`. End times are inclusive (07:00 becomes 06:59). See [openapi.py L1380–1430 and set_schedule](https://github.com/TonyM1958/FoxESS-Cloud/blob/5f48c70bf0561896852ae19b0e52e8b0be84d8ce/src/foxesscloud/openapi.py#L1380-L1430).
- README notes **[README]**, [README](https://github.com/TonyM1958/FoxESS-Cloud/blob/5f48c70bf0561896852ae19b0e52e8b0be84d8ce/README.md):
  - "API v3 rejects unsupported parameters… removes the previous ability to send disabled time periods" (v2.9.8, 2026-03-22).
  - `get_flag()` exposes `maxGroupCount` and the per-inverter `properties`; `f.max_periods` defaults to 8.
  - `after` sets the work mode after the Force Charge/Discharge cut-off (v2.9.17, 2026-10-04).
  - `charge_needed()` "changed from using min_soc for battery hold to using ForceDischarge with fdpwr=0 when timed_mode=2".
  - "Changes for work with battery variables for H3 Smart, H3 Pro and H3 Plus" (v2.9.15, 2026-05-12).
- `charge_needed()` **[README]**: it "Uses forecast PV yield for tomorrow to work out if charging from grid is needed tonight". It models consumption (manual, annual with seasonality, or the last 3 days of loadsPower history), takes Solcast/forecast.solar or historic generation, applies losses (`ac_dc_loss 0.96`, `dc_ac_loss 0.97`, `pv_loss 0.95`) and a seasonal contingency `[25,15,10,20]` %, and sets charge times or scheduler segments (`timed_mode=2`).
- A cloud "Modbus passthrough" endpoint `/op/v0/module/modbus/commands` is referenced, but `modbus_data()` is a stub (`return None`), so `get_modbus`/`set_modbus` are **non-functional** **[code]**: [openapi.py L1200–1240](https://github.com/TonyM1958/FoxESS-Cloud/blob/5f48c70bf0561896852ae19b0e52e8b0be84d8ce/src/foxesscloud/openapi.py#L1200-L1240).

### Inferences
- **[inference]** FoxESS-Cloud's `charge_needed()` solves the same "reserve for the house until X" problem this repo's reserve maths solves, but from the grid-charging side. Its loss factors and contingency defaults are a useful cross-check. The 44096/scheduler logic is directly reusable if this repo ever writes the cloud scheduler.
- **[inference]** HA-FoxESS-Modbus is only worth reading as a second register cross-reference (H3 "tbc" addresses are flagged in its YAML). It is not a runtime dependency.

### Gaps
- I did not verify FoxESS-Cloud's behaviour on an H3 Pro or H3 Smart specifically. The README says v3 parameter support varies by inverter, and the author cannot test all models.

---

## 4. What can be done through the cloud (Open API and HA cloud integrations) without Modbus?

### Takeaway
The official Open API supports **writes**. You can set min SoC and min SoC on grid; set named device settings (WorkMode, MaxSoc, ExportLimit, MaxSetCharge/DischargeCurrent and others); write the **Mode Scheduler (v3)**, with per-group workMode and `extraParam` {minSocOnGrid, fdSoc, fdPwr, maxSoc, importLimit, exportLimit, pvLimit, reactivePower}; and toggle the scheduler on and off. All of this sits within a quota of **1,440 calls per inverter per day**, at most one query per second per interface and one update per 2 s per interface. macxq/foxess-ha (v0.61.x, Nov–Dec 2026) now exposes these as HA entities and services, with guards for the 44096 conflict.

### Cited Findings
- Rate limits **[official doc]**: "Each inverter under a single account has a total of 1440 interface calls per day". "The query interface is limited to once per second, and each interface is calculated separately". Update interfaces are limited to one call per 2 s per interface. Error 40400 means "The number of requests is too frequent". Source: [FoxESS Open API document](https://www.foxesscloud.com/public/i18n/en/OpenApiDocument.html).
- Scheduler endpoints **[official doc]**: v1 `get/flag`, `set/flag`, `get`, `enable`. v2 `get`, `enable`. v3 `get`, `enable`, `enable/batch` (up to 50 devices). Groups carry start/end hour/minute, `workMode` ∈ {SelfUse, Feedin, Backup, ForceCharge, ForceDischarge} and `extraParam` {minSocOnGrid, fdSoc, fdPwr, maxSoc, importLimit, exportLimit, pvLimit, reactivePower}. `isDefault=false` means "Parameters not provided in extraParam remain unchanged". v3 `get` returns `maxGroupCount`. Source: [Open API document](https://www.foxesscloud.com/public/i18n/en/OpenApiDocument.html).
- Device settings **[official doc]**: `/op/v0/device/setting/get` keys are ExportLimit, MinSoc, MinSocOnGrid, MaxSoc, GridCode, WorkMode, ActivePowerLimit, ExportLimitPower, EpsOutPut, MaxSetChargeCurrent, MaxSetDischargeCurrent, ECOMode, Meter1Enable, Meter2Enable, SysSwitch, GroundProtection, LowPowerMode. `set` accepts the same keys without LowPowerMode. `/op/v0/device/battery/soc/set` takes `minSoc` and `minSocOnGrid`, each 10–100. Source: [Open API document](https://www.foxesscloud.com/public/i18n/en/OpenApiDocument.html).
- Errno 44096 ("cannot update settings when schedule is active") is documented in community code, not in the part of the official doc I could read **[code]**: [FoxESS-Cloud openapi.py](https://github.com/TonyM1958/FoxESS-Cloud/blob/5f48c70bf0561896852ae19b0e52e8b0be84d8ce/src/foxesscloud/openapi.py#L921-L930), [macxq README](https://github.com/macxq/foxess-ha/blob/a444bc10d8e0f83b23c1749d55087a52e1e40a0e/README.md).
- macxq/foxess-ha control surface (v0.61, 2026-11-09) **[README]**: [README](https://github.com/macxq/foxess-ha/blob/a444bc10d8e0f83b23c1749d55087a52e1e40a0e/README.md), [RELEASES.md](https://github.com/macxq/foxess-ha/blob/a444bc10d8e0f83b23c1749d55087a52e1e40a0e/RELEASES.md)
  - `select` Work Mode, which "Automatically rejects manual changes when Mode Scheduler is active to prevent cloud conflict error 44096".
  - `number` Min SoC and Min SoC on Grid, clamped so Min SoC ≤ Min SoC on Grid.
  - `switch` Mode Scheduler.
  - Services `foxess.set_schedule` (Mode Scheduler) and `foxess.set_force_charge_times` (legacy, for AIO-H3 and other models without the scheduler).
- macxq gotchas **[README/release notes]**:
  - "8-Slot Limit" on schedule groups.
  - `fdSoc`, `maxSoc`, `fdPwr` and `minSocOnGrid` "must be nested inside extraParam. If placed at the top level… FoxESS Cloud accepts the request but silently ignores them, and the inverter falls back to its default 50% SoC" (v0.61.3, 2026-12-01).
  - "Writing a schedule resets the FoxESS app's Remaining Time Mode to Self-use".
  - Polling the legacy `forceChargeTime/get` on scheduler-capable inverters made "FoxESS Cloud backends… reset or overwrite active Mode Scheduler schedules with default templates", so it is now skipped (v0.61.1, #413).
  - A cloud response-string change ("Operation successful.") broke integrations that matched on the message rather than `errno == 0` (#409/#410, Nov 2026).
- macxq polling budget **[README]**: real-time every 5 min, site status and cumulative reports every 15 min, daily generation and min SoC every 60 min. The "Eco mode" (about 264 calls/day) is recommended when a VPP (Amber, Evergen, Reposit) shares the account.
- FoxESS AU's own mode guide (July 2026) **[official doc]**: [FoxCloud Mode Selection (AU, 2026-07-27)](https://au.fox-ess.com/Public/Uploads/uploadfile/files/20260730/FoxCloudModeSelection20260727.pdf)
  - Back Up: "the battery charges at the maximum power until reaching the backup SOC, while battery discharging is not allowed".
  - Mode Scheduler periods "take priority"; outside them the "Remaining Time Work Mode" applies.
  - Force Discharge stops at the "Forced Discharge Cutoff SOC". The after-cut-off mode (Self-use / Feed-in / Backup / Standby) needs H3 Smart master 1.46 / manager 1.28, H1-G2 manager 1.73, or KH manager 1.64 & master 1.68.
  - "The 10% SOC reserve in Mode Scheduler is an operational control strategy rather than a limitation of the battery capability."

### Inferences
- **[inference]** The two "ready by departure" automations (skip tonight's 18:00–21:00 export; hold battery for a forecast outage) are **doable today via the cloud** with no hardware:
  - Skip export: rewrite the 18:00–21:00 group from ForceDischarge to SelfUse, or set its `fdSoc` high, via `/op/v3/device/scheduler/enable`.
  - Hold battery: raise `extraParam.minSocOnGrid` on the relevant groups. A plain `battery/soc/set` returns 44096 while the scheduler is on.
  - Each change costs a handful of calls against the 1,440/day budget, the controller already uses about 288 per day, and there are no Modbus wiring or EEPROM unknowns. The risk is the cloud's silent-ignore and overwrite behaviours listed above, so every write must be followed by a `scheduler/get` read-back (the repo's "commands are not confirmations" rule).
- **[inference]** If the account is shared with a VPP or with the FoxESS app's own automation, those also count against the same per-inverter 1,440 quota. Budget for it.

### Gaps
- The official doc does not state a fixed max group count (macxq says 8, Tony defaults to 8). Read `maxGroupCount` from `scheduler/get` on this inverter.
- I did not find the official text for errno 44096 in the portion of the Open API doc I could read.

---

## 5. Min SoC (off-grid) vs Min SoC on Grid: register names, semantics and label confusion

### Takeaway
**Min SoC on Grid** (41011 legacy H3 / 46611 H3 Pro/Smart; cloud `minSocOnGrid`; app "Battery Reserve") is the floor while grid-connected. Below it the house runs from the grid. That is the floor this repo reads at PLAN. **Min SoC** (41009 / 46609; cloud `minSoc`) is the floor in EPS (off-grid backup) operation and must be ≤ Min SoC on Grid. To keep energy in reserve for an outage, you **raise Min SoC on Grid**. Raising Min SoC does nothing until the grid has already failed.

### Cited Findings
- Register names in code: "Min SoC" 41009/46609, "Max SoC" 41010/46610, "Min SoC (On Grid)" 41011/46611, all 10–100 % **[code]**: [entity_descriptions.py L2910–3027](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/entities/entity_descriptions.py#L2910-L3027). evcc's comment: "41009 is the Off-Grid (EPS) reserve and is left to the user" **[code comment]**: [fox-ess-h3.yaml L130](https://github.com/evcc-io/evcc/blob/98b5c06415837b2d46884ef0183c13398d5bd7cb/templates/definition/meter/fox-ess-h3.yaml#L130).
- A forum post (seen via its summary only) describes 46609 as "Minimum SoC — battery won't discharge below this" and 46611 as "Minimum SoC when on grid", for the EVO10/H3 Pro layout **[forum]**: [foxesscommunity p=17918](https://www.foxesscommunity.com/viewtopic.php?p=17918).
- Tony's wiki (seen via search snippet only) calls Min SoC "'Backup Min SoC' or 'Backup Cutoff SoC' as this value is only used when you are operating off grid (in EPS Mode)". It says "if you set Min Soc On Grid to 20%, the inverter will stop supplying power from the batteries at 20% and the house load will be supplied from the grid" **[wiki, snippet only]**: [HA-FoxESS-Modbus wiki: Battery Management](https://github-wiki-see.page/m/TonyM1958/HA-FoxESS-Modbus/wiki/Battery-Management).
- Constraint: macxq clamps "Min SoC <= Min SoC on Grid" **[README]**: [macxq README](https://github.com/macxq/foxess-ha/blob/a444bc10d8e0f83b23c1749d55087a52e1e40a0e/README.md). evcc found that "the inverter rejects a Maximum SoC at or below the On-Grid reserve" **[code comment]**: [fox-ess-h3-smart.yaml L183–184](https://github.com/evcc-io/evcc/blob/98b5c06415837b2d46884ef0183c13398d5bd7cb/templates/definition/meter/fox-ess-h3-smart.yaml#L183).
- When the Mode Scheduler is enabled, each group carries its own `extraParam.minSocOnGrid` **[official doc]**: [Open API document](https://www.foxesscloud.com/public/i18n/en/OpenApiDocument.html). Plain min-SoC writes fail with 44096 while a schedule is active **[code]**: [FoxESS-Cloud set_min](https://github.com/TonyM1958/FoxESS-Cloud/blob/5f48c70bf0561896852ae19b0e52e8b0be84d8ce/src/foxesscloud/openapi.py#L960-L1003).
- Label confusion: a search summary claimed a Feb 2026 forum post says the app's "System Min SoC" and "Backup Cut-off SoC" labels are reversed, and that the app's "Battery Reserve" equals Min SoC (On Grid). I could **not** verify this; the forum page I fetched did not contain it **[unverified]**. The forum question "Can anyone explain the difference between Min SoC and Min SoC (on grid)?" exists: [foxesscommunity p=675](https://www.foxesscommunity.com/viewtopic.php?p=675).

### Inferences
- **[inference]** This repo reads `minSocOnGrid` once per PLAN. If the owner's scheduler groups each carry their own `minSocOnGrid`, the effective floor can **differ by time of day** from `/op/v0/device/battery/soc/get`. Worth checking which value the controller actually reads while the scheduler is enabled.
- **[inference]** For "hold battery for overnight outage": raise the on-grid floor (scheduler `extraParam.minSocOnGrid`, or 41011/46611 locally) so the house stops drawing the battery down. Optionally set Min SoC (EPS) to control how deep the battery goes once islanded. evcc's alternative of max discharge current = 0 blocks all discharge, including the house's, which is a stronger "hold".

### Gaps
- No official FoxESS definition of the two floors was found (the AU mode guide only uses "backup SOC" and "minimum SOC protection level").
- The app-label reversal claim is unverified.

---

## 6. Hardware: adapters, wiring, termination, meter-port interaction, cost and AU warranty

### Takeaway
The proven path is a 2-wire RS485 connection from the inverter's **logger/EMS RS485 pair**, not the meter pair, to either a USB-RS485 stick on the HA host or a Modbus-TCP gateway (Waveshare RS485-to-ETH (B), Elfin EW11, USR-TCP232-410s). The inverter's slave ID is 247. The H3 Smart may not need any adapter if its native Modbus TCP is enabled ("PROT-F", forum). I found no FoxESS AU statement on warranty impact.

### Cited Findings
- Connector and pins **[wiki]**, [Modbus-Wiring-Guide](https://github.com/nathanmarlor/foxess_modbus/wiki/Modbus-Wiring-Guide):
  - Look for the "Meter/CT/RS485" connector; newer models use a 16-pin square connector.
  - **H3**: "485A" pin 1 and "485B" pin 2 ("might also be called 'Logger 485A' and 'Logger 485B'. **Do not** connect to 'Meter 485A/B'").
  - **H3-Pro**: "EMS 485A" pin 17 and "EMS 485B" pin 18 ("Do not connect to 'Meter 485A/B'").
  - Set the slave ID to 247 under Settings → Communication → RS485 → Device ID ("H3… defaults to 000"; password "0000").
  - The Elfin EW11 can be powered from H3 pin 8 (DC+) and pin 5 (DC−).
  - Power-off warning: "Turning off the inverter might cause some settings to get lost… ensure the Meter/CT setting has not been lost".
  - Do not use the BMS, COM or DRM sockets for the H1 LAN method.
- Cabling **[wiki]**: use one twisted pair, A on one wire and B on its partner; shielded cable only for runs over 10 m or noisy environments. Source: [RS485-Wiring-Guidelines](https://github.com/nathanmarlor/foxess_modbus/wiki/RS485-Wiring-Guidelines). Polarity: "the A terminal of the module connects to the A terminal on the inverter. No ground is shared" (ESPHome page) **[wiki]**: [ESPHome](https://github.com/nathanmarlor/foxess_modbus/wiki/ESPHome).
- An ESP32 plus MAX485 running ESPHome stream-server is reported to work but is "not supported by this project" **[wiki]**: [ESPHome](https://github.com/nathanmarlor/foxess_modbus/wiki/ESPHome).
- The USR-W610 is the one adapter the FAQ steers away from ("With a good adapter (i.e. not the W610)…") **[wiki]**: [FAQs](https://github.com/nathanmarlor/foxess_modbus/wiki/FAQs).
- Single master: "in serial Modbus RTU RS485 bus systems, only one master is allowed" **[official evcc doc]**: [evcc modbusproxy](https://docs.evcc.io/en/reference/configuration/modbusproxy).
- H3-15.0-Smart: one user "could not find an exposed RS485 port". Another got Modbus TCP over WiFi with protocol PROT-F **[forum]**: [HA community thread](https://community.home-assistant.io/t/h3-15-0-smart-inverter-home-assistant-with-lan-port/962870).

### Inferences
- **[inference]** The meter/CT pair is a separate bus on which the inverter is the master polling its own meter. The logger/EMS pair is the inverter acting as a slave. Wiring to the logger/EMS pair should therefore not disturb CT or meter readings, and both the wiki's explicit "do not connect to Meter 485" and the KH note (mixing pairs makes "the RS485 RX light flashing constantly") point the same way. Re-check the Meter/CT setting after any power-down.
- **[inference]** If an installer's monitoring device already uses the logger RS485 pair, that pair already has a master. Adding HA would make two masters, which needs a proxy or replacing the installer device.
- **[inference]** Opening the COM connector is low-voltage work, but it is inside an installed grid-connected system. In AU, doing it with the system isolated per the manual, or having the installer add the pair at a service visit, is the conservative choice for warranty purposes.

### Gaps
- Termination resistors: none of the sources say whether FoxESS inverters terminate their logger port or whether a 120 Ω terminator is needed at the adapter for short runs.
- Adapter prices: no reliable AU pricing found, so I give none.
- AU warranty: the FoxESS AU inverter warranty PDF (20261112) could not be downloaded (HTTP 503). No source states whether third-party RS485 devices or Modbus writes affect warranty. Ask FoxESS AU in writing, separately for read-only monitoring and for writes.
- The H3 Smart RS485 pinout for logger/EMS was not found.

---

## 7. Polling, single-master limits and getting local data to an external (cloud) controller

### Takeaway
One Modbus master per RS485 bus. Multiple consumers need either a Modbus-TCP gateway that serialises clients or a proxy (evcc's `modbusproxy`), or HA as the single reader that re-publishes. foxess_modbus polls every 10 s by default, against the cloud's 5-minute data. A Cloudflare Worker cannot reach the LAN, so local data has to be **pushed** out (HA automation or bridge → Worker HTTPS) or **pulled** through a tunnel.

### Cited Findings
- evcc `modbusproxy` exists because "Some devices allow only a very limited number of Modbus TCP clients". Incoming connections are TCP only; outgoing ones can be translated to RTU. It has read-only modes that block writes **[official evcc doc]**: [evcc modbusproxy](https://docs.evcc.io/en/reference/configuration/modbusproxy).
- foxess_modbus defaults: 10 s poll, a "previous refresh is still in progress" guard when the poll rate is too fast, and remote-control watchdog = 2× poll **[code]**: [inverter_adapters.py](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/inverter_adapters.py#L26-L50), [modbus_controller.py ~L297](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/modbus_controller.py), [remote_control_manager.py L288](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/remote_control_manager.py#L288).
- macxq polls the cloud's real-time data every 5 minutes, the effective freshness of cloud data **[README]**: [macxq README](https://github.com/macxq/foxess-ha/blob/a444bc10d8e0f83b23c1749d55087a52e1e40a0e/README.md). foxess_modbus says you can "read solar production etc in real-time, rather than once every 5 minutes" and "HA keeps working when the cloud goes down" **[README]**: [foxess_modbus README](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/README.md).

### Inferences
- **[inference]** Recommended topology for this repo: **HA is the only Modbus master**. An HA automation runs every minute, or on change with throttling, and `rest_command`s a small JSON (SoC, BMS kWh remaining, load/grid/PV/battery W, work mode, minSocOnGrid, grid-online flag, timestamp) to a new bearer-protected Worker route. That mirrors the existing `POST /presence` pattern (`PRESENCE_KEY`). The Worker stores the latest sample in D1 and uses it when it is fresh (e.g. < 2 min old), otherwise it falls back to the cloud read. This keeps the Worker pure-cloud and needs no inbound port.
- **[inference]** Alternatives:
  - Cloudflare Tunnel to the HA REST API (`GET /api/states/<entity>` with a long-lived token) for Worker-initiated pulls. This adds an inbound dependency and exposes HA.
  - MQTT via a broker the Worker can't natively subscribe to (poor fit).
  - A tiny local Python bridge (pymodbus) instead of HA. Fewer moving parts, but it re-implements register maps that foxess_modbus already maintains.
- **[inference]** If evcc or another EMS is added later, put evcc's `modbusproxy` or the TCP gateway in front, and keep exactly one writer.

### Gaps
- No measured data on the shortest stable poll interval for H3 Pro/Smart over native Modbus TCP versus an RS485 gateway.
- I did not fetch HA's REST/websocket API docs in this session. The HA-API details above are standard HA features but unverified here.

---

## 8. How would local data and control improve this controller?

### Takeaway
Reads gain the most: **10 Wh energy resolution** (BMS kWh remaining) instead of 420 Wh SoC steps, **~10 s power data** instead of 5 min, independence from cloud outages and the 1,440-call quota, and a direct grid-voltage/EPS signal for the "grid offline" invariant. Control (writes) is possible but changes a core invariant of this repo ("the controller never writes inverter settings") and collides with the cloud scheduler, so it should be a later, separately specified step.

### Cited Findings
- SoC registers on the H3 family are integer %. BMS kWh remaining is 0.01 kWh **[code]**: [entity_descriptions.py](https://github.com/nathanmarlor/foxess_modbus/blob/94252f0610028f323cd86c1c6051b6aeaf8e866d/custom_components/foxess_modbus/entities/entity_descriptions.py#L2532-L2621).
- The local poll is 10 s by default. The cloud real-time data is effectively 5 min **[code/README]**: see Q7 sources.
- Remote-control force charge/discharge falls back to a safe work mode if the controller disappears (watchdog) **[code/wiki]**: see Q2 sources.
- The off-grid status bit on H3 Smart was read from 39066 (fix #1314, 2026-11-06), and EPS power/frequency registers were added for H3 Pro/Smart in Nov 2026 **[code, git log]**: [foxess_modbus commit history](https://github.com/nathanmarlor/foxess_modbus/commits/main).

### Inferences
- **[inference]** Concrete controller wins:
  - (a) GLIDE/DUMPING amp maths can use kWh-remaining directly instead of `SoC% × 42 kWh`, removing the 420 Wh quantisation noise.
  - (b) The 5-minute tick can act on a ≤1-minute-old load/grid sample (or a short average) instead of one instantaneous cloud value.
  - (c) The nightly loadsPower history could come from HA's long-term statistics instead of the cloud history endpoint.
  - (d) Grid-offline detection becomes immediate (grid voltage/EPS bit) instead of waiting on runningState.
  - (e) The cloud stays as a fallback, so a dead HA box degrades to today's behaviour. That satisfies invariant 2.
- **[inference]** For the future "ready by departure" features, the lowest-risk order is:
  1. Read-only local data.
  2. Cloud-scheduler writes for "skip tonight's export" and "raise minSocOnGrid for outage". These are infrequent, verified by read-back, and keep the owner's FoxCloud schedule as the source of truth.
  3. Only then, local Modbus control. That means disabling the cloud Mode Scheduler and having HA own the 11:00–14:00 ForceCharge and 18:00–21:00 ForceDischarge, preferring watchdog-protected remote-control writes over persistent settings, and writing persistent settings only on change. Each step needs a SPEC.md change, because invariant 1 currently forbids inverter writes.

### Gaps
- Whether BMS kWh remaining on this inverter is energy remaining or capacity (see Tony's `residual_handling`), and how it tracks SoC through the free window. This needs a day of logged data.

---

## 9. Maintenance status of each project (as of 2026-12-18)

### Takeaway
All four main projects are alive. foxess_modbus is maintained in bursts (big merges June and Nov 2026, many community PRs). macxq/foxess-ha is the most active (several releases in Nov–Dec 2026, now with control). Tony's FoxESS-Cloud is steadily maintained. Tony's YAML project is in self-declared limited maintenance.

### Cited Findings
- **nathanmarlor/foxess_modbus** **[code/git]**: [repo](https://github.com/nathanmarlor/foxess_modbus)
  - Last commit 2026-11-06 (WEG SIW200H US read-only support, #1284).
  - 44 commits since 2026-05-01, clustered on 2026-06-24 (P1, P3 Pro, H3-M detection, H3 Smart export limit, a remote-control H3 battery-register fix) and 2026-11-05/06 (H3 Pro export limit, H3 Smart off-grid bit, H3-Smart uppercase detection, HA 2026.11 IntegrationSensor fix).
  - Tags up to `v1.17.0b2`.
  - The wiki was updated 2026-12-08.
- **macxq/foxess-ha** **[README/release notes]**: [RELEASES.md](https://github.com/macxq/foxess-ha/blob/a444bc10d8e0f83b23c1749d55087a52e1e40a0e/RELEASES.md). v0.61 (2026-11-09; battery controls, scheduler services), v0.61.1 (2026-11-13), v0.61.2 (2026-11-25; North-America region), v0.61.3 (2026-12-01).
- **TonyM1958/FoxESS-Cloud** **[README]**: [README Version Info](https://github.com/TonyM1958/FoxESS-Cloud/blob/5f48c70bf0561896852ae19b0e52e8b0be84d8ce/README.md). v2.9.21 (2026-11-01), v2.9.19 (2026-10-09), v2.9.17 (2026-10-04), v2.9.16 (2026-06-11), v2.9.15 (2026-05-12; H3 Smart/Pro battery variables), v2.9.8 (2026-03-22; scheduler API v3).
- **TonyM1958/HA-FoxESS-Modbus** **[README]**: v1.6.9 (2026-09-17). "limited maintenance… not being updated to support new inverter models" (since April 2023). Source: [README](https://github.com/TonyM1958/HA-FoxESS-Modbus/blob/28fe6d30f2ef2a49450ab3c6fb702fb4113359a1/README.md).
- **evcc** FoxESS H3-Pro/Smart battery-control template present on master at 2026-12-18 **[code]**: [fox-ess-h3-smart.yaml](https://github.com/evcc-io/evcc/blob/98b5c06415837b2d46884ef0183c13398d5bd7cb/templates/definition/meter/fox-ess-h3-smart.yaml).

### Inferences
- **[inference]** Pin foxess_modbus to a tested release in HACS and read release notes before upgrading. Register-map fixes land in batches, and the right map depends on the Manager firmware, which FoxESS can update.

### Gaps
- GitHub API access to issues, discussions and release dates was refused in this session. Release dates for the v1.16/v1.17 betas and open-issue counts are unknown.

---

## 10. Recommended path for this install

### Takeaway
Start read-only and local, keep the cloud as fallback, and do any control through the cloud scheduler first. Modbus writes come last, and only after a SPEC change.

### Cited Findings
- Building blocks, with sources in Q2–Q8:
  - foxess_modbus supports H3/H3 Pro/H3 Smart over RS485 or Modbus TCP, with 10 s polling and BMS kWh remaining.
  - The cloud Open API v3 scheduler supports per-group workMode, minSocOnGrid, fdSoc and fdPwr.
  - The cloud scheduler conflicts with local writes (code comment and forum).
  - Remote-control writes are watchdog-protected.
  - EEPROM endurance is unknown for FoxESS.

### Inferences
- **[inference]** Step 0: read the exact model string and Manager firmware from the inverter or FoxCloud. Note whether the owner's FoxCloud scheduler groups set their own `minSocOnGrid`.
- **[inference]** Step 1, read-only:
  - Install HA plus foxess_modbus.
  - If it is an H3 Smart, try native Modbus TCP first (inverter protocol PROT-F, slave 247, "direct" adapter). Otherwise use the logger/EMS RS485 pair (H3 pins 1/2; H3 Pro pins 17/18) to a Waveshare RS485-to-ETH (B) or Elfin EW11.
  - Do not touch writable entities: disable them in HA, or keep them out of any automation.
  - Leave the FoxCloud scheduler unchanged. Reads do not conflict with it.
- **[inference]** Step 2, bridge: an HA automation pushes a compact snapshot to a new Worker route (bearer-protected like `/presence`). The Worker prefers fresh local data and falls back to the cloud read, logging which source it used in `decisions`.
- **[inference]** Step 3, cloud-side control for "ready by departure":
  - Use `/op/v3/device/scheduler/get` → modify the group → `/op/v3/device/scheduler/enable`, with `extraParam` nesting and `isDefault=false`.
  - Read back after every write, and alert via ntfy on mismatch.
  - Never use `battery/soc/set` or `setting/set` while the scheduler is enabled (44096).
  - Budget calls against 1,440/day.
- **[inference]** Step 4, optional local control:
  - Disable the FoxCloud Mode Scheduler. Have HA own ForceCharge 11:00–14:00 and ForceDischarge 18:00–21:00 via foxess_modbus "Force Charge"/"Force Discharge" work-mode options (remote control with watchdog).
  - Hold the battery with max discharge current = 0 (evcc's real-hardware approach) or by raising 46611/41011 on change only.
  - Never write on a timer. First test whether settings persist across a power cycle, and ask FoxESS AU about write endurance.

### Gaps
- Everything in steps 3–4 is untested on this site's inverter.
- Per-model writability for the exact AU 15 kW unit is unverified until the model and firmware are known.
