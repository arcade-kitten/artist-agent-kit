# artist-agent-kit

Agent skills that help an independent artist mix, master, edit music videos and plan releases, without letting the agent call a song done before it was actually heard.

## What it does

Each skill is a plain Markdown playbook an AI coding agent loads when the job matches. They cover mix feedback, full mix passes in FL Studio, reference-driven revisions, critic rounds, mastering for loudness and bass, music video edits, titles and graphics, performance video recuts, release rollouts, social clips and music-business research. The common thread: the artist's ear wins, every note gets logged, and nothing is called finished without proof.

Who it's for: Independent artists and producers who use Claude Code, Codex, Cursor or another agent that reads the Agent Skills format, and who want the agent to follow a real studio workflow.

## Before and after

**Before** (without the skill)
```text
Artist: How's this mix? Can I release it?
Agent: Sounds good! Maybe turn up the vocals a bit.
```

**After** (with [`mix-and-beat-feedback`](skills/mix-and-beat-feedback/SKILL.md))

The agent measures the file locally, listens to the whole mix, compares it with two reference tracks and saves all scores and timestamped notes.

```text
Agent: 5/10 overall (hook 8, vocals 6, master 5). Hold the release.
       -11.8 LUFS, -0.2 dBTP, 142 BPM, F# minor. Hook starts at 0:19.
       At 0:42 the 808 buries the lead. Try raising that line by 2 dB.
       The peaks are too hot. Set the limiter ceiling to -1.0 dB.
       I heard a voice tag at 0:01. Do you have permission to use it?
```

## Install

One line, works across agents:

```bash
npx skills add arcade-kitten/artist-agent-kit
```

Or copy the folders by hand:

- **Claude Code:** copy the folders in `skills/` into `.claude/skills/` in your project (or `~/.claude/skills/` for all projects). You can also package them as a plugin.
- **Codex:** copy the folders in `skills/` into `.agents/skills/` in your project (or `~/.agents/skills/`).
- **Cursor:** copy the folders in `skills/` into `.cursor/skills/` or `.agents/skills/` in your project.

Each skill is a folder with a `SKILL.md` in the [Agent Skills](https://agentskills.io/specification) format, so the same files work in any agent that reads it.

## Skills

| Skill | What it does |
|---|---|
| [`mix-and-beat-feedback`](skills/mix-and-beat-feedback/SKILL.md) | Measure a song, score each area with timestamps, give at most 5 DAW-specific fixes. |
| [`mix-full-pass-in-fl`](skills/mix-full-pass-in-fl/SKILL.md) | Do a full mix pass in FL Studio on a copy, with solo and together passes and one bounce. |
| [`fl-reference-mix`](skills/fl-reference-mix/SKILL.md) | Revise a mix in its native project using gain-matched references and the smallest native change. |
| [`mix-critic-council`](skills/mix-critic-council/SKILL.md) | Run independent listeners, collect every fix, merge into one plan, re-check. |
| [`master-loud-bass`](skills/master-loud-bass/SKILL.md) | Keep the liked mix, deliver a separate louder bass master, check distortion. |
| [`owner-fix-ledger`](skills/owner-fix-ledger/SKILL.md) | Keep every note the artist gave and check the next version against all of it. |
| [`mv-no-slop-edit`](skills/mv-no-slop-edit/SKILL.md) | Lock the shot list, check every shot, keep one grade, tie effects to the beat. |
| [`mv-graphics-and-titles`](skills/mv-graphics-and-titles/SKILL.md) | Match titles and graphics to named refs using real frames, approve before use. |
| [`performance-mv-recut`](skills/performance-mv-recut/SKILL.md) | Recut a performance video with per-cut sync checks, cue-track SFX and full-pass proof. |
| [`release-rollout-plan`](skills/release-rollout-plan/SKILL.md) | Pre-flight checklist and a dated T-14 to T+14 release calendar. |
| [`social-content-ideas`](skills/social-content-ideas/SKILL.md) | Real post numbers first, then 5 clip ideas with timestamps. Drafts only. |
| [`music-industry-research`](skills/music-industry-research/SKILL.md) | Distribution, publishing, clearance and royalties, with real costs and dates. |

## Contributing

Outside contributions are welcome, including small ones like fixing wording, adding an example, or adapting a step to another tool.

1. Open an issue first if the change is bigger than a typo, so we can agree on it.
2. Fork the repo and make a branch.
3. Keep each skill in its own folder with a `SKILL.md`. The frontmatter `name` must be lowercase with hyphens and match the folder name, and `description` must say when to use it.
4. Keep personal details out: no real names, emails, file paths, account names or secrets. Use generic placeholders.
5. Keep the technique concrete: steps, checks and proof, not vague advice.
6. Open a pull request that says what changed and why. Screenshots or example outputs help.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details and [ISSUES-TO-OPEN.md](ISSUES-TO-OPEN.md) for good first issues.

Good additions: a stem-export checklist, a cover-art brief skill, a sync-licensing pitch skill.

## License

[MIT](LICENSE)
