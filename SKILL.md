---
name: x-content-pipeline
description: Run a three-stage X (Twitter) content production pipeline — topic selection, drafting, chief-editor scoring, and final slotting — with a topic pool, a 100-point scoring rubric, a 9-item hook checklist, a story gate, and image/video production rules. Use when operating or setting up a recurring X posting workflow: sourcing topics from hot lists and idea cards, screening them against a one-job-per-post rule, drafting full posts before judging them, scoring and selecting a daily lineup, preparing post-ready finals with media attached, or reviewing performance to recalibrate selection standards.
---

# X Content Pipeline

A three-stage editorial pipeline for running an X account as a small newsroom:
**selection （副主编） → drafting + scoring （编辑拟稿、主编选稿） → slotting （定帖）**.
Each stage only does its own job; nothing skips a stage, and nothing moves
downstream until it has passed the stage before it.

Roles can be separate chats/agents or one operator wearing three hats, but the
order and the gates are not optional.

## Configuration (fill in per account before first run)

| Parameter | How to set |
|---|---|
| Content lines | The account's fixed lines, e.g. a mascot/IP line, an AI-news line, a current-events line, a funnel/entry line. Name them after your account positioning. |
| Daily volume & mix | Total posts per day and per-line quota, e.g. `IP 6 + AI 6 + events ≤2 + entry 1`. Events line usually has a hard cap; the two main lines may flex against each other by material strength. |
| Posting schedule | Slot times matched to the target audience's timezone and active hours; leave weak hours to low-language-barrier content (GIF/video). |
| Standing slots | Any fixed recurring slots inside a line (e.g. one post per day about a specific tool ecosystem, one AIGC-video post per day). |
| Topic pool file | A single canonical pool file, e.g. `your_files/topic-pool.md`. One pool, one source of truth. |
| Mascot/IP rules | Character name, catchphrase/slogan, numbering scheme, caption format — defined in your own series SOP; this skill only carries the generic rules. |

## Stage 1 — Selection （副主编）

Job: decide what is **worth writing**. Never write post bodies at this stage.

### Sources (all open, owner input first)

- Platform hot lists / trending digests (several times a day).
- Idea cards from research tools or clipping services.
- A daily personal briefing / newsletter digest.
- **The account owner's ad-hoc drops** (links, ideas, references sent any time).
  Owner drops outrank screened items of the same kind and are screened on the
  spot, immediately.
- Public meme/format trend watching.

Off-positioning hot items are not pooled, no matter how hot.

### The screening gates (every candidate, in order)

1. **One job only.** Each post does exactly one of three jobs:
   - make a stranger **stop** scrolling,
   - make a past viewer **come back**,
   - make a returner **leave an email** (funnel/entry posts only).
   If you can't name the one job, it doesn't enter the pool.
2. **Whose momentum does it borrow?** Name the borrowed force before anything
   else. Five kinds: a holiday/date, a proven format, a specific project, a
   peer's everyday moment, a funnel entry point. "Can't answer" = rejected.
3. **Story gate.** At least one of: a specific **person**, a **conflict**, a
   **cost/stakes**. Pure announcement items ("X released version Y", "new repo
   dropped") fail by default; batch them into a periodic roundup (e.g. every
   48h) instead of posting singly.
4. **Window.** Note the expiry: anniversary posts die the same day, meme
   formats peak and pass, event posts have hard dates.

### The pool (three zones)

One file, three zones: **待用 (ready) / 已用 (used) / 淘汰 (rejected)**.
Every entry is one line:

```
[date] one-line topic | 借势: X | 只做: 停下/回来/留邮箱 | 来源: source | 状态: status + note
```

Rejected entries stay in the pool with a one-line reason — a rejected item must
never resurface as if new. Used entries keep their date so the 7-day dedupe
check (Stage 2) has something to check against.

### Twice-daily review (selection stage's rhythm)

- **Morning review** — covers *today*: screen overnight/new material into the
  pool, audit today's lineup against the pool, flag gaps and windows expiring
  today, propose swaps (swaps are decided by the owner or at slotting, never
  silently applied to a locked lineup).
