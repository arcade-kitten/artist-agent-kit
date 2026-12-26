---
name: mix-and-beat-feedback
description: Use when an artist sends a song, beat, bounce or link for feedback or before a release. Measure LUFS, true peak, BPM and key, score each area with timestamps, give at most 5 DAW-specific fixes, and flag release risks.
license: MIT
---
# Mix and beat feedback

Use when the artist sends a song, beat, bounce, stem or private review link and asks "how's this", "is it ready", "what's wrong with the mix", or before any release (`release-rollout-plan` pre-flight). Give honest feedback like a real engineer or A&R would: no hype, no vague "sounds good".

Goal: honest, specific notes the artist can act on in their DAW (written with FL Studio in mind; swap in the artist's DAW terms).

## 1. Measure first (locally, free tools)
Run on the file (ffmpeg `ebur128` / `loudnorm` analysis; librosa for BPM and key if installed):
- Integrated loudness (LUFS), true peak (dBTP), loudness range (LU), clipping count.
- BPM and key.
- Length; intro length (seconds before the first vocal or hook).
- Stereo/mono check on the low end (does the bass/808 collapse in mono?).

Typical ranges for rap/trap/alt streaming releases are around -9 to -6 LUFS integrated and about -1.0 dBTP true peak, with a short intro before the hook. These are typical targets, not laws; they depend on the song (platforms normalize to about -14 LUFS anyway). Use the artist's own targets if they have them.

## 2. Listen pass (structured, with timestamps)
Score each 0-10 with ONE concrete reason and a timestamp:

| Area | What to check |
|---|---|
| Hook | Hits in the first 15 s? Memorable? Would it work as a 15 s TikTok clip? |
| Vocals | Sit on top of the beat, clear words, harsh S's, consistent level, ad-libs not burying the lead |
| Low end | 808/kick clash, muddiness 150-400 Hz, mono-safe |
| Beat | Bounce, drum pocket, sample/loop fatigue, transitions |
| Structure | Intro length, verse/hook balance, dead spots, ending |
| Master | Loud enough vs refs without distortion or pumping; clipping |
| Release risk | Uncleared samples, voice tags, beat claims, explicit flag |

Overall = the lowest score in Hook / Vocals / Master (a weak hook sinks a clean mix).

## 3. Compare to who they're chasing
Pick 2 reference tracks from the artists they name as their target sound (ask once if unknown, and save them). Compare loudness numbers and 2-3 audible differences ("their vocal is brighter and more upfront at 2-5 kHz; yours sits behind the 808").

## 4. Fixes the artist can do (in their DAW's terms)
About 5 fixes at most, ranked by impact, each with: the timestamp, what to do, and roughly how much ("Parametric EQ 2 on the 808: cut ~3 dB at 250 Hz", "lower the ad-lib bus ~2 dB in the hook at 0:42", "limiter ceiling -1.0 dB"). Put the rest in the notes file.

DAW steps:
- Default to one step at a time with exact clicks. A 5-step jargon list is easy to get lost in.
- Exception: if the artist asks for the exact steps all at once, send the whole list in that reply, still with exact clicks and plain words.
- Match the open screen: before writing clicks, look at their screenshot or screen. Name the numbered inserts, knobs and preset that are already loaded. Don't write steps as if the plugin is blank when a preset is already on it. If they say they're confused, rewrite the steps against what is on their screen.

## 5. Output shape
Chat (short):
```
<song> - 6/10 (hook 8, vocals 6, master 5) - not ready yet
Numbers: -11.8 LUFS, -0.2 dBTP (too hot), 142 BPM, F# minor, hook at 0:19
Top 3 fixes:
1. 0:00-0:19 intro too long - cut to 0:08 or start on the hook
2. Vocals buried under the 808 at 0:42 - +2 dB vocal or cut the 808 around 250 Hz
3. True peak -0.2 - limiter ceiling -1.0 dB
TikTok cut: 0:21-0:39
Risk: voice tag at 0:01 - is it yours?
```
Full notes (all scores, ref comparison, every timestamp) go in the song's notes file. End with one clear next step ("Fix list for the DAW?").

## Never
- No hype without numbers. No "sounds good" without a score and reasons.
- Never upload unreleased songs to any online tool or service; analyze locally.
- Never claim a sample is cleared without proof.
- Never flag a later hook or suggest trimming an intro just to hit 0:05.

## Self-check
- [ ] Measured LUFS, true peak, BPM/key and intro length from the actual file.
- [ ] Every score has a reason and a timestamp.
- [ ] Release risks (samples, tags, beat claims) checked.
- [ ] About 5 fixes at most, in the artist's DAW terms, ranked by impact.
- [ ] If they asked for all the steps, the reply has the whole list, not one step.
- [ ] DAW clicks name the controls on their open screen, including any preset already loaded.
- [ ] Short chat, full notes in a file, ends with one clear next step.
- [ ] Nothing unreleased uploaded anywhere.
