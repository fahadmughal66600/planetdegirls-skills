# HyperFrames notes for Planet De Girls reels

Practical notes from building the first reel on the owner's Windows computer. Read before running the CLI.

## Running the tools

- Run the CLI through the skill launcher, from the project folder: `node "C:/Users/HP/.claude/skills/hyperframes/scripts/plugin-cli.mjs" <command>`.
- Node and FFmpeg may not be on PATH in Git Bash. Add them first:
  `export PATH="/c/Program Files/nodejs:$(dirname "$(ls -d /c/Users/HP/AppData/Local/Microsoft/WinGet/Packages/Gyan.FFmpeg*/ffmpeg-*/bin/ffmpeg.exe)"):$PATH"`
- Git is at `C:\Program Files\Git\cmd` and may not be on PATH either.
- Python is not installed. Write helper scripts as Node `.mjs` files.
- PowerShell 5.1 misreads UTF-8 files without a BOM (it breaks "·" and "–"). Prefer Node or Git Bash for file edits.
- The machine has little free memory. Close other apps before rendering, and run the render in the background.

## Project shape

```
index.html            root: 1080 x 1920, one host div per scene + <audio id="vo">
compositions/*.html   one scene each, everything inside <template>
assets/voiceover.mp3
assets/logo.png       from the brand skill
assets/fonts/PlusJakartaSans.ttf
assets/img/*.jpg      product photos downloaded from Shopify
```

Each scene host in `index.html` needs `data-composition-id` equal to the scene's id and timeline key, `data-composition-src`, `data-start`, `data-duration`, `data-track-index="1"`, `data-track-kind="graphics"`, `data-width="1080"`, `data-height="1920"`. The voiceover is `<audio id="vo" class="clip" src="assets/voiceover.mp3" data-start="0" data-duration="<length>" data-track-index="2" data-volume="1">`. The root `data-duration` is the video length: make it the voice length plus about 2 seconds for the end screen.

Inside each scene: `const tl = gsap.timeline({ paused: true }); ... window.__timelines["<id>"] = tl;`.

## Errors already hit, and the fix

| `check` finding | Fix |
| --- | --- |
| Text below the 28 px floor (small badges, size chips) | Make it 28 px or larger; enlarge the badge instead of shrinking the text. |
| `outside_safe_zone` | Move content up so everything sits between y 288 and 1248. |
| `content_overlap` between captions that swap | Fade the old one out (0.15 s) before the new one fades in. |
| `gsap_repeated_fromto_without_baseline` | Use `tl.fromTo` only for the first tween of an element; later tweens on it use `tl.to`. |
| `line_unread` on the last line | Hold the end screen longer (at least 2 s after the last line appears). |

The contact sheet in `snapshot` may be skipped with a "missing file" warning even though the PNGs exist; read the PNGs directly.

## Timing to the voice

Find line boundaries with FFmpeg:

```
ffmpeg -i assets/voiceover.mp3 -af silencedetect=noise=-35dB:d=0.3 -f null -
```

Start each scene slightly before its line (about 0.2 to 0.4 s) and bring in each caption when its words are spoken.
