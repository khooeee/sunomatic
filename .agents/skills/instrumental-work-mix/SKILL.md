---
name: instrumental-work-mix
description: >-
  Makes today's private Suno playlist of 20 relaxed instrumentals for focused
  work, alternating gentle grooves and beatless music. Spends Suno credits.
  Use when the user asks to "make my instrumental work mix" or invokes
  instrumental-work-mix. Skip a plain "work mix", mixes with lyrics and gym mixes.
---

# Instrumental Work Mix

Read `.agents/mix.md` in the sunomatic repo and follow its steps with the
settings and rules below.

## Settings

| Setting | Value |
|---|---|
| Taste playlist (read only) | `Work Instrumental` (exact name, never the dated ones) |
| Playlist name | `Work Instrumental YYYY-MM-DD` (local date) |
| Workspace | `Work Instrumental` |
| Idempotency key | `work-instrumental-YYYY-MM-DD-song-N` |
| Vocals | None. Set `instrumental: true` for every call, including wildcards |
| Slow songs | Allowed throughout |

## Sound and order

Keep the music warm, calm and easy to work to. Use these rules for every style,
including wildcards, in place of the usual tempo, drums and energy peaks.

- **Odd calls, gentle grooves.** Choose an exact tempo from 60–100 BPM. Use
  light percussion, a soft bass pulse and a simple repeating figure.
- **Even calls, beatless.** Write "beatless" and omit BPM. Let sustained tones,
  slow chord changes and space between phrases carry the track. Leave out drums,
  percussion and any regular pulse.

Settle into the sound gently. Vary one detail at a time, such as bringing in a
second texture halfway through while the first recedes. Keep the volume steady
and let the ending resolve quietly.

Shuffle within each group, then alternate the calls starting with a groove.
Keep this order for both halves of the playlist. On a resumed run, count today's
existing calls toward each group and fill only the missing slots.

## Genres

Make four fusions for each group. Pair two songs from `Work Instrumental` that
complement each other. For grooves, borrow the rhythm from one and the textures
from the other. For beatless tracks, combine the harmony or atmosphere of one
with the instruments of the other. Vary the pairings across the mix.

## Wildcards

Add one gentle groove and one beatless style outside the taste playlist. Make
them distinct from each other and recent wildcards. Surprise the listener with
an unfamiliar instrument or combination of sounds while keeping the same calm
energy.

## Avoid list

Apply the full list to every song, including wildcards. For beatless calls,
also add `drums, percussion, rhythmic pulse` to `negative_style`.

- vocals
- singing
- spoken word
- rap
- choir
- vocal samples
- aggressive drums
- dramatic builds
- drops
- sudden volume changes
- flashy solos
