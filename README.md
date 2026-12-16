# shot-director

A Claude skill for directing faceless videos scene by scene from narration
or song audio.

Instead of generating pictures first and hoping they fit the voice track,
shot-director starts from the words: it marks the action cues in every line,
turns each line into one shot, keeps a continuity ledger for props, outfits
and screen direction, states the lighting in every shot, and reviews the
edit muted and audio-only before rendering.

## What it does

1. **Mark action cues** — the verbs, objects and reveals where the picture
   must change.
2. **One line, one shot** — shot size, who is in frame, what they do on the
   cue word, and what the viewer should feel.
3. **Continuity ledger** — props, outfits and screen direction tracked shot
   to shot, so nothing teleports or changes by accident.
4. **Lighting as storytelling** — time of day and warm/cold light stated in
   every shot; a light change signals a scene change.
5. **Plain-language camera direction** — "slow push in", "track alongside",
   "hold still, let him walk out of frame". One move per shot.
6. **Preview before render** — frame-check every clip and reject mirrored,
   duplicated or wrong-outfit frames.
7. **Separate reviews** — watch it muted, then listen without watching.
   Fix whichever pass fails.

## Use

Copy `SKILL.md` into your Claude skills folder, then ask for a shot list,
storyboard or scene plan for a script or song. Works for story videos,
kids' rhymes, Shorts and documentary-style narration.

## Status

Used in daily production for faceless YouTube channels. Issues and pull
requests welcome — examples of shot lists it produced for your format are
especially useful.
