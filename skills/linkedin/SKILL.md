---
name: linkedin
description: >-
  One skill that runs a LinkedIn account: write posts (21 hook formulas),
  comment on others' posts, reply under your own, score and rewrite a profile,
  plan the week, humanize any draft (strip em dashes, AI slop, watermark chars
  and score it), build carousels, repurpose long content into posts, write DMs
  and connection notes, triage the inbox, and audit past performance. Use for
  ANY LinkedIn request: "write a post", "hook options", "comment on this",
  "reply to these comments", "optimize my profile", "plan my week", "humanize
  this", "does this sound like AI", "carousel", "repurpose this video", "DM
  this person", "triage my inbox", "what's working", or "/linkedin post" (or any mode name).
---

# LinkedIn

Nothing gets posted until the user says yes. This skill writes; the user posts.

## Pick the mode, then read its file

Paths are relative to this skill's folder. Read ONLY the mode file you need.

| mode | use when the user wants | read |
| --- | --- | --- |
| post | a post or hook options from an idea | `modes/post.md` |
| comment | comments on other people's posts | `modes/comment.md` |
| reply | replies to comments under their own post | `modes/reply.md` |
| profile | profile scored /100 and rewritten | `modes/profile.md` |
| plan | the week: what, when, who to engage | `modes/plan.md` |
| human | humanize / de-slop / AI-detection score | `modes/human.md` |
| carousel | a document post (slides + PDF) | `modes/carousel.md` |
| repurpose | one long asset turned into a week of posts | `modes/repurpose.md` |
| dm | connection note, first message, follow-ups | `modes/dm.md` |
| inbox | triage DMs and connection requests | `modes/inbox.md` |
| audit | post-mortem on published posts / analytics | `modes/audit.md` |

`/linkedin MODE INPUT` (e.g. `/linkedin post my idea`) picks the mode directly. If the mode is unclear, ask
one short question.

## Shared files

- `data/hooks.json`: 21 hook formulas (post, plan, repurpose, audit).
- `data/rubric.json`: 12-part profile rubric (profile).
- `scripts/humanize.py`, `scripts/detect.py`, `scripts/slop.json`: the
  humanizer. Run them with this skill folder's absolute path, e.g.
  `python3 SKILL_DIR/scripts/detect.py draft.txt`.
- User state in `~/.claude/linkedin/`: `voice.md` (their voice, read before
  writing anything), `log.md` (post history), `plan.md` (current plan).

## Always

Every draft (post, comment, reply, DM, carousel copy) goes through the
**human** mode before the user sees it.
