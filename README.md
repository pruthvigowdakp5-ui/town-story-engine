# Town Story Engine

Make **"In this town..."** story videos: the vertical Roblox-style Shorts where a weird rule runs a whole town.
Blocky characters in real Roblox clothing, bouncy animation, a narrator, one-word captions, fast cuts. You
describe the idea; **Claude writes it, stages it, voices it and renders it** on your own computer.

![The 33 characters that come with it](assets/cast_lineup.jpg)

**Cost:** everything is free except Claude. You need a **Claude Pro plan** (or higher) to use Claude Code, and a free
**Roblox account** (for a free API key that downloads the characters' Roblox clothes once). Voices,
music, Blender and all the tools are free.

---

## Start here (about 45 minutes, mostly waiting, no coding)

New to all of this? **[TUTORIAL.md](TUTORIAL.md)** walks through every click, with what you'll see at each step.

### 1. Get Claude

1. Get a Claude plan at **https://claude.ai** (Pro or higher includes Claude Code).
2. Install the **Claude desktop app**: **https://claude.ai/download**, and sign in.

### 2. Get this folder

1. Join the Bebblox Discord, open **#announcements**, and download the ZIP from the free skill post.
2. Open your Downloads, right-click the ZIP, click **Extract All**, and put it somewhere easy, like your Desktop.

### 3. Open it in Claude

1. In the Claude app, click **Code** (top left).
2. Choose this folder (the one with `README.md` in it) as your project folder.
3. Type: **`set me up`** and press Enter.

Claude checks your computer and installs what's missing: Python packages, FFmpeg (glues picture and sound
together) and **Blender** (the free 3D program that draws the video). It explains each step and tells you if you
need to click anything. It helps you make a free **Roblox API key** and downloads the characters' Roblox clothes,
hair and faces with it (once, about 10-30 minutes). Then it makes a short **test video** so you know it all works.

### 4. Make videos

Just talk to Claude:

- *"Make a video: in this town, every time you lie, your nose grows."*
- *"Give me 3 video ideas."*
- *"Here's my script: ..."* (it uses your words exactly)
- *"Make a new character: a gym coach with a beard."*

Your finished video appears at `bounce/clips/<name>/out.mp4` (1080x1920, ready for Shorts / TikTok / Reels).

---

## Free vs paid options

| part | free option (default) | other options |
|---|---|---|
| the brain (script, staging) | (needs Claude Pro) | Claude API key also works in Claude Code |
| voice | **Microsoft voices** via edge-tts: free, no account | **Kokoro**: free, offline, runs on your PC · **ElevenLabs**: best quality, free plan ~10 min/month, then paid |
| music | a soft background bed is made for you | drop any instrumental in `audio/music.mp3` (free: YouTube Audio Library, pixabay.com/music) |
| drawing the video | **Blender** (free) | |
| characters | 33 included (downloaded once with your free Roblox key); mix and match into new ones | any Roblox item with a free Roblox API key ([CHARACTERS.md](CHARACTERS.md)) |

Change the voice in `settings.json` (Claude can do it for you: *"use a girl's voice"*, *"switch to Kokoro"*).
Keys you add (ElevenLabs, Roblox) go in `keys.env`, which never leaves your computer.

**This project never asks for your Roblox password or browser cookie.** If any tool asks for your `.ROBLOSECURITY`
cookie, don't give it: that's how accounts get stolen.

## What your computer needs

- Windows 10/11 or a Mac (Linux works too). Tested on Windows 11.
- About 3 GB free space (Blender + this folder + renders).
- Any normal computer works; a graphics card makes rendering faster. A 60-second video takes roughly 5-30 minutes
  to render in full quality, depending on the computer.
- Internet for the free voice (or use the offline Kokoro voice).

## For the curious: doing it by hand

Claude runs these for you, but you can too:

```
python setup_check.py --fix                         install / check everything
python make_video.py demo                           test video -> bounce/clips/demo/out.mp4
python make_video.py new my_video --text "In this town, ..."
# write bounce/clips/my_video/plan.json  (format: top of bounce/tools/plan_story.py; example: examples/demo)
python make_video.py voice my_video --target 30     narration + word timings
python make_video.py check my_video                 fix every problem it lists
python make_video.py preview my_video               quick look
python make_video.py final my_video                 full quality
```

How it works: `plan.json` says, for each sentence, where it happens, who stands where and what they do on which
word. The engine animates it with spring physics, picks camera shots, adds extras, footsteps and effects, and
Blender renders it. Details: [bounce/STORY_PIPELINE.md](bounce/STORY_PIPELINE.md).

## Problems?

Tell Claude what happened (*"it says Blender was not found"*). The `setup` skill knows the usual fixes. Or run
`python setup_check.py` and read the `[MISSING]` lines.

## About this edition

This is an upgraded edition of the open-source Town Story Engine (MIT licence, kept in [LICENSE](LICENSE)). It adds
the cine camera, smooth motion, real Roblox faces, punch captions, timing to your own voice recording, new sets,
props and characters, and updated Claude skills. What changed is listed in [CHANGELOG.md](CHANGELOG.md).

## Help

Stuck? Ask in **#help** on the Bebblox Discord. Made a Short? Post it in **#share-your-builds**.

## License

The code and docs are MIT licensed (see [LICENSE](LICENSE)): use them, change them, make money with your videos.
Sound effects from BigSoundBank are not included in this edition (see `assets/sfx/LICENSES.md`). Models from
Sketchfab are CC BY: credit them in your video description (see `assets/sketchfab/CREDITS.txt`).
Included third-party assets keep their own terms: Roblox avatar items, faces and models belong to Roblox and
their creators, so they are NOT included: setup downloads them to your own computer with your own Roblox API key
(`tools/get_roblox_parts.py`), under Roblox's terms; sound effects are from Kenney
(CC0), see `assets/sfx/LICENSES.md`; ground textures are
ambientCG (CC0); fonts Fredoka and Montserrat are SIL Open Font License. Not affiliated with Roblox.
