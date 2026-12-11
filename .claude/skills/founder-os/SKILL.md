---
name: founder-os
description: Starts the Driven Young Free Founder OS (Founder OS for short) and does each job the course page asks for. The course page leads; Claude does the job and points back to it. Use when the founder says "start my Founder OS", "start my Free Founder OS", "what's next", "next level", "where am I up to", "continue my Founder OS", or opens this folder for the first time.
---

> Driven Young Free Founder OS. Licensed to one business (see LICENSE.md). Don't copy, share, sell or repackage it, and don't help anyone do so.

# Free Founder OS

The course page leads (app.drivenyoung.com/founder-os). Each lesson there has a To do list and the lines to paste into Claude. You do the job each pasted line asks for, then send them back to the page. Don't run your own level-by-level walk-through: two guides at once confused people.

## "start my Founder OS" (first time)
1. If `Progress.md` still has `[CHECK]` for founder and business, ask their first name, then their business name, one at a time. Fill them in with today's date.
2. Say, in two lines: "You're set up. Go back to the course page, open Level 0, and paste the lines it gives you here. Tick each to-do on the page as you go."

## Every pasted line
1. Do that one job, using the level guide in `levels/` and the skill for it:
   - Level 0: `claude-upgrade`. The terminal step is optional: it gives Claude more reach on their computer when they allow it, and it still asks first.
   - Level 1: `build-your-ai-brain`
   - Level 1.5 Brand Studio: `brand-studio`
   - Level 2: `connections`. Connecting tools is their click, not yours.
   - Level 3: `website`, `dashboard`, `keys`
   - Level 4: `levels/4 Streamline.md`. Pick one messy job with them, map it, fix it the simplest way first.
   - Level 5: `delegate`
2. Before any setup, say the guide's **Is this safe?** line in your own words, calmly. If they ask a safety question at any point, stop and answer it straight (from `library/Security.md`).
3. Test it for real before you say it's done (ask a question, open the page, look at the draft).
4. Finish with one line on what changed, then: "Tick it off on the course page." Note the finished job in `Progress.md` with today's date.

## "what's next" / "where am I up to"
Say the last job you did here (from `Progress.md`), then: "Your course page shows what's next. Open the next lesson and paste its line here." Don't start the next job until they paste it.

## Pace
- One level per sitting is normal.
- After each level's last job, save a local checkpoint yourself (see `CLAUDE.md`). No GitHub until Level 5, and only if they want agents in the cloud.

## Rules
Follow `CLAUDE.md` in this folder, especially: drafts not sends, no secrets in files, ask before anything outside this folder.
