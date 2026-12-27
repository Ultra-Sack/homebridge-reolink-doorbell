# homebridge-reolink-doorbell

Watches a Reolink doorbell for button presses over Reolink's **Baichuan**
protocol, and rings it in HomeKit by triggering **camera.ui's** existing
camera+doorbell accessory.

## Why it works this way

HomeKit only fully supports the Doorbell service when it's on the **same
accessory** as a Camera service - a standalone ring-only accessory shows up
as "Not Supported" in the Home app, no matter what category it's given.

Rather than duplicate a whole camera/video pipeline just to satisfy that,
this plugin assumes you already have the doorbell exposed as a camera in
[camera.ui](https://github.com/seydx/camera.ui) (which most Reolink
Homebridge setups do). It connects to the doorbell directly over Baichuan
(TCP port 9000) to catch the `doorbell` push event the instant the button is
pressed, then calls camera.ui's HTTP automation endpoint so that camera.ui's
*own* accessory - which already satisfies HomeKit's camera+doorbell
requirement - is the one that actually rings.

## Requirements

- Homebridge 1.8+ or 2.0+, Node 18/20/22
- A standalone Reolink doorbell (WiFi or PoE) reachable on your LAN, with
  its local username/password (the same ones used in the Reolink app)
- camera.ui already showing that doorbell as a camera, with:
  - its HTTP server enabled (`http.active: true` in camera.ui's platform
    config, with a port set)
  - `"doorbell": true` set on that camera's entry

### Enabling camera.ui's side

In camera.ui's platform config:

```json
{
  "platform": "CameraUI",
  "http": {
    "active": true,
    "port": 7272,
    "localhttp": false
  },
  "cameras": [
    {
      "name": "Front Door",
      "doorbell": true
    }
  ]
}
```

