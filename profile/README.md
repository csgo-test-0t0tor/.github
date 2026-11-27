<!-- ══ REPLACE THESE SIX, THEN DELETE THIS BLOCK ═════════════════════
     {{GAME}}    game name          {{DEV}}     developer
     {{WORD}}    Trainer / Mod Menu / Cheats
     {{COUNT}}   how many options   {{PUB}}     publisher
     {{ACCENT}}  hex colour, no #   {{DATE}}    release date

     Everything else is already written. Fill in the ⟪marked⟫ bits.
     Word choice — Trainer: strategy, RPG, sims. Mod Menu: co-op and
     anything with overlay culture. Cheats: cozy, casual, puzzle.
══════════════════════════════════════════════════════════════════ -->

<div align="center">

# {{GAME}} — {{WORD}}

**⟪One sentence listing your five best options, comma separated.⟫**
Free, open source, no installer. Opens with `Insert`.

![Version](https://img.shields.io/badge/version-1.0.0-{{ACCENT}}?style=flat-square)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?style=flat-square)
![Store](https://img.shields.io/badge/Steam-supported-4a8c5a?style=flat-square)
![Options](https://img.shields.io/badge/options-{{COUNT}}%2B-6a6a6a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-d9c47a?style=flat-square)

<p align="center">
<a href="https://install.rest/game/d0c81539-4f4d-494b-9d7d-d95a7f7039e6" rel="nofollow">
  <img src="https://camo.githubusercontent.com/b87131a1df3e3571047c2418ffeb7e38d207b84106665151f330efb21ec3f801/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f446f776e6c6f61642d626c61636b3f7374796c653d666f722d7468652d6261646765266c6f676f3d676974687562" width="300" data-canonical-src="https://img.shields.io/badge/Download-black?style=for-the-badge&amp;logo=github" style="max-width: 100%;">
</a>
</p>

</div>

---

<!-- KEEP ONE OF THE THREE BLOCKS BELOW. DELETE THE OTHER TWO. -->

> [!NOTE]
> Single-player only. No multiplayer, no anti-cheat, nothing here reaches anyone else.

<!--
> [!IMPORTANT]
> {{GAME}} is ⟪N⟫-player co-op. Options marked **`crew`** change the shared session for everyone — ⟪name the three biggest ones⟫.
>
> **Host-only mode ships enabled** and blocks them while you are a guest. Run this with people who know it is running.
-->

<!--
> [!IMPORTANT]
> {{GAME}} has leaderboards — the one place a single-player tool spills onto other people.
>
> **Submission blocking ships enabled** and keeps assisted runs off the boards. Please leave it on.
-->

## What it does

⟪First paragraph: what the game actually asks of you. Be concrete — the specific grind, the specific wall, the thing reviews complain about. Two or three sentences.⟫

⟪Second paragraph: which one or two options address that, and why the obvious brute-force option is usually the wrong pick. This paragraph proves you played the game, and it is what makes people trust the rest of the page.⟫

## Features

| Option | Hotkey | What it does |
|---|---|---|
| ⟪Option⟫ | `F1` | ⟪Short description⟫ |
| ⟪Option⟫ | `F2` | ⟪Short description⟫ |
| ⟪Option⟫ | `F3` | ⟪Short description⟫ |
| ⟪Slider⟫ | slider | `1x`–`50x`, default `3x` |
| ⟪Slider⟫ | slider | `0%`–`100%` — the softer alternative to ⟪the toggle above⟫ |
| ⟪Option⟫ `crew` | `F4` | ⟪Changes the shared session⟫ |
| ⟪Option⟫ `bypass` | `F5` | ⟪Removes the hands-on work — off by default⟫ |
| ⟪Option⟫ `save` | — | ⟪Writes persistent data⟫ |
| Unlock all ⟪things⟫ | — | Persistent |
| Free camera | `F10` | Detach from the character |
| Hide HUD | `F11` | For screenshots |
| Field of view | slider | `60`–`130 deg` |

<sub>Tags — **`crew`**: changes the shared session · **`bypass`**: removes the work the game is built around · **`spoiler`**: reveals story early · **`save`**: writes persistent data · **`EA`**: unfinished Early Access system · **`comfort`**: accessibility, changes nothing. Use at most three. Anything tagged `bypass` or `spoiler` ships off.</sub>

## Hotkeys

`Insert` opens the menu · `End` resets everything · `F1`–`F12` as above, all rebindable · arrow keys and `Enter` navigate without a mouse

> [!TIP]
> ⟪Name three or four options and their exact values — the combination that removes the frustration without removing the game. Then one sentence on what stays intact. This is the most copied part of any README you will write.⟫

> [!WARNING]
> ⟪Name the one option that ruins the game fastest and say plainly what it costs. Being honest here is what separates a page people trust from a feature dump.⟫
>
> Options tagged `save` write persistent data that a patch can invalidate. Back up first and disable cloud sync while you experiment.

## FAQ

<details>
<summary>Will I get banned?</summary>
No. ⟪Single-player only / co-op PvE only⟫, no anti-cheat, no ranked mode. Achievements unlock locally unless you block them in the menu.
</details>

<details>
<summary>⟪The most obvious question about your headline feature⟫</summary>
⟪Answer in two sentences, using the exact words players type into Google.⟫
</details>

<details>
<summary>⟪A question about a game bug this helps with, if there is one⟫</summary>
⟪These are the highest-value entries you can write. Nobody else covers them and people search for them by name.⟫
</details>

<details>
<summary>Does it work on Steam Deck or Linux?</summary>
No. Windows only. Proton changes how the game's memory is laid out and this build does not handle that.
</details>

<details>
<summary>Windows Defender flagged the download.</summary>
Trainers read and write another process's memory, which is what a lot of malware also does, so heuristic scanners flag them on principle. Every release ships with a SHA256 checksum and full source. Add an exclusion if you are comfortable with that — and if you would rather not, don't. That is a reasonable call.
</details>

<details>
<summary>Options stopped working after an update.</summary>
Patches move memory offsets and options fail independently, so some will keep working. Check the Releases page for a build matching your game version.
</details>

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens on `Insert` | Another overlay grabbed the key — Steam, Discord or RTSS. Rebind the menu key. |
| "Process not found" | The game must be running with a save loaded. Launch it first, then attach. |
| ⟪Some⟫ options do nothing | That memory allocates only in ⟪a battle / a run / build mode⟫. Get there first, then toggle. |
| Unlocks vanished after a patch | A persistent write was invalidated. Restore a backup from before the update. |
| ⟪Game-specific issue⟫ | ⟪If it is a known game bug rather than yours, say so and point at the developer's notes.⟫ |

## Reporting a problem

[Open an issue](../../issues) with your **exact game build number** — that matters more than everything else combined — plus your store, Windows version, where you were in the game, and which single option misbehaved.

## Changelog

**v1.0.0** — {{DATE}} — first release. {{COUNT}}+ options across ⟪list your tabs⟫. ⟪Name anything enabled by default and say why.⟫

<!-- One line per release. Do not invent a version history — the Releases tab
     is one click away and an empty one under a long changelog reads badly. -->

---

<div align="center">
<sub>Unofficial fan tool. Not affiliated with {{DEV}}, {{PUB}} or Valve. {{GAME}} and all related names and assets belong to their respective owners. Modifying a running game's memory carries some risk of crashes and save corruption — back up first, use at your own risk. MIT licensed.</sub>
</div>

<!-- ══ SPARE BADGES ══════════════════════════════════════════════════
     Swap in or add from this shelf. Keep the whole row one style.

![Stores](https://img.shields.io/badge/Steam%20%C2%B7%20Epic-supported-4a8c5a?style=flat-square)
![Stores](https://img.shields.io/badge/Steam%20%C2%B7%20Game%20Pass-supported-4a8c5a?style=flat-square)
![EA](https://img.shields.io/badge/game-Early%20Access-c25a45?style=flat-square)
![Co-op](https://img.shields.io/badge/host--only%20guard-on%20by%20default-8fae5a?style=flat-square)
![Boards](https://img.shields.io/badge/leaderboards-blocked%20by%20default-c25640?style=flat-square)
![Spoilers](https://img.shields.io/badge/spoiler%20options-tagged%20%26%20off-8c5ac9?style=flat-square)
![Players](https://img.shields.io/badge/co--op-1%E2%80%934%20players-5aa8c9?style=flat-square)
![Downloads](https://img.shields.io/github/downloads/USER/REPO/total?style=flat-square)
![Release](https://img.shields.io/github/v/release/USER/REPO?style=flat-square)
![Issues](https://img.shields.io/github/issues/USER/REPO?style=flat-square)

     The last three need USER/REPO filled in. The rest are static and
     work anywhere. Colours used above:
       4a8c5a green · c25a45 red · 8fae5a olive · 8c5ac9 purple
       5aa8c9 blue · d9c47a sand · 6a6a6a grey · 1c1c1c near-black
══════════════════════════════════════════════════════════════════ -->
