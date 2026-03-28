# Quick Start — SEO Content Writer Skill

Get up and running in 5 minutes.

---

## Step 1 — Load the Skill into Claude

**Recommended: Claude Projects**

1. Open [claude.ai](https://claude.ai) → click **Projects** → **New Project**
2. Name it: `SEO Content Writer` (or your blog / client name)
3. Click **Edit Project Instructions**
4. Open `SKILL.md` from this repo → copy all contents → paste into Project Instructions
5. Save

You now have a persistent SEO writing assistant that remembers the workflow across sessions.

---

## Step 2 — Set Up Your Voice (one-time, ~10 min)

Before writing your first article, do the Voice DNA extraction (Phase 1, Step 1.1):

1. Collect 3–5 of your best past articles or blog posts
2. Start a new chat in your Claude Project
3. Paste this prompt:

```
Analyze these writing samples and create my Voice DNA:
1. Tone descriptors (8–10 specific adjectives)
2. Sentence structure patterns
3. Vocabulary level
4. Paragraph rhythm and flow
5. Common transitional phrases
6. How I handle examples and analogies
7. My approach to hooks and conclusions

Output a Voice Guardrails template I can reuse in every future prompt.

[Paste your articles here]
```

4. Save the output — you'll use it in every writing session.

---

## Step 3 — Write Your First Article

Start a new chat in the project and use this trigger prompt:

```
I want to write an SEO article about [YOUR TOPIC].

My target audience is [WHO THEY ARE].
Primary keyword: [KEYWORD]
Approximate word count: [1,500 / 2,000 / 3,000+]

Let's start with Phase 0: define the JTBD and run the E-E-A-T alignment check.
```

Claude will guide you through each phase.

---

## Typical Session Flow

| Session | What you do |
|---------|------------|
| **Session 1** (30 min) | Phase 0 + Phase 1: JTBD, research, angle, master brief |
| **Session 2** (30 min) | Phase 2: Outline + optimization |
| **Session 3** (60 min) | Phase 3: Section-by-section draft |
| **Session 4** (60 min) | Phase 4: Editing layers 1–5 |
| **Session 5** (20 min) | Phase 5: SEO, meta, CTA, visuals brief |

**Total: ~3.5 hours** for a polished 2,000–3,000 word article. Faster after the first 2–3 iterations.

---

## Tips

- **Don't skip Phase 0.** The JTBD statement changes everything about what you write and how you frame it.
- **Keep Voice Guardrails in every prompt.** Paste them in each session — Claude doesn't remember them automatically unless you're in a Project.
- **One section at a time.** Resist the urge to ask for the full article — you'll get generic output.
- **Do Layer 1 editing before Layer 4.** Fix structure before you polish tone.
- **Verify all sources manually.** AI will hallucinate citation details. Always check.

---

## Getting Help

If something in the workflow isn't working, check [`APPENDIX D: QUICK DIAGNOSTIC`](./SKILL.md#appendix-d-quick-diagnostic) in the main skill file — it covers the most common problems and fixes.