(Keep the rest of that camera's existing config - `videoConfig`, etc. -
this just adds the `doorbell` flag and turns on the HTTP server platform-wide
if it isn't already.)

## Installation

Not published to npm yet - build and side-load it:

```bash
npm install
npm run build
npm pack
```

Then install the resulting `.tgz` into your Homebridge container (see the
project's setup notes for the exact side-load command) and restart
Homebridge.

## Configuration

```json
{
  "platforms": [
    {
      "platform": "ReolinkDoorbell",
      "doorbells": [
        {
          "name": "Front Door",
          "host": "192.168.0.80",
          "port": 9000,
          "username": "admin",
          "password": "your-camera-password",
          "channel": 0,
          "ringThrottleSeconds": 3,
          "cameraUi": {
            "host": "127.0.0.1",
            "port": 7272,
            "cameraName": "Front Door"
          }
        }
      ]
    }
  ]
}
```

| Field | Required | Notes |
|---|---|---|
| `name` | yes | Just a label for logging |
| `host` | yes | Doorbell's local IP address |
| `port` | no | Baichuan port, default `9000` |
| `username` / `password` | yes | Local camera credentials |
| `channel` | no | `0` for a standalone doorbell |
| `ringThrottleSeconds` | no | Suppresses duplicate rings fired in quick succession from one press (default `3`) |
| `talkBackchannelPort` | no | Internal Baichuan talk bridge port, default `8555` - see below |
| `talkAnnounceShimPort` | no | Point camera.ui's `returnAudioTarget` at this one, default `8556` - see below |
| `cameraUi.host` | yes | Where camera.ui's HTTP server is reachable - `127.0.0.1` if it runs in the same Homebridge instance |
| `cameraUi.port` | yes | camera.ui's HTTP automation port (the `http.port` you set above) |
| `cameraUi.cameraName` | yes | Must exactly match that camera's `name` in camera.ui's config |
| `cameraUi.ringRepeatCount` | no | Trigger the ring this many times per press, like a traditional 2-3x chime (default `1`) |
| `cameraUi.ringRepeatDelaySeconds` | no | Delay between repeats (default `1.5`) |

Multiple doorbells can be listed if you add more in future - each just
needs its own `cameraUi` block pointing at its matching camera.ui camera,
and its own `talkBackchannelPort` if you're using two-way audio on more
than one.

## Two-way audio

This doorbell's own RTSP server **rejects a pushed audio stream outright**
(`405 Method Not Allowed` on `ANNOUNCE`) - so camera.ui's `returnAudioTarget`
can never point at the camera directly, no matter the codec/path used.

This plugin runs two small local servers to bridge that gap:

1. A Baichuan talk bridge (`talkBackchannelPort`, default `8555`) - via
   `nodelink-js`'s `BaichuanRtspBackchannelServer`. It implements the
   ONVIF-style backchannel flow (`DESCRIBE` -> `SETUP` -> `RECORD`) and
   translates a pushed RTSP stream into a real Baichuan `TalkSession`.
2. An ANNOUNCE-compatible shim in front of it (`talkAnnounceShimPort`,
   default `8556`). ffmpeg's own RTSP publish flow (what camera.ui's
   `returnAudioTarget` drives) always sends `ANNOUNCE` first, which (1)
   above doesn't implement - the shim answers `ANNOUNCE` directly and
   rewrites the follow-up `SETUP` request so it reaches the bridge
   correctly. It never touches the actual audio bytes, only the RTSP
   control messages. Verified against a real ffmpeg publish end-to-end
   (131 RTP packets in, matching ADPCM blocks out) as part of building this.

Point camera.ui's `returnAudioTarget` at **the shim** (8556), not the
bridge (8555) directly:

```json
"returnAudioTarget": "-acodec pcm_mulaw -ar 8000 -ac 1 -f rtsp -rtsp_transport tcp rtsp://127.0.0.1:8556/talk"
```

and enable incoming audio (hearing the visitor) the normal way, pointed at
the doorbell's own stream:

```json
"source": "-i http://192.168.0.80/flv?port=1935&app=bcs&stream=channel0_ext.bcs&user=admin&password=YOUR_PASSWORD",
"audio": true
```

If you change either port from its default, update `returnAudioTarget`'s
port to match `talkAnnounceShimPort`.

## Ring sensor (for automations)

Add a `ringSensor` block to a doorbell's config to publish a HomeKit
**Contact Sensor** accessory that opens briefly on every ring, then
auto-closes:

```json
"ringSensor": {
  "name": "Front Door Ring",
  "openSeconds": 3
}
```

Unlike the Doorbell service, a Contact Sensor has no camera-pairing
requirement, so this one *is* published as a normal accessory by this
plugin - it'll show up in the Home app and can be used as a trigger for
any automation ("when Front Door Ring opens, do X"). Leave `ringSensor`
out entirely if you don't want it; it's off by default.

## Repeating the ring

Set `cameraUi.ringRepeatCount` above 1 to trigger camera.ui multiple times per
press, spaced by `ringRepeatDelaySeconds` (default 1.5s) - similar to how a
traditional wired chime plays "ding-dong... ding-dong." Each repeat is a
separate call to camera.ui's doorbell endpoint, so it should produce a
separate HomeKit doorbell event and HomePod announcement each time, not just
one longer sound. Note this repeats the *camera.ui* trigger only - the
HomePod's actual chime tone still isn't something either this plugin or
HomeKit exposes any control over (see the two-way audio section's sibling
discussion on chime sounds); this only controls how many times it fires.

## Custom audio on ring

Add a `customAudio` block to play an audio file through the doorbell's own
speaker automatically on every ring - no HomeKit tap-to-talk needed:

```json
"customAudio": {
  "filePath": "/homebridge/sounds/welcome.mp3",
  "volumeGainDb": 6
}
```

Any format ffmpeg reads works (mp3, wav, m4a, etc) - it's decoded and
resampled to whatever format the camera's talk channel actually reports
wanting (queried fresh each time, not assumed), then sent over the same
Baichuan `TalkSession` mechanism as two-way audio.

Since the doorbell only has one talk slot, this briefly occupies it while
playing - the stuck-channel reset (above) runs first so it starts from a
clean state, but if someone taps "talk" in the Home app in the same instant
a clip is playing, one will have to wait for the other. In practice, a
short clip finishes well before a person could react to the notification
and tap talk.

## What this plugin does *not* do

- It doesn't publish a Doorbell/camera accessory of its own to HomeKit -
  by design, per the explanation above. If you're upgrading from an
  earlier version that did, it will automatically remove that old cached
  accessory on startup. It *does* optionally publish a Contact Sensor (see
  above), since that service type doesn't have the same limitation.
- It doesn't touch outgoing video/streaming at all - that stays entirely
  with camera.ui, same as before. It only bridges the return-audio leg for
  two-way talk.

## Siren switches (v0.9.0+)

Add a `sirens` array to create a HomeKit **Switch** per device. Turning it on sounds that device's siren; it switches itself off after `durationSeconds` (default 10), or when you turn it off.

```json
"sirens": [
  { "name": "Front Door Siren", "host": "192.168.0.80", "username": "admin", "password": "YOUR_PASSWORD", "durationSeconds": 10 },
  { "name": "Argus 4 Pro Siren", "host": "192.168.0.x", "username": "admin", "password": "YOUR_PASSWORD", "transport": "auto" },
  { "name": "Argus 3 E Siren", "host": "192.168.0.y", "username": "admin", "password": "YOUR_PASSWORD" }
]
```

- Set `durationSeconds` to `0` to keep the siren sounding until you turn the switch off. Reolink firmware stops the siren after its own built-in time, so the plugin re-sends the command every 15 seconds while it's on (untested on real hardware; there may be a brief gap between repeats).
- The plugin connects only when you flip the switch and disconnects afterwards, so battery/solar cameras can sleep. Expect a few seconds' delay if the camera is asleep.
- Whether a given model actually has a siren isn't something Reolink documents for every device. If the device doesn't support it, the switch flips back off and the Homebridge log says why.
- If a battery camera can't be reached over TCP, set `transport` to `udp` and provide its `uid`.
