# Changelog

Fork of [yannik2480/hikvision_bridge](https://github.com/yannik2480/hikvision_bridge). Updates come from this repository; changes of the original are merged in.

## 0.9.35

- Synced with the original 0.9.31: image settings a recorder leaves out of the image document are read on their own (#126), strobe light on/off (#122), the panel can show the cameras of one device only (#124), detections of cameras that fail on the event trigger list (#128), the live stream follows a channel whose direct camera link fails, live view tries WebRTC first for G.711 cameras (#132) and falls back to TCP (#131), door stations set up without reads nothing uses (#127).
- Kept: per-detection cards with pictures, the timeline marker in the middle, and writing image settings behind a recorder.

## 0.9.34

- Timeline, zoomed in: the time marker stays in the middle and the recordings slide under it during playback, as in Hik-Connect, instead of the marker running across the timeline. Scrolling or zooming by hand still stops the following for a while.

## 0.9.33

- Synced with the original 0.9.28: PTZ buttons on the live picture and zoom/focus through an older recorder's proxy (#101), the zero channel of a recorder as a camera (#119), polls stop with Home Assistant (#120), door station card numbers, access code names and motion sensor (#105, #109), encrypted H.264 fix (#112), alarm server posts of channel 33 and up (#114), aiohikvision up to 0.2.11, new README.
- Kept: per-detection cards with pictures and image settings behind a recorder.

## 0.9.32

- Image settings behind a recorder: a recorder that took the channel document after refusing the library's write gets that document first from then on, so a setting is not refused and retried every time (the recorder's refusals of the library's write come and go).

## 0.9.31

- Image settings behind a recorder, colour settings (brightness, contrast, saturation, ...): the recorder's web page writes a small `ImageChannel` document at `/ISAPI/Image/channels/<ch>`; a write the recorder refused is now tried that way too, after the section path of 0.9.30. The log shows `Retrying the image setting ... as a channel document`.

## 0.9.30

- Image settings (brightness, contrast, supplement light, ...) of a camera behind a recorder: when the recorder refuses the write (HTTP 400, invalidContent), it is tried once more at the sub-resource named as its section (`SupplementLight`, `Color`), which is what the recorder's own web page writes. Experimental; the log line `Retrying the image setting` shows when it happens.

## 0.9.29

- Based on the original 0.9.27b3 (door station access entries, DHCP discovery, schedule holidays, device triggers, restart action, encrypted H.264 fix, aiohikvision 0.2.6).
- Clip list: a recording longer than 15 minutes that contains detections is shown as one card per detection (detections less than 20 s apart are one card), instead of one card for the whole day.
- Each card shows the recorder's picture from the moment of the detection; a click starts playback 5 s before it.
- New picture endpoint `/api/hikvision_bridge/frame/...` with source checks and caching.
- Updates, documentation and issue links point to kolczan07/Hikvision_Bridge.

## Taken over by the original (0.9.27b1 and later)

- Timeline markers from the recorder's event log (#107).
- Day picker with only the days that have recordings (#106).
