# Bartholomew

Bartholomew is a Codex pet: a small warm-beige plush teddy companion with curly fur, shiny dark eyes, and gentle task-state animations.

## Preview

![Bartholomew contact sheet](contact-sheet.png)

| Idle | Running right | Running left |
| --- | --- | --- |
| ![Idle animation](previews/idle.gif) | ![Running right animation](previews/running-right.gif) | ![Running left animation](previews/running-left.gif) |

| Waving | Jumping | Failed |
| --- | --- | --- |
| ![Waving animation](previews/waving.gif) | ![Jumping animation](previews/jumping.gif) | ![Failed animation](previews/failed.gif) |

| Waiting | Running | Review |
| --- | --- | --- |
| ![Waiting animation](previews/waiting.gif) | ![Running animation](previews/running.gif) | ![Review animation](previews/review.gif) |

## Install

Copy this folder into your Codex pets directory:

```sh
mkdir -p ~/.codex/pets
cp -R pets/bartholomew ~/.codex/pets/bartholomew
```

The package includes:

- `pet.json`
- `spritesheet.webp`
- `contact-sheet.png`
- `previews/*.gif`

`contact-sheet.png` and `previews/*.gif` are only for review; Codex uses `pet.json` and `spritesheet.webp`.
