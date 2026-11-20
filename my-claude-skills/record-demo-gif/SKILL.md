---
name: record-demo-gif
description: Turn a screen recording or ordered screenshots of an app, web page, or emulator into a trimmed, size-checked demo GIF. Use when asked to make or record a GIF or short demo of a UI flow.
---

# Record Demo GIF

Produce a short, truthful demo of a UI flow as a local GIF. Recording yields video or screenshots; encoding yields one `.gif` via the bundled script. Nothing here publishes anything; hand back the file path.

## Dependencies

- `python3` (standard library only; the script has no pip dependencies)
- `ffmpeg` and `ffprobe` on PATH. If either is missing, report it instead of installing software unprompted.

Check the script works: `python3 -I scripts/encode_gif.py --help`.

## Record the flow

Use whatever capture fits the platform:

- **Web or Electron/Code-OSS page:** a headless-browser video (for example Playwright `recordVideo`) or screenshots from a controlled browser. Set the video size equal to the viewport, otherwise it is scaled down and text becomes unreadable.
- **Android:** `adb shell screenrecord /sdcard/demo.mp4` then `adb pull`, or screenshots with `adb exec-out screencap -p`. Stop recording after the end state is visible.
- **iOS Simulator:** `xcrun simctl io booted recordVideo demo.mov`, or `xcrun simctl io booted screenshot`.

Rules for the recording itself:

- Tell one short story with three to six meaningful states. Wait for the real state before moving on; fixed waits are only for a reading hold after the state is verified.
- Keep one viewport or device size throughout. Do not splice frames from separate runs; if capture fails, discard and rerun.
- Show the real app. Do not fake states with mocks unless asked, and say so when you did.
- Capture no secrets, personal data, notifications, or unrelated windows. Never read or print credential values.
- Keep animations and scrolling in video mode so transitions are visible.
- Keep raw video, screenshots, and the GIF in a scratch or gitignored directory, not in the project tree.

## Encode

Video input, with trim, speed, final hold, and size controls:

```sh
python3 scripts/encode_gif.py /abs/demo.mp4 /abs/demo.gif \
  --start 2 --end 32 --speed 2 --final-hold 3 \
  --fps 10 --max-width 1200 --colors 128
```

Screenshot directory input (sorted by filename, identical dimensions):

```sh
python3 scripts/encode_gif.py /abs/frames /abs/demo.gif \
  --durations 1.5,1.5,1.5,3.5 --fps 10 --max-width 1200 --colors 128
```

Behavior:

- `--start` and `--end` pick one continuous interval in seconds, from observed video times, not guessed offsets. Defaults: whole video, 1x speed, 2 second final hold.
- `--speed` changes playback. Disclose the speed and interval beside the GIF so it does not imply real response latency.
- The final hold repeats the last frame so the end state can be read.
- `--fps` sets the GIF frame rate; raising it cannot recover motion the source did not capture (max 30).
- `--durations` takes one value for all screenshots or one per frame; hold the settled state longest. `--pattern` selects frames (default `*.png`). Video-only and screenshot-only flags are rejected on the wrong input.
- Trim and speed apply before palette conversion. The script refuses an empty or out-of-range interval, fewer than two output frames, fewer than two screenshots, mismatched dimensions, and overwriting without `--force`.

## Size budget

The default limit is 5 MiB (`--max-bytes`), and the script fails if the output is larger. Shrink in this order: reduce `--max-width`, then `--colors` (4 to 256), then `--fps`, then trim or raise `--speed`. Keep text readable. If it still does not fit, encode consecutive non-overlapping intervals into numbered parts and state each part's position (such as 2/3) and interval.

## Verify

1. Read the script's JSON summary: output path, interval and speed (or screenshot count), frame count, dimensions, duration, bytes.
2. Look at the encoded GIF itself, not only the source frames. If you can only see the first frame, decode samples with `ffmpeg -i demo.gif -vf fps=1 /tmp/check_%02d.png` and view them. Confirm the transition is legible, the last state is held, and nothing sensitive appears.
3. Return the absolute GIF path, and state whether the recording used the real app or a fixture, plus the speed and interval used.
