# Website & Repo Suggestions

Recommendations for updating the personal website and GitHub repo to better support professional networking. Based on a comparison between the current site (`index.html`) and the April 2026 resume.

Goal: make people who land here want to reach out and start a conversation.

---

## High-impact fixes (do these first)

### 1. Current role is mislabeled as past

`index.html:101-102` lists "Staff PM, ML Recommendations & GenAI, Walmart (Apr 2023 – Feb 2025)" under **"What I've Done"** — but the resume says `04/23–Present`. The site currently reads like you left Walmart.

**Fix:** Move it back into "What I Do" or merge it with the existing current Staff PM block.

### 2. The "What I Do" blurb is too generic — load it with resume specifics

The resume has the most networkable hooks; the site buries them. Pull these in:

- "Architected an **LLM-native Alt Intent Search System**" — 2x substitute precision/recall across entity, misspelled, and ambiguous searches
- "Pioneered **AI Evals & Guardrails** at Walmart Search scale" — simulation tools (visual QA, shadow ranking), LLM-driven root cause analysis, 100+ hours/month saved. This is *the* topic people want to talk about right now.
- Quantified wins: 0.82% ATC lift, 3.8% on flipped recs, tree-based → neural net migration
- GenAI item summaries shipped in **<12 weeks across 15 teams / 5 time zones**, announced by CEO Doug McMillon at CES 2024
- **Product Excellence Award** and **promo a year ahead of typical timeline** — credibility signals that don't appear anywhere on the site

### 3. Add a clear "let's talk" CTA

Right now the only way to reach out is the email icon in the sidebar. For networking:

- Add a short "What I'd love to chat about" list near the top (e.g., AI Evals for search, 0-1 GenAI in big-co, LLM-native ranking, vibe-coded consumer apps)
- Drop a Calendly / cal.com link or an "open to coffee chats" line
- Consider an explicit hook: "I'm building **Little Bets** right now and looking to swap notes with people working on agentic consumer apps."

### 4. Surface "Little Bets" prominently

It's on the resume as 2026-present but missing from the site entirely. For networking, *what you're working on right now* is the strongest conversation starter.

---

## Medium-impact

### 5. Tagline rotation dilutes positioning

`index.html:53` rotates `["Staff Product Manager", "AI/ML Builder", "Actor", "Podcaster"]`. For a networking-focused site, front-load the AI/ML signal:

```
["Staff PM, AI/ML @ Walmart", "Search · Ranking · GenAI", "Building Little Bets", "Actor & Podcaster"]
```

Keep the personality, but lead with the professional hook.

### 6. SEO / meta tags are empty

`index.html:5-7` has `description="Personal website of Daksh Uday Shah"` — nothing about AI/ML, search, Walmart, Staff PM. Anyone Googling "Daksh Shah Walmart AI search" should land here.

### 7. The "Failures" section is dated (2019-2020) and is the most recent honest thing on the site

Either refresh with a more recent reflection (e.g., something learned shipping Alt Intent Search or AI Evals at scale) or de-emphasize it. Right now it eats more screen real estate than the current work.

### 8. Move `Screenwich` and `Alexa Prize` higher up

They're proof of technical depth and are currently buried below the failures section.

---

## GitHub repo recommendations

### 9. The README is two lines

Visitors to `github.com/dakshudayshah/dakshudayshah.github.io` see almost nothing. Replace with:

- One-line bio matching the site
- Link to the live site
- "Currently building: Little Bets" + Screenwich link

### 10. Profile README (`github.com/dakshudayshah/dakshudayshah`)

If a special profile repo with that name doesn't exist yet, create one — it renders at the top of the GitHub profile. This is what recruiters and networkers see first when they click the GitHub icon.

### 11. Pin Screenwich and any Little Bets repos

Pin them on the GitHub profile so they're the first thing visible.

---

## Smaller polish

- `index.html:22-23` has duplicate empty `<title>` and `<meta description>` tags — leftover from a template merge.
- jQuery is loaded twice (`index.html:36-37`).
- Bootstrap 3.3.7 and FontAwesome 5.1 are both quite old; not urgent, but a fresh visitor on a phone may notice.
- `<a href="https://anchor.fm/dollar-gujarati">` — Anchor was rebranded to Spotify for Podcasters; the link may redirect oddly.

---

## Suggested rollout order

1. Content/positioning fixes (#1–#4) — biggest networking lift, lowest effort
2. Tagline + SEO + Little Bets surfacing (#5, #6) — small edits, compounding visibility
3. GitHub README + pinned repos (#9–#11) — different surface, same audience
4. Failures refresh + ordering (#7, #8) — narrative cleanup
5. Template/dependency polish — only if doing a broader visual refresh
