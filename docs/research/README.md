# Research

Prior-art and integration research for this controller, kept so it does not
have to be redone. Check here before researching these topics again, and
re-check a report's version table before building on it: the projects move
fast.

| Report | Date | Covers |
|---|---|---|
| [Home Assistant EV charging prior art](reports/Home%20Assistant%20EV%20charging%20prior%20art.md) | 2026-12-18 | evcc, Predbat, EMHASS, HA EV charging projects (HESC/EV-Control Pro, EV Trip Planner, EV Smart Charger, ev_smart_charging, SolarCharger, TeslaSolarCharger), FoxESS local control (foxess_modbus, cloud scheduler writes, RS485/Modbus TCP), Tesla in HA (Tessie, Teslemetry, Fleet, local BLE, native scheduled departure), Google Calendar in HA, trip-energy estimation; fit against SPEC.md's invariants, a ready-by design from borrowed parts, and a staged migration to HA and local control |

Layout:

- `reports/` holds one synthesized report per research request. Each claim is
  tagged with how it was checked ([code], [docs], [README], [forum], [data],
  [inference]), and links are pinned to the commits that were read.
- `research_notes/<report title>/` holds the per-topic notes behind that
  report, with more detail (register addresses, payload shapes, line numbers).

To extend a topic, add a new report and notes folder with a new title rather
than editing an old one, so each report stays a dated snapshot.
