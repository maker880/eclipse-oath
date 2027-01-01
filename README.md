# Eclipse Oath — 女骑士AI冒险

An AI interactive game about a female knight and a divine sword that absorbs lightning.

> Status: in active development (January 2027). A WeChat mini-program version,
> 「女骑士AI冒险」, has been set up and its basic profile is under platform
> review; it is not published yet. A game-jam build is in preparation for the
> Tripo Tripothon S1.5 Game Jam submission window (Jan 1–31, 2027, UTC+8).

## The idea

Blue-white lightning strikes the knight's golden divine sword. The sword takes
in divine power — and takes her memories with it. Every surge flips the
cathedral between past and present, so the player fights, explores, and pieces
her story back together across two versions of the same place.

Core loop being built:

- **Lightning as a resource and a cost** — charge the sword for power, lose a
  memory fragment each time, and decide which memories are worth keeping.
- **Past / present cathedral** — the same space in two eras; actions in one
  change what is reachable in the other.
- **AI-driven encounters** — dialogue and scene variation generated at runtime,
  so replays do not repeat the same exchange.

## What exists so far

- A 30-second cinematic concept video: lightning strikes the sword, divine
  power floods in, and the knight collapses to one knee, propped on her sword,
  asleep. This set the character, armor, and sword design used everywhere else.
- Character and key-art assets derived from that design, including the
  mini-program avatar.
- A registered Tripo Tripothon S1.5 Game Jam entry ("Eclipse Oath") with
  25,000 Studio Credits granted for 3D asset production — knight, boss,
  swords, cathedral, enemies.
- A WeChat mini-program shell (「女骑士AI冒险」) with AI features and
  developer mode enabled, backed by a Tencent CloudBase environment for
  cloud functions and AI inference.

## Tech

- WeChat Mini Program + Tencent CloudBase (cloud environment, AI inference)
- Tripo Studio for 3D characters, props, and environments
- AI image/video generation for concept art and cinematics
- Runtime LLM calls for interactive dialogue and scene variation

## January 2027 plan

1. Finish the mini-program profile review and service category.
2. Produce the core 3D asset set in Tripo Studio.
3. Build a playable vertical slice: one cathedral hall, past/present flip,
   one boss encounter.
4. Submit the game-jam build before Jan 31, 2027.

---

*Built by Suzuki (maker880), an independent builder/creator working on
AI-native games.*
