# Changelog

All notable changes to the `video-lowerthirds` Agentino skill are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-04-23

First public release for the Agentino marketplace.

### Added

- `agentino skill exec video-lowerthirds` overlays N timed text bands on a video:
  - Per-band `start_s`, `end_s`, and 1 of 9 position presets (top/middle/bottom × left/center/right).
  - Each text rendered via `drawtext` with `textfile=` so arbitrary UTF-8 (including `:`, `%`, `'`) works without shell quoting.
  - Configurable `font_name`, `font_size`, `font_color`, `box_color`, `box_opacity`, `box_padding`, `margin`.
  - Named colours (`white`, `yellow`, …) and `#RRGGBB` both accepted.
  - `-c:a copy` preserves the audio track byte-for-byte.
  - Single `ffmpeg -vf <chain>` pass with `libx264` CRF 20 + `+faststart`.

### Tested

- 13.57 s video + 3 overlapping bands (2 at bottom, 1 at top-center, `font_size=36`, `box_opacity=0.75`) → 13.57 s output, all bands appear at correct timestamps in QuickTime.
- Zero findings from `agentino skill exec skill-security-check -i path=skill.yaml` (fail-on = high).

### Requires

- Agentino ≥ 1.2.0-rc.1
- `ffmpeg` with `libfreetype` + `fontconfig` (standard on Homebrew / apt builds)
- The requested `font_name` installed and discoverable via `fc-list`
