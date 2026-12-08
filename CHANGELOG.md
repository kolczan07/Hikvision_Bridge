# Changelog

Fork of [yannik2480/hikvision_bridge](https://github.com/yannik2480/hikvision_bridge). Updates come from this repository; changes of the original are merged in.

## 0.9.28

- Based on the original 0.9.27b3 (door station access entries, DHCP discovery, schedule holidays, device triggers, restart action, encrypted H.264 fix, aiohikvision 0.2.6).
- Clip list: a recording longer than 15 minutes that contains detections is shown as one card per detection (detections less than 20 s apart are one card), instead of one card for the whole day.
- Each card shows the recorder's picture from the moment of the detection; a click starts playback 5 s before it.
- New picture endpoint `/api/hikvision_bridge/frame/...` with source checks and caching.
- Updates, documentation and issue links point to kolczan07/Hikvision_Bridge.

## Taken over by the original (0.9.27b1 and later)

- Timeline markers from the recorder's event log (#107).
- Day picker with only the days that have recordings (#106).
