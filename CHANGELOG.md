# Changelog

Fork of [yannik2480/hikvision_bridge](https://github.com/yannik2480/hikvision_bridge). Updates come from this repository.

## 0.9.27

- Clip list: a recording longer than 15 minutes that contains detections is shown as one card per detection (detections less than 20 s apart are one card), instead of one card for the whole day.
- Each card shows the recorder's picture from the moment of the detection; a click starts playback 5 s before it.
- New picture endpoint `/api/hikvision_bridge/frame/...` with source checks and caching.
- Updates, documentation and issue links now point to kolczan07/Hikvision_Bridge.

## 0.9.26 (fork)

- Timeline markers are read from the recorder's own event log (`logSearch`: motion, person, vehicle), not only from Home Assistant history. Markers are de-duplicated against events already known to HA.
- Person events use the kind `target_human` everywhere (no more "target person" label).
- Calendar offers only days that have recordings; the search goes back 6 months and earlier months without recordings are disabled.
- Calendar: the cell of today is shown again (CSS class clash fixed).
- Ported to aiohikvision 0.2 (`aiohikvision[isapi,scrambling]==0.2.0b4`), fixing "Invalid handler specified" / `BridgeFault` import error on Home Assistant 2026.12.
- Tests: new tests for the event log, recorder markers and the frame view.
