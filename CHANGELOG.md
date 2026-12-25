# What's new

## Free edition (24 Dec 2026)

- Free to download from the Bebblox Discord.
- Character files use paths inside this folder, so every character rebuilds on any computer.
- Roblox clothing, hair, faces and models are no longer shipped: setup downloads them once with your own free
  Roblox API key (`tools/get_roblox_parts.py`). Sets skip a Roblox model that Roblox no longer shares.
- BigSoundBank sounds left out (their licence doesn't allow passing on the raw files); the engine uses its own synth sounds
  instead. See `assets/sfx/LICENSES.md` to add them back for free.

## December 2026

- **Smooth motion** (`"motion": "smooth"`): calm, film-like character animation instead of snappy springs.
- **Cine camera** (`"camera": "cine"`, looks cine_day / cine_interior / cine_night / cine_rain): wide lens, depth of
  field, haze, 3D grass, travelling shots (crane, arc, glide, truck, rise, skytilt, fly).
- **Real Roblox faces** (`"faces": "roblox"`), punch captions in the upper third or no captions, voice-only audio.
- **Your own recording**: word timing with faster-whisper, and a warning when the recording and the script differ.
- **Giants and growing** (verb `size`), `lift`, `launch`, `touchdown`, `fly`; seated characters stay seated.
- **Camera control**: shot keys `el` (look up/down), `face_y`, `pose_at`, `world_az`, over-the-shoulder.
- **New sets**: football field (+ packed crowd), pool, beach, classroom, gym, castle garden, mazes and more, with
  real CC0 photo textures and realistic water.
- **120+ new props** (worn hats and helmets, megaphone, nets, news helicopter, clocks, ...) and Sketchfab models
  (credits in assets/sketchfab/CREDITS.txt).
- **New characters**: capboy, crush, soldier, soldier2, witch, knight, popstar, princess, prince and more; copy a
  character straight from Roblox Studio.
- **Safer renders**: 2 jobs by default, a crashed shot retries itself, `--segs` to redo single shots.

Full details: `bounce/STORY_PIPELINE.md` section 0f.