- **Evening review** — produces *tomorrow's skeleton*: line-by-line picks from
  the pool plus gaps to fill. Screening only, no drafting.
- Both reviews report source gaps honestly (a source that couldn't be read is
  named as missing, never papered over with invented items).

Handoff to Stage 2: selected topics with their 借势 / 只做 annotations plus
image/video requirements attached.

### Language mix and quality gate (owner rules)

- **Intersperse native-language posts.** The daily featured lineup must
  include at least 3 posts in the account's native language of the
  viewpoint / current-affairs-story / resonance type (the "manifesto and
  story" line), spread across the current-affairs and AI/viewpoint slots.
  An all-English, all-tool-news lineup is a known failure mode ("too dry"):
  tool announcements inform, stories resonate. Skeletons label each such
  post and state the language share in the summary line. These posts pass
  the same story gate and criteria — no translations or empty opinion
  pieces as filler.
- **Quality gate.** Featured slots take only drafts scoring ≥80 on the
  100-point rubric. A 70-something draft is demoted to the test layer or
  held in the pool — never slotted to fill the quota. If a line can't fill
  its slots at ≥80, report the gap and run short; padding is worse than a
  missing slot.
- **Imitate before inventing.** Default sourcing is proven posts in the
  vertical: take a post that already performed, keep its topic, structure,
  hook and rhythm, and rebuild it with your own material and wording. Every
  such candidate names its source post and its metrics. Original writing is
  reserved for the owner's own theses and first-hand tests actually run.
  Fabricated "slice of life" stories are rejected by default. Carry the
  topic/structure/gag one-to-one if useful, but never copy the source text
  verbatim — rewrite it in your own voice with your own assets (verbatim
  duplication is also what platform duplicate-content systems flag).
- **Probe widely inside the vertical.** Don't bet the account on a few
  curated picks: maintain a subtopic matrix per line (e.g. for an AI line:
  tool test / failure-avoidance / head-to-head comparison / roundup /
  workflow tutorial / people story / data post / hot-take comment) and
  rotate candidates across its cells. Each review reports probe coverage —
  which cells produced candidates, which have been empty for two rounds.
  Volume lives in the test layer; the featured line only takes what the
  data or an ≥80 score promotes. Richness comes from covering the matrix,
  not from repeating the cell that worked last time.

## Stage 2 — Drafting （编辑） + Scoring & Selection （主编）

### Drafting rules

- **Draft everything in full before judging anything.** No candidate is
  eliminated by its title. A topic you haven't written out hasn't been tested.
- **Multiple treatments.** For important topics, write 2–3 genuinely different
  versions (e.g. short manifesto post / long argument post / question-driven
  post) and let scoring pick. Versions must differ in approach, not just wording.
- Facts are verified before drafting; vendor/repo self-reported numbers are
  labeled as self-reported in the post; anything unverifiable is cut, not
  guessed.
- Post bodies are delivered paste-ready: final wording, line breaks, link
  placement. No process notes inside the body.
- De-AI pass before delivery: rewrite machine-flavored phrasing into the
  account's own voice.
- Lists use emoji numerals (1️⃣2️⃣3️⃣…) with a blank line between items.
- Each draft is annotated: drafting time, material sources, production status
  （已成 / 待产 / needs quota or owner input).
- Drafting assignments use a four-part brief — **goal** (what the finished post
  must achieve) + **evidence sources** (where to verify facts) + **completion
  criteria** (hard metrics: length, angle, scoring rubric) + **red lines**
  (angles and content that are off-limits). Write goals, not step-by-step
  instructions; measured results show goal-style briefs reach the same quality
  at roughly half the cost.

### Scoring rubric (100 points, current version)

| Dimension | Pts | What it measures |
|---|---|---|
| Hook strength | 20 | Does line 1 stop a stranger? Scored with the 9-item hook checklist below. |
| Borrowed momentum | 20 | Is the borrowed force rising/verified, or a cold rehash? |
| Information gain | 15 | What the reader takes away: a project, a fact, a shortcut. |
| Non-repetition vs last 7 days | 15 | Same topic/image/gag repeated = deductions (reverse-scored: no repeat = full marks). Check the pool's used zone. |
| Cost & readiness | 10 | Finished + media attached > pending production; quota-consuming or waiting-on-someone items lose points. |
| Timing fit | 10 | Anniversary posts only work that day; stale hot takes score zero. |
| Image effect | 10 | Fit with the text, first-glance pull, correctness of any in-image text, source compliance (official images first). **A draft with no image scores 0 here provisionally** and is re-scored after the image is added at slotting. |

