# Job Radar — India + remote job-finding dashboard

A single-file, offline-capable HTML dashboard built from 451 bookmarked posts on X.
Live data probed 18 Dec 2026: **77,418 openings across 7 Indian cities**, plus the
remote layer, tool pricing, and four step-by-step playbooks.

## What is inside

- Ranked city chart (Bangalore, Mumbai, Delhi NCR, Hyderabad, Pune, Gurugram, Chennai)
  with office / hybrid / remote mini-stacks per city and a live detail panel
- Animated radar sweep with clickable blips synced to the chart
- Schematic bubble map, OpeningsFirst Pune-fresher spotlight
- Backdoor deep-dive (three front doors, one engine), Jev jobs API, Hunter.io, Fanout, AI Hero
- 60-second router wizard, 5-line founder-email generator, ⌘K command palette
- Four playbooks with saved mission-progress checklists, dark/light theme

## Deploy

Static site, no build step. Cloudflare Pages:

```bash
npx wrangler pages deploy . --project-name job-radar
```

## Source library

The full 451-post research file lives outside this repo (`x-job-resources.md`).
Counts move daily — open the board for today's numbers.
