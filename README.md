# sunomatic

Makes fresh playlists for work and the gym on [Suno](https://suno.com).

It's a set of agent skills, not an app. An agent such as Claude Code follows the
instructions and does the work through the Suno MCP.

## The mixes

| Mix | Say | Taste playlist | Songs |
|---|---|---|---|
| [High energy](.agents/skills/high-energy-gym-mix/SKILL.md) | make my high energy gym mix | `High Energy Gym` | All genres, all instrumental |
| [Rock](.agents/skills/rock-gym-mix/SKILL.md) | make my rock gym mix | `Rock Gym` | 1960s British-style rock, all with vocals, slower and rough around the edges |
| [Instrumental work](.agents/skills/instrumental-work-mix/SKILL.md) | make my instrumental work mix | `Work Instrumental` | Relaxed instrumentals for focus, alternating gentle grooves and beatless tracks |

Each mix learns only from its taste playlist on Suno and never changes it.

## What you get

Each run makes one private playlist with the date added to the taste playlist's
name, such as `Work Instrumental YYYY-MM-DD`.

- 20 new songs, aimed at 3:30 each, so about 70 minutes
- 16 songs in 8 styles, each a fusion
- 4 songs in 2 wildcard styles you wouldn't expect

Both gym mixes shuffle the styles. In the high energy mix, each fusion combines
two of your songs, such as surf rock with big beat. Every song is fast, no genre
is used twice, and 6 songs in 3 styles feature an instrument that's new to you,
such as hurdy-gurdy.

In the rock mix, each fusion is of a 1960s style with one of your songs.

The instrumental work mix blends pairs of your songs. It alternates gentle
grooves at 60–100 BPM with beatless tracks. Even the wildcards aim for steady
volume and subtle transitions.

## Requirements

- A Suno plan that includes the `v6` model, Max Mode, and advanced controls
- The Suno MCP, signed in to your Suno account
- A Suno playlist of songs you like, named exactly as shown under Taste playlist

## Use

Start an agent session in this repo and ask for a mix by name. Running the same mix
twice in one day won't make a second playlist.

## How it works

1. Reads the songs in the mix's taste playlist to learn what you like.
2. Fuses them into 8 new styles, avoiding repeats from recent mixes. Makes up 2
   wildcard styles.
3. Writes lyrics for the songs with vocals.
4. Generates the songs. Suno returns 2 similar songs per call, and the skill keeps
   both. Nothing is checked by ear.
5. Puts the first song of every call in the first half of the playlist and the
   second song of every call in the second half. Tells you which songs are the wildcards.

Each mix's songs go in a Suno workspace named after its taste playlist.

## Cost

About 200 Suno credits per run, or 240 with both retries. Every call uses Max Mode,
which doubles the cost to 20 per call (measured). A run won't start with under 240
credits.

## Why 3:30

At 6 minutes, most `v6` songs turned garbled after 4 to 5 minutes. The skills
don't listen to songs, so they can't check for it.

## Change it

| To change | Edit |
|---|---|
| What a mix sounds like | Its taste playlist on Suno |
| A mix's sounds to avoid, genres, lyrics, wildcards, BPM, vocals, or names | That mix's `SKILL.md` |
| Steps, number of calls and wildcards, length, model, Max Mode, or minimum credits for all mixes | [mix.md](.agents/mix.md) |