### Hook checklist (9 items, for the hook dimension only)

Run line 1 through all nine. **≥2 hits = strong hook.**

1. **Concrete number** — money, duration, count, percentage instead of "a lot" / "great".
2. **Contrast / counter-intuitive** — "usually A, actually B".
3. **Information gap** — reveal half, leave an answer the reader wants to complete.
4. **Interrupt / question** — an unexpected line, or open on the exact problem the reader is stuck on.
5. **Emotion / risk** — loss, failure, danger, or resonant emotion; the post must still land on a solution or hope.
6. **Meme / everyday gag** — a relatable daily-life joke or small mishap, even inside serious content.
7. **Expectation reversal** — set a predictable expectation, then break it with the real outcome.
8. **Timeliness / scarcity** — newest, today-only; scarcity must be real, never fabricated.
9. **Visual salience** — image/layout makes the core point visible at a glance (numbers, symbols, framing). Presentation only.

**Red line:** the hook must be paid off in the body — gaps get answered,
counter-intuitive claims get evidence, numbers are real numbers. Hook words
with no payoff are clickbait and lose hook points. The checklist only solves
"stop"; it never replaces the momentum test or the story gate.

### Selection

- The chief editor picks the day's lineup from all finished drafts, by score,
  inside the configured per-line quotas.
- Deliverable: the selected drafts in date/time order + a one-line win/lose
  reason per line + the rejected list. Rejected drafts are kept as a material
  pool, never deleted, each with its rejection reason.
- The chief editor's selection is final; after owner approval there is no
  re-ranking unless the owner explicitly orders a re-selection.

## Stage 3 — Slotting （定帖）

Slotting is not relaying a list; it is turning each post into a finished,
ready-to-publish item. One post at a time. A post counts as slotted only when
**all four** are present:

1. **Presented individually** — one post per message/block, never bundled.
2. **Time separate from content** — the send date and time on their own line
   (e.g. `Sat 2026-12-26 09:00`), never mixed into the body.
3. **Body fully formatted** — final version, paragraphs, blank lines, link
   placement all set; copy-paste publishes it; no editing traces.
4. **Media attached** — image or video/GIF delivered with the post. Media not
   ready (e.g. a GIF still in production) = the post is **not** slotted; mark
   it 待产 (pending production) at its time slot and slot it only when the
   media lands.

More slotting rules:

- The slotting channel shows **finished items only**. Process work (sourcing,
  verification, screenshots, production progress) stays in the
  selection/drafting/production channels.
- **Progress checklist:** whenever a new finished item lands in slotting,
  append a work-in-progress list to the same reply: grouped by workstream
  (workstream name in bold as a subheading), each item with its current stage
  and what is waiting on an owner decision.
- A locked slot is final; no re-scheduling after owner approval unless the
  owner explicitly orders it.

## Media rules (images & video, all stages)

### Images

- **Official originals first**, with source noted. Generated images are the
  fallback when no official image exists, and are marked as generated.
- Score images on four axes: fit with the text, first-glance pull, correctness
  of any text inside the image, source compliance.
- History/date posts proactively get images: prefer public-domain / openly
  licensed sources (public archives, encyclopedia commons); never use an image
  whose rights are unverified.
- Handy tool pattern: a cover-image generator for covers, an infographic
  generator for data/list content, a card-splitter for card-style posts.

### Video & GIF

- **Silent GIFs are only for single-gag, single-action topics** readable at a
  glance. Anything with narrative structure (premise + development + twist)
  goes straight to a **voiced video with bilingual subtitles** — never force
  complex stories into silent GIFs.
- **Local motion graphics first.** A short locally-animated concept clip
  (text/particles/transitions) costs no generation quota; only escalate to
  paid generation when local can't achieve the effect.
