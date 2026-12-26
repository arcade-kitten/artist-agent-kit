---
name: performance-mv-recut
description: Recut and verify a performance music video using approved source shots, camera-to-master synchronization, artist references, purposeful 3D type and VFX, and cue-level sound design. Use for video work, not mixing or publishing.
license: MIT
---
# Performance music video recut

Companion to `mv-no-slop-edit`, focused on performance videos cut from the artist's own camera takes.

Before editing, read the current project's owner decisions and rejected-shot list, the existing edit and timeline proof, and the reference notes. Watch the real reference, then name which timing, framing, color or technique decision it changes. A score is not proof that the owner's specific complaint was resolved.

## Core rules
- Show the performer already moving in frame one. The title goes briefly over approved footage instead of filling a missing intro. Do not use rejected footage, a fake replacement room, or ceiling/floor filler. Build a real ending against the song tail.
- Work on a copy of the actual editable timeline. Preserve original sources and the sync audio origin.
- Lock the music to sample zero until an approved replacement arrives. Label each performance cut with its camera and media-in offset; verify consonants against the words across camera switches, especially after an alignment splice. Correlating the output with the guide proves soundtrack alignment, not mouth sync. Inspect the first and last readable syllables around each cut in motion, not just waveform confidence or screenshots. If a mouth doesn't match, use the right take or a motivated non-performing cutaway. Label unsynced expressive inserts as cutaways and don't put an obviously wrong mouth in front.
- Match source camera brightness and skin tone before stylizing; bring different rooms into the same palette by matching skin, exposure and black level first. Use an SDR pipeline when composition filters would otherwise be dropped on mixed HDR/SDR shots. Match the actual decoded phone delivery, not the preview.
- Keep stylized effects as accents on top of the working look, not a replacement for it.
- Use reference videos as technique references, not as source footage or a template to copy: readable 3D text at an intentional impact; text anchored in the shot, clipped on real scene geometry, and behind the performer only when the mask actually holds; a motivated transition or shine on a specific object. Reuse approved local assets; leave clean stretches between designed moments.
- Put sound effects on a separate cue track. Log the picture event, exact onset, isolated asset and level. Preserve the music; no effect covering the verse or snare. Time cues by ear and check the release mix never changed, because an effect being present in the waveform is not evidence it sounds right.

## Full-pass proof
Decode the full phone version, inspect the first and last frames and frames at each changed cut or effect, check playback and song alignment at head/mid/end, then get on-device or independent critique that can actually see and hear the deliverable. The full-cut score must come from a reviewer who actually saw that exact cut in motion; label spot checks and unfinished proof as such. No readiness score invented, and no full-video release based on a 20-second opening proof. A short proof may validate a technique; it is not a new full edit. Preserve the editable timeline and cue map.

## Native 3D hero shot (optional)
- Use one short shot with a real performer gesture to motivate an original object moment. Study references for contrast and timing, not screenshots to paste. Block at phone size: gesture, setup, payoff, clean cut back. Keep the face in frame and any letter reveal readable.
- Save the actual 3D project file and RGBA frame sequence. Match edge highlights and light direction to the plate, use a camera and real 3D material, and key a few gesture anchors. Mask the real hand or prop only where it should pass in front; compare with and without the mask on decoded footage. Say "hand-keyed" if it is not an automatic solve or full body roto.
- Keep the cue, matte, exact frame range and owner-approved underlying mix separate. Inspect the real composite before replacing that range in a full copy. Check the frame count, sound sync samples and phone encode afterward. Run one render job at a time and check free memory before starting.
