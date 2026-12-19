# Kinetic typography skill

Make a kinetic typography video with Claude Code, Codex or Cursor. You give your agent a text or a topic. It animates the words and renders an MP4 on your computer.

[<img src="previews/kinetic-type.gif" alt="Kinetic typography skill" width="640">](https://reelstyles.com/style/kinetic-type?utm_source=kinetic-typography-skill)

The clip above was made with this kit. [Watch the full example film with sound](https://reelstyles.com/style/kinetic-type?utm_source=kinetic-typography-skill).

This kit is free, MIT licensed and needs no API key or video model. You can use it in paid work.

## Install

```
npx skills add reelstyles/kinetic-typography-skill
```

This needs Node.js and works with Claude Code, Codex, Cursor, Gemini CLI and other coding agents. Then tell your agent **"set up ReelStyles"**. It checks for Node.js 22+, ffmpeg and Chrome, and asks before it installs anything.

In Claude Code you can also add it as a plugin:

```
/plugin marketplace add reelstyles/kinetic-typography-skill
/plugin install kinetic-typography-skill@kinetic-typography-skill
```

## Make a video

Ask your agent for **"a 20 s kinetic typography video about why small habits win"**. It plans the shots, shows you the plan, draws the scenes in code and renders the film with HyperFrames. The first video takes about 20 minutes, setup included.

## What you get

- Giant letters that slam in, stack up and swap places
- Lit scenes built from type: streets, rooms and a stage
- Slanted wipes and a logo reveal for the end
- Templates for 16:9 and 9:16

Step-by-step guide: [Kinetic typography video with Claude Code](https://reelstyles.com/blog/kinetic-typography-video-claude-code?utm_source=kinetic-typography-skill)

## What it runs and downloads

- The setup script shows each install command and asks first. On Linux without Node it runs nvm's official installer, which ships in `setup/`.
- Rendering runs HyperFrames through npx. HyperFrames downloads its own headless Chrome.
- The film pages load the GSAP animation library from jsDelivr. Free narration uses Kokoro, and its voice model downloads the first time.
- Your topics, scripts and films stay on your computer.

## Licence

MIT, see LICENSE. Open-source parts keep their own licences, see `LICENSES` in the kit.

## More styles

This is one style from [ReelStyles](https://reelstyles.com/?utm_source=kinetic-typography-skill), a library of 161 video styles for coding agents. 10 of them are free in [reelstyles-free](https://github.com/reelstyles/reelstyles-free). The others are paid, from $9.
