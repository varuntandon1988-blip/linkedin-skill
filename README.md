# linkedin-skill

One Claude skill that runs a LinkedIn account. It's the 11 skills from
[Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill),
merged into one skill with 11 modes.

Nothing gets posted until you say yes. It writes. You post.

## Install

As a plugin, in Claude Code:

```
/plugin marketplace add varuntandon1988-blip/linkedin-skill
/plugin install linkedin
```

Or copy the folder:

```bash
git clone https://github.com/varuntandon1988-blip/linkedin-skill.git
cp -r linkedin-skill/skills/linkedin ~/.claude/skills/
```

Then copy `templates/voice.md` to `~/.claude/linkedin/voice.md` and fill it in.
Every mode reads it.

## Use

`/linkedin MODE INPUT` (e.g. `/linkedin post my idea`), or just ask ("comment on this", "plan my week").

| mode | what it does |
| --- | --- |
| post | An idea into a post. Three hooks from 21 formulas, one draft. |
| comment | Comments on other people's posts. |
| reply | Replies under your own post, sorted by what's worth answering. |
| profile | Scores your profile out of 100, then rewrites it. |
| plan | The week: what to post, when, who to engage with. |
| human | Strips AI tells and scores the draft on five checks. |
| carousel | Slide copy, the cover, and the PDF. |
| repurpose | One long piece of content into a week of posts. |
| dm | Invite note, first message, two follow-ups. |
| inbox | Triages DMs into lead / recruiter / peer / ask / spam. |
| audit | What worked in your past posts, and why. |

## Layout

```
skills/linkedin/
├── SKILL.md    picks the mode
├── modes/      one file per mode
├── data/       hooks.json, rubric.json
└── scripts/    humanize.py, detect.py, slop.json
```

## License

MIT. Original work © 2026 Jake Schincariol, see `LICENSE`.