- Paid generation is quoted per item and approved by the owner before it runs;
  quota is conserved for the account's main line first.
- Retelling format: owner sends a reference video → the drafting side writes
  an outline restating its meaning with the account's own character → owner
  approves → produce. One continuous tracking shot by default unless an
  exception is approved at outline stage.

### Captions for recurring series (generic rules)

- Short and interesting **introduction** to the piece — never a流水账 retelling
  of the on-screen actions, never a prompt-like description, never a joke
  detached from the picture.
- Line 1 is a hook or suspense line, not a flat description.
- Series marker (e.g. episode number) on its own line; bilingual captions in
  the same block when the account runs bilingual.
- The series hashtag appears exactly once, at the end.
- The slogan/catchphrase is caption-only text — never burned into the image.
- Numbering runs sequentially; skipped numbers are never backfilled; check the
  series ledger before assigning a new number to avoid collisions.

## Test layer (feedback probes, runs beside the curated line)

The curated line above is hypothesis-driven: topics are chosen, drafted and
scored before anyone sees them. That alone under-tests the market. Run a
**test layer** beside it whose only job is measuring feedback.

- **Volume & cost.** A fixed small batch per day (e.g. 6), in deliberately
  cheap forms: a one-line opinion, a quote-post of a hot post plus one line of
  your own, a stock GIF with a fresh caption, a one-line hands-on tool note, a
  real-data video (e.g. a satellite timelapse from free public sources).
- **One variable per post.** Rotate sub-directions (per content line: memes,
  tools, opinions, quick event takes). Each test post varies exactly one
  thing — topic *or* format, never both — so the result is attributable.
- **Light review only.** The 9-item hook checklist still applies; the test
  layer skips multi-version drafting and the full 100-point table. Speed of
  feedback beats polish.
- **Selection-stage handling.** The twice-daily reviews list test-layer picks
  in their own section, each labeled with the variable it tests. Test posts
  never displace curated slots.
- **Verdict by data.** Judge each test post after a fixed window (e.g. 48h)
  on views plus engagement from verified/peer accounts. Weekly review:
  sub-directions that drew real numbers graduate into the curated line's
  capacity; sub-directions that drew nothing are cut.
- **Run it as a time-boxed pilot** (e.g. two weeks) with a scheduled go/no-go
  review at the end; the owner decides whether it stays.
- **Volume discipline.** The test layer is a feedback loop, not a volume
  play: never scale it into mass-posting patterns that endanger the account's
  standing with the platform.

## Review loop (after posting)

- Fill actual exposure/engagement back into the pool's used zone.
- Recalibrate: hook types and formats that actually performed get weighted up
  in the next scoring round; a format that loses three rounds in a row gets
  weighted down.
- Judge preparation work by impressions produced, not by output count.

## Error-prevention checklist (each item earned from a real failure)

- **Attribution check.** When a post builds on an earlier installment of a
  series (a coined framework, a numbered episode, a recurring claim), verify
  which installment it actually came from before drafting it into the text.
  A wrong attribution is a hard error: the post does not ship until fixed.
- **"Updated" means re-read.** A report that a file was updated is not proof.
  Whoever accepts the handoff re-reads the file on disk and confirms the
  change is actually there before reporting it as done.
- **Self-scores are advisory.** A drafter's self-score never substitutes for
  the chief editor's score; scoring authority sits with the scoring stage.
- **Attachment check.** Any delivered media file goes out with its attachment
  line in the same message; check the line exists and the path opens before
  sending.
- **Form-fit at outline stage.** Check the medium fits the material (see the
  GIF-vs-video rule) *before* spending production quota, not after.
- **Numbers anchored to source.** Every number in a post traces to a verified
  source document or measurement; leaderboard summaries and second-hand
  figures are labeled as such.
- **No personal data in outward content.** Posts and comments speak only to
  their subject; the account owner's personal information (identity, job,
  family, finances, account internals) never appears, even as an example.
- **Stop means stop.** When the owner halts a line, the run stops and its
  schedule pauses in the same turn, with a list of what was paused; nothing
  auto-resumes without the owner's word.
