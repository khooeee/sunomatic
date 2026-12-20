# Mix steps

Every mix skill follows these steps. The skill's own `SKILL.md` gives that
mix's settings, genres, wildcards, and Avoid list. Where it differs from these
steps, the skill wins.

Make one private Suno playlist for today using the Suno MCP tools.

Running a mix approves **10 `audio-create` calls** (2 songs each) and up to
**2 retries** for failed calls, all in Max Mode. Anything beyond that needs the
user. If nobody is there to ask, stop and report.

Suno returns 2 similar songs per call. Both go in the playlist: the first song
of every call in part 1, then the second song of every call in part 2.

## Settings

Edit these to change every mix.

| Setting | Value |
|---|---|
| Calls per mix | 10 (each gives 2 songs, so 20 in the playlist) |
| Wildcards | 2 of the 10 calls |
| Model | `v6` |
| Max Mode | On for every song (`max_mode: true`) |
| Target length | 210 seconds (3:30) per song. Longer `v6` songs turn garbled |
| Controls | `style_influence` 0.8, `weirdness` 0.35, `variety` 0 |
| Minimum credits to start | 240 |

## Never

- Download songs or make anything public.
- Edit or remove songs from any playlist other than today's.
- Name an artist, song, film, show, or game in a style, title, or lyrics.

## Steps

### 1. Check the starting state

1. Get the local date with `date`.
2. Find today's playlist with `playlists-list`. Match the name exactly, because
   `query` matches partial names.
   - It has songs: report it and stop.
   - It is empty: carry on, and reuse it in step 7.
3. Read `credits_remaining` with `account-usage`. Stop if it is below the minimum.
4. Find the mix's workspace with `workspaces-list` (exact name). Create it if missing.
5. List songs in that workspace created today. `created_at` is UTC, so convert it first.
   If there are any, an earlier run stopped partway: keep them and make only the
   missing calls, in genres not already used today. Two songs with the same
   `created_at` came from the same call. Their styles show which calls were
   wildcards and which had vocals.

### 2. Learn what the user likes

The user's taste is what they put in the mix's taste playlist. Use nothing else:
not likes, other playlists, or the rest of the library.

1. Find it with `playlists-list`, matching the name exactly. If it is missing or
   empty, stop and report. Read every song with `playlists-list-clips`, paging to
   the end.
2. If the mix has no vocals, instrumental songs count most. From songs with
   vocals, use the genre, instruments, and energy, and ignore the voices and lyrics.
3. From each song's `metadata.style`, note its genre, BPM, instruments, textures,
   and arrangement moves. If the mix has vocals, note the voice and delivery too.

Also read the mix's most recent dated playlists, up to 3, only to see which
genres were used and which styles not to repeat.

### 3. Pick a genre and write a style for each song

Every song is high energy unless the mix allows slow songs. There is no warm-up
or cool-down.

Make every song except the wildcards a fusion of two taste songs:

- Take the base genre and groove from one, and signature sounds or arrangement
  moves from the other.
- Follow the mix's Genres section for which songs to pair. Otherwise choose at
  random, leaning towards genres common in the taste playlist.
- If the mix does not allow slow songs, skip a slow genre, or use its instruments
  at a faster tempo.

Make the wildcards from the mix's Wildcards section. The BPM, style, and
arrangement rules below do not apply to them.

If only some of the mix's calls get vocals, pick which ones at random.

Use the mix's order if it specifies one. Otherwise shuffle the calls so similar
genres and tempos are not back to back. Wildcards can go anywhere in the shuffle.

Pick a BPM that suits the fusion, between the two songs' BPMs where possible and
never below 110 unless the mix allows slow songs. Take sounds and moves, not
melodies, so neither song is copied.
Write each style in 300–600 characters, in this order:

1. The fused genre, exact BPM, and "instrumental" or the voice and its delivery
2. Drums, bass, and two or three lead sounds
3. How the track moves: opening, build, first peak, a change halfway (new lead,
   rhythm, or key), a bigger second peak, ending
4. The mix: low end, width, grit

Get to full energy within 20 seconds, except in a slow song. No long breakdowns.
Give every song a different lead instrument or riff style and a short, original title.

### 4. Write lyrics

Only for calls with vocals.

1. Read the lyrics of up to 5 taste songs with vocals, using `audio-retrieve`, to
   learn the user's tone and subjects. Never reuse a line.
2. Write original lyrics for each call, 150–300 words, on a different subject each.
3. Mark sections with tags such as `[Verse]`, `[Chorus]`, and `[Guitar Solo]`.
   Start singing within 20 seconds, and give it a chorus that is easy to shout along to.

### 5. Generate

Call `audio-create` one at a time in the order from step 3, with:

- `style` and `title`
- `instrumental: true`, or `lyrics` for a call with vocals
- `negative_style`: every entry in the mix's Avoid list, comma-separated. For
  wildcards, only the entries it says they avoid
- `model`, `max_mode`, `controls`, and `duration` from Settings
- `duration_strict: false`, so songs end naturally instead of cutting off
- `workspace_id`: the mix's workspace
- `idempotency_key`: the mix's key, where `N` is the call number

Do not wait for a song to finish before making the next call.

A `409` means that call was already made today. Reuse its songs. If Max Mode is
refused, stop and report. Do not make songs without it.

Wait with `audio-wait` (`until: complete`, up to 12 ids per call) until every
song is settled. If one song from a call failed, use the other. If both failed,
retry that call once with `-retry` added to its key.

### 6. Keep both songs from each call

Do not use `audio-listen`, and do not choose between takes. Nothing is checked by
ear: energy, mix quality, vocals, and whether a featured instrument is heard are
all unverified, and the report says so.

### 7. Build the playlist

1. Create the playlist with `playlists-create` (private) and list the genres in
   one line. If today's empty playlist already exists, reuse it.
2. Add the first song of each call in call order (part 1), then the second song of
   each call in call order (part 2), with one `playlists-add-clips` call. Use new
   songs only. Check `failed`, and retry those once. If one take of a call failed,
   the other take fills its part 1 slot.
3. Move every song into the mix's workspace with `workspaces-update-clips`. Check
   `skipped`.
4. Rename the two takes of each call so each title is unique: part 1 gets
   `<title> 1` and part 2 gets `<title> 2`, with `audio-edit`. Check that each title
   is unique before reporting.

### 8. Report

Keep it short:

- Playlist link, genres, number of songs, total minutes
- What each song fused
- Which songs have vocals, if only some do
- Each new instrument and its song, if the mix has any (not checked by ear)
- The titles of the wildcards, with their genres
- Credits spent and credits left
- Anything failed, or any wildcard that did not finish

Remind the user how to steer the next mix: add songs they like to the mix's taste
playlist to get more like them, or add sounds to its Avoid list to get fewer.
