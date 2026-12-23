# Cartoon Host

**Type one sentence. Get your own 3D cartoon character that talks.** A free skill for [Claude Code](https://claude.com/claude-code), from the YouTube channel [**Wick Makes**](https://www.youtube.com/@wickmakes).

![Pekoe, the example character](docs/hello.gif)

This is Pekoe. He's a kettle. He can keep everybody warm, but every time he gets excited, he boils over. He is made of fewer than a hundred lines of code, and he's here to be taken apart.

## What's in the box

- **The shapes**: a small sculpting engine. Shapes melt together like clay.
- **The bones**: one skeleton for any two-legged character. Hands go where you say, feet stay on the floor.
- **The cartoon light**: hard-edged colour shading and ink lines.
- **The faces**: 16 moods that blend into each other.
- **The lip sync**: from any voice recording, or the built-in babble voice.
- **The rules**: 21 mistakes you don't have to make yourself.
- An example scene, and a renderer that gives you an mp4 with captions, wide or vertical.

No image generator, no downloaded models, no sign-up. It all runs on your computer.

## You need

- [Claude Code](https://claude.com/claude-code) (this needs a Claude plan; it's the one thing here that isn't free)
- [Node 22+](https://nodejs.org), Chrome or Edge, and [ffmpeg](https://ffmpeg.org)
- For a real voice: a recording, plus Python with `pip install faster-whisper`. It listens on your computer.

## Install

Mac, Linux or Git Bash:
```bash
git clone https://github.com/ensdomain/cartoon-host-skill ~/.claude/skills/cartoon-host
```
Windows PowerShell:
```powershell
git clone https://github.com/ensdomain/cartoon-host-skill "$HOME\.claude\skills\cartoon-host"
```
Then open Claude Code in an empty folder and say:

> Use the cartoon-host skill. My character can ______, but every time, they lose ______.

## Without Claude

```bash
cd kit && npm install && npm run check
npm run babble -- scripts/hello.txt
npm run preview -- hello
npm run render -- hello
```

## Honest limits

It won't do music, sound effects, realistic people or four-legged animals. The first version of your character won't be good. The fifth will be. Look at the pictures, say no, and let it write the rule down.

Tested on Windows 10 with Edge. It is written for Mac and Linux too, but hasn't been tested there yet: if something breaks, open an issue.

## Licence

**Free to use. Not for sale.**

- Use it, change it, and share it for free, with credit to Wick Makes.
- Don't sell it: not the package, not a changed version, not inside a course, bundle or paid community.
- The characters and videos **you** make with it are yours, and you can earn from them.
- Wick himself is not in here. He's taken. Make yours.

The full text is in [LICENSE](LICENSE).
