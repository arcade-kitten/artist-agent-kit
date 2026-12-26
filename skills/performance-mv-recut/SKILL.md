---
name: performance-mv-recut
description: Recut and verify a performance music video using approved source shots, camera-to-master synchronization, artist references, purposeful 3D type and VFX, and cue-level sound design. Use for video work, not mixing or publishing.
license: MIT
---
# Performance music video recut

Use this companion to `mv-no-slop-edit` for performance videos cut from the artist's own camera takes.

## 1. Review the project before editing

- Read the owner's current decisions, rejected-shot list and reference notes. Review the existing edit and timeline proof.
- Watch the actual reference video. Name the decision it changes about timing, framing, color or technique.
- A score alone can't prove that you resolved the owner's specific complaint.

## 2. Set up the timeline and shape the cut

- Work on a copy of the actual editable timeline. Preserve the original sources and the sync audio's starting point.
- Lock the music to sample zero until an approved replacement arrives.

| Part | What to show |
|---|---|
| First frame | The performer is already moving. |
| Title | Show it briefly over approved footage. Never use it to fill a missing intro. |
| Ending | Build a real ending that follows the song's tail. |

Keep out rejected footage, fake replacement rooms and filler shots of the ceiling or floor.

## 3. Check lip-sync at every cut

1. Label each performance cut with its camera and media-in offset.
2. Watch the first and last readable syllables around each cut in motion. Check consonants against the words across camera switches, especially after an alignment splice.
3. If the mouth doesn't match, switch to the right take or use a non-performing cutaway that fits the moment.
4. Label unsynced expressive inserts as cutaways. Keep obviously mismatched mouths out of the foreground.

Correlating the output with the guide verifies soundtrack alignment only. Waveform confidence and screenshots alone can't verify lip-sync.

## 4. Match the cameras before stylizing

- Match brightness and skin tone across source cameras.
- To bring different rooms into one palette, match skin tone, exposure and black level first.
- Use an SDR pipeline if mixing HDR and SDR shots would otherwise drop composition filters.
- Match the look on the actual decoded phone file. The preview alone isn't enough.
- Keep the working look and use stylized effects as accents.

## 5. Place text and effects

Study reference videos for technique. Never use them as source footage or as templates to copy. Reuse approved local assets and leave clean stretches between designed moments.

| Effect | How to place it |
|---|---|
| 3D text | Make it readable and time it to a deliberate impact. |
| Text in the scene | Anchor it in the shot and clip it against real scene geometry. Put it behind the performer only if the mask holds. |
| Transition or shine | Let a specific object in the shot motivate the effect. |

## 6. Time the sound effects

- Put effects on a separate cue track. Log each picture event, exact onset, isolated asset and level.
- Time cues by ear. An effect can show up in the waveform and still sound wrong.
- Make sure no effect drowns out the verse or snare. Check that the release mix hasn't changed.

## 7. Build a native 3D hero shot (optional)

1. **Choose one short shot.** Use a real gesture by the performer to motivate an original object effect. Study references for contrast and timing. Never paste in screenshots.
2. **Block it at phone size.** Show the gesture, setup, payoff and a clean cut back. Keep the face in frame and any letter reveal readable.
3. **Build the shot.** Use a camera and real 3D material. Match edge highlights and light direction to the plate. Key a few points in the gesture.
4. **Check the mask.** Mask the real hand or prop only where it should pass in front. Compare decoded footage with and without the mask. Call the work "hand-keyed" if it isn't an automatic solve or full-body roto.
5. **Render and save.** Check free memory before starting and run one render job at a time. Save the actual 3D project file and RGBA frame sequence.
6. **Replace the frame range.** Keep the cue, matte, exact frame range and owner-approved underlying mix separate. Inspect the real composite before replacing that range in a full copy.
7. **Verify the result.** Check the frame count, sound sync samples and phone encode after the replacement.

## 8. Verify the full cut

1. Decode the full phone version. Inspect the first and last frames and the frames at every changed cut or effect.
2. Check playback and song alignment at the start, middle and end.
3. Get an on-device or independent review from someone who can see and hear the deliverable.
4. Accept a full-cut score only from a reviewer who watched that exact cut in motion. Never invent a readiness score.
5. Label spot checks and unfinished proof clearly. A short proof can validate a technique, but it doesn't count as a new full edit. Never release the full video based on a 20-second opening proof.
6. Preserve the editable timeline and cue map.
