---
name: mix-critic-council
description: Use when the artist asks for critics, a grade, "all the fixes", or a plan to get a mix or song to a 10/10. Run independent listeners that actually hear the full file, collect EVERY fix with timestamps, merge into one plan, do all of it, then re-check. The artist's ear beats any score. Extends mix-and-beat-feedback.
license: MIT
---
# Mix critic council

Extends `mix-and-beat-feedback` for multi-critic reviews.

## Why
- Critics must actually review the song and mix, not guess from a description.
- When the artist asks for every fix, don't trim the list to the top 3.
- A critic's higher score is not proof: a critic once scored a later round higher while the artist's ear preferred an earlier round.

## Steps
1. Pick 2-4 listeners that can take audio with vocals. Some models can't hear audio; don't count a critic unless it confirms it heard the file.
2. Give each the same full bounce plus level-matched refs. Ask for: grade, verdict, and **every** fix in priority order with timestamp, what it hears, DAW track/bus, first setting to try, and an A/B check.
3. Count a review only if the critic confirms it heard the whole file. Say which critics failed and why.
4. Merge all lists into one plan. Where critics disagree, test both in the DAW instead of picking blind.
5. Do all fixes in the DAW (see `mix-full-pass-in-fl`), then one bounce.
6. Re-run the council on the new bounce vs the old one and the refs, level-matched.
7. The artist's ear is the final gate. If they pick an older version, that version is the base.

## Critic must check
- Vocal-to-beat balance vs the reference.
- Distortion/clipping where beat and vocal hit together.
- Mud, dryness or a pasted-on lead, quiet lines, chant fullness, tuning wobble, doubled layers, ending.

## Output
Short: grade per critic (only real listens), merged fix count, what's done. Full merged plan in the song folder.

## Never
- Never pass off a critic's grade as your own.
- Never trim the list to top 3 when the artist asked for all.
- Never treat a higher score as better if the artist's ear disagrees.
