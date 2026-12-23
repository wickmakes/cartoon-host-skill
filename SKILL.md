---
name: cartoon-host
description: Build an original 3D cartoon character entirely in code (sculpted shape, bones, cel-shaded light with ink lines, moods, lip sync) and film it talking, from one sentence to a finished mp4. Use when someone wants their own cartoon host, mascot or animated character, a talking character for YouTube, Shorts, TikTok or Reels, an animated scene made with code, or says "make my character".
---

# Cartoon Host

One sentence in, a talking cartoon character out. Everything is drawn by code: no image generator, no
downloaded models, no paid service. The person needs Claude Code, Node, Chrome or Edge, and ffmpeg.
A voice is optional; the kit has a made-up babble voice to direct with.

Paths: `SKILL` is the folder this file is in.

## 0. Set up a project

Work in the person's own folder, never inside the skill:

```bash
cp -r "SKILL/kit" ./my-character && cd my-character
npm install
npm run check        # says what is missing and the command that installs it
npm test             # 12 checks, no browser needed
npm run babble -- scripts/hello.txt && npm run still -- hello
```

Look at `out/hello_sheet.jpg`. A teal kettle in a kitchen means everything works. Tell the person what
`check` says is missing and let them agree before you install anything on their computer.

## 1. The spark (ask, then wait)

Ask for one sentence, in this form:

> **My character can ______, but every time, they lose ______.**

The first half is what they do on screen. The second half gives them a face to pull. Then offer three
different takes on it, each with: the shape you'd know from its shadow, two or three colours, the one thing
only this character can do on screen, and what they are afraid of. The person picks. Don't build before that.

It must be theirs. No existing characters, no "like [famous character]", and not Pekoe with a new colour.

## 2. The shape, the bones, the light, the face

Read `SKILL/references/character.md` and `kit/characters/pekoe.js`, then write
`characters/<name>.js` and add it to `characters/index.js`. Then:

```bash
npm run sheet -- <name>    # out/<name>_turn.jpg, _faces.jpg, _poses.jpg
```

**Open all three pictures and look at them.** Go through the list at the end of `character.md`, fix what
is wrong, and draw them again until nothing on the list is wrong. Then show the person, and ask for their first "no".

## 3. The script and the voice

`scripts/<scene>.txt`: a blank line between lines, one thought per line. `pekoe: Hi` names the speaker when there
are several. Write how people talk. Every line should change what the character feels.

| Voice | Command | Good for |
|---|---|---|
| Babble (built in) | `npm run babble -- scripts/x.txt --pitch 300` | trying a scene in a minute; `(pause 1.2)` adds silence |
| Their own, recorded or from any voice tool | put it in `voice/`, then `npm run words -- voice/x.mp3 scripts/x.txt` | the real film; needs `pip install faster-whisper` |

Both write `voice/x.json`: when every word starts and ends. The lip sync and all timing come from it, so
hang everything on words, never on typed seconds. A voice that belongs to someone else needs
that person's permission.

## 4. The scene

Copy the structure of `scenes/hello.js`. Before you write any code, make this table for every line and show it:

| Line | What they feel | Face | Pose | Camera |
|---|---|---|---|---|

- `build({ scene, sun, light, toon, box, ball, tube, spin, sky, add, ink, THREE })` makes the world and returns
  `{ cast: { name: character }, update(u, state) }`. `update` is for props that move.
- `direct({ line, lineEnd, word, length })` returns `{ shots, acts, start }`.
  - shot: `{ at, from, look, fov, to: { from, look }, take, shake }`. The camera glides from the first view to `to`.
  - act: `{ at, pose, face, ease }`, plus `move: [x, y, z]` (walks there; `take` = seconds), `turn` (radians), and
    any number the character understands (`heat: 1` for Pekoe).
  - start: `{ name: { at: [x, y, z], turn } }`, where each one stands at the beginning.
- `line(2)` is when line 2 starts, `word('boil')` when that word is said, `word('the', 3)` its third time.
- Poses: `engine/poses.js`. Moods: `engine/face.js`. Both take changes: `['explain', { head: [0, 0.3, 0] }]`,
  `{ mood: 'happy', look: [0.5, 0] }`.

```bash
npm run still -- <scene>              # 12 moments on one sheet
npm run still -- <scene> 3.2 3.4 3.6  # look closely at a moment
npm run preview -- <scene>            # the person can watch it with sound and scrub
```

Look at the sheet against the table: does every face match its line? Read `SKILL/references/rules.md` and check
each rule. Fix, look again.

## 5. The film

```bash
npm run render -- <scene>                     # out/<scene>.mp4 + captions out/<scene>.srt
npm run render -- <scene> --size 1080x1920    # Shorts, TikTok, Reels
```

Render time depends on the computer: a 17-second scene took 81 seconds on an old built-in graphics chip. Long videos:
one scene per file, then join them with ffmpeg. Watch the result (pull stills from the mp4) before you say it is finished.

## 6. Keep the noes

Every time the person says no, fix it **and** write one line in `RULES.md` in their project: what was wrong, what to do
from now on. Read that file before each new scene. After ten noes the character starts to feel like theirs. That
file is the most valuable thing in the project.

## What this does not do

No music or sound effects, no crowds of detailed characters, no realistic people. Two-legged characters only: a cat or a
snake needs its own skeleton. Say so early if the idea needs one of these.
