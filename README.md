# 4D4 Studio v0.3 — Android video editor (Compose + Media3)

Status: **UNTESTED**. Written without a compiler, device or After Effects. First build may need small API fixes (see bottom).

## What works (by design)
- Import video / audio / images. Real file names (v0.1 showed `document:1234`).
- V1 track (video + images, sequential) and A1 track (audio, mixed under V1).
- Timeline with playhead, tap-to-select, scrub slider, live timecode.
- Trim (range slider), split at playhead, delete, duplicate, reorder, image duration.
- Per-clip effects, all real Media3 effects in preview and export:
  brightness, contrast, saturation, RGB channel scale, scale, rotation, plus Warm/Cool/Noir/Vivid/Faded looks.
- Composition size: 1080x1920, 1920x1080, 1080x1080 (clips scale-to-fit).
- Project autosave and reload (`files/project.json`). Save button forces a write.
- MP4 export (H.264/AAC) with progress and cancel. Saved to `Movies/4D4Studio` (Android 10+) or app Movies folder.
- Plugin manager: imports .4d4fx / .glsl / .aex / .plugin for inspection only. Nothing is executed.

## After Effects import (v0.3)
Full .aep conversion does not exist here. The .aep binary is undocumented and cannot be read reliably, and
.aex plugins are desktop x86 code that needs After Effects' own host. What is built instead:

1. **Exporter bridge (real conversion path, needs a desktop with After Effects).**
   Run `tools/4D4_AE_Export.jsx` (File > Scripts > Run Script File). It writes `<project>.4d4ae.json`.
   Copy that JSON + the footage files to the phone, tap **+** in 4D4 Studio and pick them together.
   Imported: footage layers, trim, scale, rotation, Brightness & Contrast, Hue/Saturation, audio layers.
   Not imported (listed in the report): keyframes (flattened), expressions, opacity, position, speed, text/shape/solid/precomp layers, other effects.
2. **Plugin bake.** A layer using a third-party (non-Adobe) effect is flagged `BAKE` in the report. Render that layer in AE
   with the plugin on, then import the rendered file. This is the only way plugin output reaches the phone.
3. **Raw .aep on the phone (no PC).** Scans the file for footage paths, then lays those files out in order once you pick them.
   Layers, timing, effects and keyframes are NOT read.

Your project is copied to `project.bak.json` before an AE import replaces it.

## What is NOT there
- No blur, glow, glitch or echo. Those need custom GL shaders. Removed instead of faking them.
- No opacity, overlays or multi-layer compositing. V1 is one sequential track.
- A1 audio always starts at 0:00 (no gaps or offsets).
- No true .aep conversion and no .aex loading (see After Effects import above).
- Preview effects apply when you release a slider, not while dragging.

## Build
GitHub: push the folder, run Actions > "Build 4D4 Studio APK", download `4D4-Studio-debug-apk`.
Local: JDK 17, Android SDK 35, `gradle :app:assembleDebug`.

## Smoke test (60 seconds)
1. Import 2 videos + 1 mp3. 2. Press play. 3. Select clip 1, trim, then split at the playhead.
4. Effects > Noir. 5. Project > Export MP4. 6. Open the file from Gallery > Movies/4D4Studio.

## Likely first-build fixes if Gradle complains
- `EditedMediaItemSequence(items)` or `Composition.Builder(list)` deprecated/changed: use `EditedMediaItemSequence.Builder(...)`.
- Mixing image clips with videos that have audio can fail export on Media3 1.5.x. Test with videos only first.
