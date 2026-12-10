---
name: rock-gym-mix
description: >-
  Makes today's rock gym mix on Suno: 20 new rock songs, all with vocals,
  in a private dated playlist. Spends Suno credits. Use only when the user
  asks for their rock gym mix, or invokes rock-gym-mix. Not for a plain "gym mix"
  or any other kind, such as a high energy gym mix.
---

# Rock Gym Mix

Read `.agents/gym-mix.md` in the sunomatic repo and follow its steps, with
the settings and rules below.

## Settings

Edit these to change this mix. The settings every mix shares are in `.agents/gym-mix.md`.

| Setting | Value |
|---|---|
| Taste playlist (read only) | `Rock Gym` (exact name, not the dated ones) |
| Playlist name | `Rock Gym YYYY-MM-DD` (local date) |
| Workspace | `Rock Gym` |
| Idempotency key | `rock-gym-YYYY-MM-DD-song-N` |
| Vocals | Every song, including wildcards |
| Slow songs | Allowed |

## Genres

Every song is rock: electric guitars, bass, and live drums lead.

- Pair two taste songs in different kinds of rock, such as surf rock and nu metal.
  If a taste song blends rock with something else, use its rock side.
- Use each kind of rock at most twice per mix. If there are too few, use one more
  often, but never repeat a pair.
- Do not repeat a pair from the recent mixes, if there are enough.

## Wildcards

Blend rock with something the user would not expect, such as Balkan brass. Be
creative:

- Guitars and live drums still drive it. The other half must be a style that is not
  in the taste playlist. Make the two wildcards very different from each other.
- Do not repeat a wildcard from the recent mixes.
- They have vocals too. Slow songs are fine.

## Avoid list

Sounds to keep out of every song, sent to Suno as the negative style. Wildcards
only avoid the first three. Edit freely, one per line.

- long intro
- long breakdown
- fade-out
- ambient
- lo-fi
- trap
- dubstep
- EDM
- techno
- house
- synth-pop
- drum machine
