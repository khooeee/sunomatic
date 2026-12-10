---
name: rock-gym-mix
description: >-
  Makes today's rock gym mix on Suno: 20 new songs in the style of 1960s British
  rock, all with vocals, in a private dated playlist. Spends Suno credits. Use only
  when the user asks for their rock gym mix, or invokes rock-gym-mix. Not for a
  plain "gym mix" or any other kind, such as a high energy gym mix.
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
| BPM | 75–115 |

## Sound

Every song sounds like a 1960s British rock band. The references are the Beatles
and the Rolling Stones. Never write their names in a style, title, or lyrics, and
never copy a melody or a line.

- Guitars, bass, and live drums lead, with the singers harmonizing.
- It must not sound too perfect. The band plays live in one room, onto old tape:
  loose timing, rough harmonies, a voice that cracks, amp hum. Say this in every
  style, in place of the usual description of the mix.
- Keep it simple: verses, a chorus, a middle eight, and a short guitar solo. Skip
  the two big peaks and the key changes.

## Genres

Build each fused call from one style below and one taste song, instead of from two
taste songs.

- Take the groove, instruments, and sound from the style. Take only a mood or a way
  of singing from the taste song. Skip taste songs that do not fit the era.
- Use each style at most once per mix.
- Do not repeat a pair from the recent mixes, if there are enough.

Styles:

- Jangle pop: chiming 12-string guitar, close three-part harmonies
- Blues rock: gritty open-tuned riff, maracas, swaggering drawl
- Folk rock: strummed acoustic guitar, harmonica
- Baroque pop: piano, string quartet, wistful melody
- Psychedelic rock: sitar, backwards guitar, swirling voices
- Rhythm and blues: Hammond organ, horns, tambourine
- Country rock: slide guitar, barroom piano
- Garage rock: fuzz guitar, cheap organ, snotty vocals
- Heavy late-60s rock: thick fuzz riff, slow stomping drums
- Piano ballad: gospel chords, a singalong ending

## Lyrics

Mainstream, like a hit on the radio. Do not learn from the taste songs' lyrics.

- Write about love, heartbreak, longing, freedom, the open road, summer, a night
  out, friends, or growing up.
- Use plain words, short lines, and a simple hook that repeats, usually the title.
  100–200 words is enough.
- Be sincere, not clever. No technology, gadgets, office life, jokes, or spoken asides.

## Wildcards

Blend 1960s rock with another sound from the 1960s that is not listed above, such as
ska or bossa nova.

- The Sound and Lyrics sections and the BPM setting apply to wildcards too.
- Make the two very different from each other.
- Do not repeat a wildcard from the recent mixes.

## Avoid list

Sounds to keep out of every song, wildcards included, sent to Suno as the negative
style. Edit freely, one per line.

- long intro
- long breakdown
- fade-out
- glossy production
- modern pop
- autotune
- synthesizer
- drum machine
- heavy metal
- screaming
- rap
- EDM
- techno
- house
- trap
- dubstep
- synth-pop
- ambient
