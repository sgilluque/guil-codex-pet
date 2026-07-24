# Guil Codex Pet

A custom animated pet for Codex: a playful red digital dinosaur with clean sticker-style artwork.

![Animation contact sheet](preview/contact-sheet.png)

## Pet package

- Codex sprite contract: v2
- Atlas size: `1536 × 2288`
- Cell size: `192 × 208`
- Nine standard animation states
- Sixteen clockwise look directions
- Transparent WebP spritesheet

## Install

Copy `pet.json` and `spritesheet.webp` into the pet directory:

```bash
mkdir -p ~/.codex/pets/guilmon
cp pet.json spritesheet.webp ~/.codex/pets/guilmon/
```

Restart or reload Codex if the pet does not appear immediately.

## Files

- `pet.json` — Codex pet manifest
- `spritesheet.webp` — complete v2 animation atlas
- `preview/contact-sheet.png` — all animation rows
- `preview/look-directions.png` — neutral pose and 16 look directions
- `qa/` — validation and visual-review summaries

## Validation

The packaged atlas passed:

- v2 structure and dimension validation
- transparent-background and chroma-despill validation
- standard animation-state review
- cardinal and intermediate direction review
- three-reviewer blind direction checks
- adjacent direction continuity review
