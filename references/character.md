# Building a character

One file, five parts, in this order. `kit/characters/pekoe.js` is the worked example.

## 1. Bones

`makeRig({ ... })` takes joint positions in metres. The character stands in a T: feet on y = 0, facing +z, arms straight
out along x. Give the left side only (+x is *their* left); the right is mirrored.

| Joint | Notes |
|---|---|
| `hips, chest, neck, head, top` | up the middle; `top` = top of the head |
| `shoulder, elbow, wrist` | the same height, in a straight line |
| `fingers: [[base, tip], ...]`, `thumb: [base, tip]` | 3 fingers + thumb reads as a cartoon hand |
| `hip, knee, ankle, toe` | put the knee a few millimetres forward so it knows which way to bend |

Proportion decides age and charm. Head about a third of the height or more = cute. Long legs and a small head = grown up.

## 2. Shapes

A shape is a function: point in, distance to the surface out, negative inside.

- `stick(x,y,z, a, b, ra, rb)` limbs, fingers, horns, tails. `ellipsoid`, `sphere`, `block` for bodies.
- `smin(a, b, k)` melts two shapes together; `smax(a, b, k)` keeps only where both are; `smax(a, -b, k)` cuts b out of a.
  `k` is the softness: 0.05 for a shoulder, 0.01 for a sharp edge.
- **Clothes are the body plus thickness**: `smax(Math.abs(body(x,y,z)) - 0.01, region, 0.006)` is a shell that fits exactly.
- For symmetry, use `Math.abs(x)`.
- `mesh(shape, min, max, step)` makes it real. Step 0.01 for a head, 0.007 for clothes, 0.004 for hands. The box must hold
  the whole shape or it stops with an error.

Then join it to the bones:
- `rig.skin(mesh, material, [bones])` soft things: sleeves, trousers. Name only the bones that should pull on it.
- `rig.skinPair(mesh, material, ['Fore'])` both sides from the left mesh.
- `rig.attach(mesh, material, 'Head')` hard things: hats, badges, the head itself.
- The last number of each is the ink line in pixels: about 3 for the outside shape, 1.6 to 2 for details, 0 for none.

## 3. Colour and light

`toon(colour, shadeTint)`. The shade is the colour *multiplied by* the tint, so the tint should be a purple, blue or wine, never
grey. That one choice is most of the difference between "cartoon" and "cheap 3D". Three main colours, one small bright
accent. The head must stand out from both the clothes and the world behind it.

Changing colour during a scene: go through a light tone, not straight across, or the middle turns grey (see Pekoe's heat).

## 4. Face

`printFace(headMesh, { center, size, style })` prints the drawing on the front of the head. `center` and `size` are in metres inside the
head's own space (y minus the `head` joint). Change the look with `style`: every key is in `FACE_STYLE` in `engine/face.js`.
Give each character their own eye size, spacing, iris and brow colour. For a very different eye, edit the drawing itself.

## 5. The one thing only they can do

A number from 0 to 1 that arrives in `update(u, { heat })` and changes something you can see: steam, glow, melting, growing.
It comes from the second half of the sentence. Write it as a function of `u`, never as "add a bit each frame", or
frames stop being repeatable. For randomness use `hash(n)`, never `Math.random()`.

## Look at the sheets and check

- [ ] Fill it in black in your mind: would you still know who it is?
- [ ] No gaps: head to neck, hand to sleeve, trouser to boot. Check side and back too.
- [ ] Nothing pokes through anything in any pose. Look at `cheer`, `think` and `heart`.
- [ ] The open mouth (`joy`, `mouth A`) stays on the face and is not cut off.
- [ ] `scared`, `worried` and `sad` do not look the same, and none of them smiles.
- [ ] Hands reach where they should for these proportions: chin in `think`, chest in `heart`. Adjust poses if not.
- [ ] Shade is a colour, not mud.
- [ ] It does not look like Pekoe or like anybody else's character.
