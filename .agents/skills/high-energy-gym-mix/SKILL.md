---
name: high-energy-gym-mix
description: >-
  Makes today's high energy gym mix on Suno: 20 new instrumental songs in mixed
  genres, in a private dated playlist. Spends Suno credits. Use only when the user
  asks for their high energy gym mix, or invokes high-energy-gym-mix. Not for a
  plain "gym mix" or any other kind, such as a rock gym mix.
---

# High Energy Gym Mix

Read `.agents/gym-mix.md` in the sunomatic repo and follow its steps, with
the settings and rules below.

## Settings

Edit these to change this mix. The settings every mix shares are in `.agents/gym-mix.md`.

| Setting | Value |
|---|---|
| Taste playlist (read only) | `High Energy Gym` (exact name, not the dated ones) |
| Playlist name | `High Energy Gym YYYY-MM-DD` (local date). Older ones are named `Gym YYYY-MM-DD` |
| Workspace | `High Energy Gym` |
| Idempotency key | `high-energy-gym-YYYY-MM-DD-song-N` |
| Vocals | None. Every song is instrumental |
| Slow songs | Not allowed |
| New instrument | 3 of the 8 fused calls |

## Genres

- Pair two taste songs in different genres, such as surf rock and big beat.
- Use each genre at most once per mix. Close cousins count as the same genre. If
  there are too few, reuse a genre, but never a pair.
- Use at least three genres that were not in the last mix, if there are enough.

Give some fused calls a new instrument, as many as Settings says (both songs from
each such call share it):

- Pick a real instrument the user has likely never heard in their music, such as
  hurdy-gurdy, duduk, or cimbalom. It must not appear in any taste song's style
  or in the recent mixes, and each song gets a different one.
- Make it one of the lead sounds and give it a featured part, such as the main
  hook or the halfway change, so it is clearly heard.

## Wildcards

Songs the user would not expect. Be creative:

- Pick a genre or an unusual blend that is not in the taste playlist, and not a
  close cousin of anything in it. Make the two very different from each other.
- Do not repeat a wildcard from the recent mixes.
- They must have no vocals and enough energy for a workout. Nothing else about the
  sound is fixed.

## Avoid list

Sounds to keep out of every song, sent to Suno as the negative style. Wildcards
only avoid the vocal ones: the first five. Edit freely, one per line.

- vocals
- singing
- rap
- spoken word
- choir
- slow ballad
- acoustic folk
- ambient
- lo-fi
- trap
- dubstep
- long intro
- long breakdown
- fade-out
