# Makima Pet for Codex

A tiny chibi desktop pet for Codex, inspired by Makima's calm, elegant, quietly commanding look.

This repository contains the minimal files needed to install the custom pet:

```text
makima-pet/
  pet.json
  spritesheet.webp
```

## Install

Copy the `makima-pet` folder into your Codex pets directory:

```text
%USERPROFILE%\.codex\pets\makima-pet
```

Then restart Codex so it can discover the new pet.

## States

The pet uses the standard Codex pet animation rows:

| Codex state | Visual behavior |
| --- | --- |
| `idle` | calm breathing idle |
| `waving` | happy, restrained greeting |
| `waiting` | calm observation, hands behind back |
| `review` | half-lidded mysterious smile |
| `jumping` | small surprised click reaction |
| `failed` | satisfied click reaction with a tiny red heart/control-ring touch |
| `running` | active working loop |
| `running-right` / `running-left` | desktop movement |

## Notes

This is a fan-made custom Codex pet asset. It is shared as a lightweight pet package only: `pet.json` plus `spritesheet.webp`.

## Preview

![Makima Pet animated preview](assets/preview.gif)
