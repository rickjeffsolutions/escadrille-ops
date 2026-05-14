# CHANGELOG

All notable changes to Escadrille Ops will be documented here. I try to keep this updated but no promises.

---

## [2.7.1] - 2026-05-02

- Hotfix for the NOTAM polygon parser that was dropping temporary flight restrictions with altitudes expressed in AGL rather than MSL — this was silently excluding TFRs from route planning which is, uh, bad (#1337)
- Fixed a unit conversion bug in the drift report module that was outputting buffer distances in feet when the EPA XML schema expects meters; nobody caught this for two weeks which says something about how often those reports get audited
- Minor fixes

---

## [2.7.0] - 2026-04-11

- Chemical manifest reconciliation now does a proper three-way match between the load ticket, the flow meter telemetry, and the filed application record — previously it was just comparing two of the three and calling it good (#1298)
- Overhauled the pilot duty-hour compliance tracker to correctly handle split-duty rest periods under Part 137; the old logic was treating any rest as qualifying rest which was wrong and I'm surprised it hadn't caused a violation flag yet
- Added bulk chemical ordering from the supplier catalog with per-product EPA registration number validation before anything gets submitted (#1301)
- Performance improvements

---

## [2.6.3] - 2026-02-28

- Patched the route optimizer to respect Class B airspace lateral boundaries when generating swath passes near metro-adjacent ag fields — came up because of a specific job outside Sacramento (#1187)
- The PDF export for drift reports was silently truncating product names longer than 48 characters in the applicator certification block, which is a lot of pesticide trade names, it turns out (#1203)

---

## [2.5.0] - 2025-08-14

- Big refactor of the FAA NOTAM ingestion pipeline to use the new ICAO format feed instead of the legacy FNS format that got deprecated; this touched basically everything in the preflight briefing stack (#892)
- Application rate calculations now account for variable-rate prescription maps in the common ag retailer export formats (SST, Agrian, a couple others) — you can finally upload the grower's zone map directly instead of doing the math yourself (#441)
- Added a hard limit and warning UI for operators approaching their annual restricted-use pesticide reporting thresholds by state; some states are 15 lbs active ingredient and that sneaks up on you
- Performance improvements