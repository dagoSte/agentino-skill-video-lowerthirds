# video-lowerthirds

> **Overlay timed text bands — lower-thirds, speaker names, chapter markers, call-outs — on a video with configurable position, font, colour, and semi-transparent background. One ffmpeg pass.**

An Agentino skill that draws any number of timed text bands on top of a video. Each band has its own text, time window, and position (9 presets: corners + edges + centre). The result is an MP4 with the text baked in — survives any further re-encode and plays everywhere.

Classic use cases: chyron "Speaker: John Doe / CTO at Example Inc.", educational call-outs ("Pro tip: use -preset veryslow"), chapter reminders ("Part 2 of 5"), or timestamps.

## Install

Requires [Agentino](https://github.com/dagoSte/agentino) ≥ `1.2.0-rc.1` and `ffmpeg` with `libfreetype` + `fontconfig` (standard on Homebrew/apt builds).

```bash
brew install ffmpeg                                                    # macOS
# sudo apt install ffmpeg                                              # Debian / Ubuntu

agentino marketplace install agentino-os/agentino-skill-video-lowerthirds
agentino skill show video-lowerthirds
```

## Use

```bash
agentino skill exec video-lowerthirds --input-json '{
  "video_path": "/tmp/talk.mp4",
  "bands": [
    {"text": "Stefano Dagostino", "start_s": 1.0, "end_s": 5.0, "position": "bottom-left"},
    {"text": "Founder @ Agentino", "start_s": 1.0, "end_s": 5.0, "position": "bottom-right"},
    {"text": "Part 1: Why local-first", "start_s": 7.0, "end_s": 11.0, "position": "top-center"}
  ],
  "output_path": "/tmp/talk.lowerthirds.mp4",
  "font_size": 36,
  "font_color": "white",
  "box_color": "black",
  "box_opacity": 0.75
}'
```

### Example output

```json
{
  "output_path": "/tmp/talk.lowerthirds.mp4",
  "input_duration_s": 13.567,
  "output_duration_s": 13.567,
  "band_count": 3,
  "font_name": "Arial",
  "font_size": 36
}
```

## Use with agentino run

```bash
agentino run "overlay 'Stefano Dagostino' bottom-left from 1 to 5 seconds on /tmp/talk.mp4, save to /tmp/talk.lowerthirds.mp4"
```

Multiple bands can be described in prose too — the LLM planner assembles the `bands[]` array from the description.

## Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `video_path` | string | **required** | Source video. |
| `bands` | array | **required** | List of `{text, start_s, end_s, position?}` objects. `position` is one of 9 presets (see below). |
| `output_path` | string | `<video>.lowerthirds.<ext>` | Destination MP4. |
| `font_name` | string | `Arial` | Font family (must be installed and discoverable via fontconfig). |
| `font_size` | integer | `32` | Font size in points. 32 at 1080p, 24 at 720p, 44 at 4K. |
| `font_color` | string | `white` | Text fill colour. Named (`white`, `yellow`, …) or `#RRGGBB`. |
| `box_color` | string | `black` | Background box fill colour. |
| `box_opacity` | number | `0.7` | Background box opacity (0.0 = transparent, 1.0 = solid). |
| `box_padding` | integer | `12` | Padding in pixels between text and box edges. |
| `margin` | integer | `60` | Distance from edge(s) implied by `position`. |

### Position presets

`top-left` / `top-center` / `top-right` / `middle-left` / `middle-center` / `middle-right` / `bottom-left` / `bottom-center` / `bottom-right`.

## Outputs

- **`output_path`** — absolute path to the annotated MP4.
- **`input_duration_s`** / **`output_duration_s`** — should match; audio stream is copied.
- **`band_count`** — number of text bands rendered.
- **`font_name`**, **`font_size`** — resolved style.

## How it works

1. **Validate every band** — non-empty text, `start_s < end_s`, windows within `[0, duration]`, valid position keyword.
2. **Write each text to a file** in a tempdir — avoids the nightmare of escaping `:`, `\`, `'`, `%` inside the filter string.
3. **Build one `drawtext` filter per band** with `fontfile=:font=<name>`, `textfile=<path>`, `fontcolor`, `fontsize`, `box=1 boxcolor=<c>@<opacity>`, position expressions, and `enable='between(t, start, end)'` so each band only renders in its window.
4. **Chain them with commas** into a single `-vf` argument.
5. **Render** with `libx264` CRF 20 + `-c:a copy` (audio untouched) + `+faststart`.
6. **Clean up** the text files from the tempdir.

## Safety

- `sandbox_level: none` (ffmpeg + fontconfig discovery).
- `network_access: false`.
- `file_access: read-write`.
- `agentino skill exec skill-security-check -i path=skill.yaml` → zero findings.

## License

MIT — see [`LICENSE`](./LICENSE).
