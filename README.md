# Frigate Modern Hass Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/release/QuadNL/frigate-modern-hass-card.svg)](https://github.com/QuadNL/frigate-modern-hass-card/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Ko-Fi][ko_fi_shield]][ko_fi]

> **AI Assistance Notice**
> This card was built with the help of an AI coding assistant. All code has been personally reviewed, tested on a real Frigate setup, and is actively maintained. Found a bug or have a suggestion? Open an issue on GitHub.

A modern, feature-rich Lovelace card for [Frigate NVR](https://frigate.video) in Home Assistant.

## Features

- **Live stream**: native player controls (play, mute, volume, fullscreen), with optional low-latency go2rtc streaming
- **Multi-camera grid**: any number of cameras, with a configurable column count; tap a camera to open it, or go fullscreen for a wall view
- **Timeline**: visual recording + event timeline, click to seek, drag to pan
- **Event tabs**: Clips · Snapshots · Recordings · Reviews · Kept (favourites)
- **Recording viewer**: custom playback controls with correct clip duration, seek bar, download-from-position
- **Reviews**: alert/detection severity, mark-reviewed, hide-reviewed filter
- **Clip download**: download any recording from your current seek position
- **Responsive layout**: wide mode shows stream + events side-by-side
- **Theming**: dark / light / auto, custom accent + background colour picker
- **Auto-rotate**: configurable interval rotation across cameras

## Installation via HACS

1. Open HACS → Frontend
2. Click ⋮ → Custom repositories
3. Add `https://github.com/QuadNL/frigate-modern-hass-card` as type **Dashboard**
4. Install "Frigate Modern Hass Card"
5. Hard-refresh your browser

## Manual Installation

Download `frigate-modern-hass-card.js` from the [latest release](https://github.com/QuadNL/frigate-modern-hass-card/releases/latest) and place it in your `config/www/` folder.

Add to your Lovelace resources:
```yaml
url: /local/frigate-modern-hass-card.js
type: module
```

## Configuration

### Minimal (single camera)
```yaml
type: custom:frigate-modern-hass-card
camera_entity: camera.front_door
```

![Single camera view](https://github.com/user-attachments/assets/9e10b2f5-1069-4265-b949-8589283353d4)

### Multi-camera
```yaml
type: custom:frigate-modern-hass-card
title: Security
cameras:
  - entity: camera.front_door
    name: Front Door
  - entity: camera.backyard
    name: Backyard
  - entity: camera.garage
    name: Garage
  - entity: camera.side_gate
    name: Side Gate
default_view: single     # or 'grid'
```
![Multi-camera grid view](https://github.com/user-attachments/assets/51109eec-b8b3-424a-aa77-322c9a00e71a)

### All options
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `camera_entity` | string | none | Single camera entity (shorthand) |
| `cameras` | list | none | List of `{entity, name, span, color, streams, stream_selection}` objects. `span` makes a camera occupy several tiles, `color` (hex, e.g. `'#e6a700'`) sets its colour on the grid view timeline. `streams` and `stream_selection` choose its go2rtc stream, see [Choosing the stream](#choosing-the-stream) |
| `title` | string | none | Card title |
| `subtitle` | string | none | Card subtitle |
| `default_view` | string | `single` | `single` or `grid` |
| `theme` | string | `dark` | `dark`, `light`, `auto` |
| `time_format` | string | `auto` | `auto` follows the 12/24 hour setting in your Home Assistant profile; `12h` or `24h` to override |
| `accent_color` | string | none | Custom accent colour (hex) |
| `bg_color` | string | none | Custom background colour (hex) |
| `window_hours` | number | `6` | Hours the timeline shows when the card opens. Zoom and drag to see more |
| `rotate_on_load` | boolean | `false` | Auto-rotate cameras on load |
| `rotate_seconds` | number | `30` | Rotation interval in seconds |
| `stream_height` | number | none | Max stream height in vh |
| `hidden_tabs` | list | `[]` | Tabs to hide: `recordings`, `clips`, `snapshot`, `reviews`, `kept` |
| `grid_layout` | string | `auto` | Named layout, see below. Sets the columns and tile sizes together |
| `grid_columns` | string/number | `auto` | Grid columns: `auto`, or `1`–`6`. Use `1` to stack cameras vertically |
| `stack_on_mobile` | boolean | `true` | Show one camera per row on a phone, whatever the layout says |
| `min_tile_width` | number | `200` | Narrowest a grid tile may get, in pixels, before the grid drops a column |
| `events_collapsed` | boolean | `false` | Start with the events panel hidden, giving the cameras the full width |
| `live_provider` | string | `hls` | Live view source: `hls` (Home Assistant stream) or `go2rtc` |
| `go2rtc_mode` | string | `mse` | go2rtc transport: `mse`, `webrtc`, or `auto` |
| `stream_selection` | object | none | Which of a camera's `streams` to play where: `default`, `grid`, `mobile`, `mobile_grid`. See [Choosing the stream](#choosing-the-stream) |
| `debug` | boolean | `false` | Log to the browser console why the live view picked what it picked |

### Grid layout

Easiest in the visual editor: **Grid layout** shows each arrangement as numbered
tiles, so you can see what you are picking. Choosing a layout sets both the column
count and the tile sizes. Layouts with fewer tiles than you have cameras are not
offered.

The number in front of each camera in the list is the tile it fills. To move a
camera, pick it in the tile where you want it: if it was already somewhere else,
the two cameras swap places.

In YAML the same thing is one line:

```yaml
grid_layout: 6-big   # one large camera with five smaller ones
```

| Layout | Arrangement |
| --- | --- |
| `auto` | Fits the number of cameras and the space available |
| `2-row` / `2-col` | Two cameras, stacked or side by side |
| `3-big` | One large plus two |
| `4` / `9` / `16` | Equal tiles |
| `6-big` | One large plus five |
| `8-big` | One large plus seven |
| `10-big` | Two large plus eight |

Layouts scale down: the columns reduce and the large tiles shrink with them, so
one configuration works on every screen.

On a phone the cameras stack, one per row, whatever the layout says. A grid on a
phone leaves every camera too small to see anything in. If you want the grid
there anyway, for two cameras side by side or a small overview:

```yaml
stack_on_mobile: false
```

With stacking off, `min_tile_width` decides how narrow a tile may get before a
column is dropped. Lower it for more columns on a small screen.

If none of them fit, build your own with `grid_columns` and a `span` per camera.
`span` takes a number for a square or `{cols: 2, rows: 1}` for a wide tile:

```yaml
grid_columns: 3
cameras:
  - entity: camera.front_door
    span: 2
  - entity: camera.garden
  - entity: camera.shed
```

### Events panel

On a wide screen the events list sits beside the cameras. The button next to the
fullscreen control folds it away, which gives the cameras the full width. To start
that way:

```yaml
events_collapsed: true
```

## Low-latency live view with go2rtc

By default the live view uses Home Assistant's own stream, which buffers several
seconds ahead. Frigate ships with go2rtc built in, and streaming through that
instead cuts the delay to roughly a second and is noticeably lighter on the
browser, which matters most in grid view, where every camera streams at once.

This is **opt-in**. To enable it, add one line to your card configuration:

```yaml
type: custom:frigate-modern-hass-card
camera_entity: camera.front_door
live_provider: go2rtc
```

Or in the visual editor: **Live view provider → go2rtc**.

No extra setup is needed. The card reaches go2rtc through the Frigate
integration's own proxy, so there is no separate URL or port to configure and it
keeps working remotely and in the companion apps. If go2rtc can't be reached,
the card falls back to the Home Assistant stream on its own. In grid view each
camera falls back independently, so one problematic camera won't take the others
down with it.

### Transport

| Value | Behaviour |
| --- | --- |
| `mse` (default) | Everything runs over the proxied connection. Works locally, remotely and in the companion apps. |
| `webrtc` | Lowest possible latency, but connects straight to go2rtc's own port, which usually only resolves on the local network. |
| `auto` | Leaves the choice to the player, which tries WebRTC first. |

```yaml
live_provider: go2rtc
go2rtc_mode: webrtc   # only worth trying on a local network
```

### Choosing the stream

By default the card plays the go2rtc stream named after the Frigate camera. If
Frigate's go2rtc has more than one stream for a camera, for example the main
stream, the camera's substream and a lighter one transcoded for phones, you can
list them per camera and pick which one plays where.

```yaml
type: custom:frigate-modern-hass-card
live_provider: go2rtc
default_view: grid
cameras:
  - entity: camera.front_door
    streams:              # label: go2rtc stream name
      Main: front_door
      Sub: front_door_sub
      Mobile: front_door_mobile
  - entity: camera.garden
    streams:
      Main: garden
      Sub: garden_sub
stream_selection:         # labels from the streams above
  default: Main           # single view
  grid: Sub               # grid tiles
  mobile: Mobile          # single view on a phone
  mobile_grid: Sub        # grid on a phone (optional, falls back to grid)
```

The names are the ones under `go2rtc: streams:` in your Frigate config, the
same ones Frigate's `live: streams:` refers to. The labels are yours.

**Where each one applies.** "Phone" means the card is phone-sized, the same test
that stacks the grid on a phone. Each place tries its own setting first and
falls back to the next one:

| Place | Tries, in order |
| --- | --- |
| Single view | `default` |
| Grid tile | `grid`, `default` |
| Single view on a phone | `mobile`, `default` |
| Grid tile on a phone | `mobile_grid`, `grid`, `mobile`, `default` |

A label the camera does not have is skipped. If none match, the first stream in
the camera's list plays. A camera can override any of them with its own
`stream_selection`.

**Picking a stream by hand.** When the camera lists two or more streams, the
single view shows a stream picker. A stream picked there is remembered on that
device only, like the stream choice in Frigate's own UI: your phone and your
desktop keep their own. **Auto** goes back to `stream_selection` and shows which
stream it chose. The picker only affects the single view; grid tiles always
follow `stream_selection`, so a closer look at one camera does not turn every
tile into a full-resolution stream.

**If a stream is missing.** When go2rtc has no stream by a configured name, the
card plays the camera's own stream instead and skips the missing one for as
long as the card is open. Picking it by hand tries it again. Cameras without
`streams` behave exactly as before.

## Requirements

- [Frigate NVR](https://frigate.video) with the [Frigate Home Assistant integration](https://github.com/blakeblackshear/frigate-hass-integration)
- Home Assistant 2023.x or later

## Support

If you like this card; why don't buy me a coffee? 😊
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/U2W120MCVZ)

[ko_fi_shield]: https://img.shields.io/static/v1.svg?label=%20&message=Ko-Fi&color=F16061&logo=ko-fi&logoColor=white
[ko_fi]: https://ko-fi.com/U2W120MCVZ


## License

MIT © QuadNL
