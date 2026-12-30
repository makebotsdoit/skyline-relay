# Skyline Relay

One prompt, eight versions of Claude Opus, the same 3D rooftop parkour game. Seven work. One never loaded.

**[Pick a version and play](https://makebotsdoit.github.io/skyline-relay/)**

You need a computer with a keyboard. There are no touch controls.

| Version | Model released | Build time | Est. API cost | |
|---|---|---|---|---|
| Opus 5.6 | Dec 2026 | 39m 39s | $8.69 | [Play](https://makebotsdoit.github.io/skyline-relay/opus-5.6/) |
| Opus 5.5 | Sep 2026 | 38m 47s | $12.44 | [Play](https://makebotsdoit.github.io/skyline-relay/opus-5.5/) |
| Opus 5 | Jul 2026 | 63m 09s | $26.14 | [Play](https://makebotsdoit.github.io/skyline-relay/opus-5/) |
| Opus 4.8 | May 2026 | 25m 35s | $8.90 | [Play](https://makebotsdoit.github.io/skyline-relay/opus-4.8/) |
| Opus 4.7 | Apr 2026 | 24m 22s | $12.54 | [Play](https://makebotsdoit.github.io/skyline-relay/opus-4.7/) |
| Opus 4.6 | Feb 2026 | 19m 50s | $8.86 | [Play](https://makebotsdoit.github.io/skyline-relay/opus-4.6/) |
| Opus 4.5 | Nov 2025 | 24m 07s | $13.87 | [Play](https://makebotsdoit.github.io/skyline-relay/opus-4.5/) |
| Opus 3 | Mar 2024 | about 9m | unknown | [Watch it load](https://makebotsdoit.github.io/skyline-relay/opus-3/) |

One try per model. Costs are estimates at API rates. Opus 3 ran in a regular chat and couldn't run its game. The rest ran in Claude Code at high effort.

## Controls

| Key | Action |
|---|---|
| Space | Start, jump, vault |
| A / D or Left / Right | Change lane |
| S or Down | Slide |
| R | Restart |
| E | Endless Night, after you finish |

In Opus 4.5 and 4.6 the steering is mirrored. That is how the models built it, so it stays.

## Play offline

Choose **Code > Download ZIP**, unpack it and open `index.html` in desktop Chrome.

## About

The code in every `opus-*` folder is exactly what the model produced, with no manual edits. The full prompt is in `prompt.txt`.

From the video "I Made the Same Game With 8 Versions of Claude Opus" by [Make Bots Do It](https://www.youtube.com/@MakeBotsDoIt).

Three.js r152 is included under the MIT License, see `LICENSE-three.txt`. The Archivo Black font is under the SIL Open Font License, see `fonts/LICENSE-archivo-black.txt`. This is an independent experiment, not an Anthropic product.
