# Enterprise AI Adoption Radar

A daily POC for an AI Center of Excellence: how enterprises across industries are implementing and adopting AI, including emerging trends and new developments.

## What it does
- Every morning, collects enterprise AI implementation/adoption news from free sources (GDELT DOC API — free for any use with credit; no key).
- Scores each story: real production deployment or announcement? Scale? Measured result? Industry? Governance angle?
- Publishes a simple-English briefing page: what happened, why it matters, value for the CoE, one POC idea, one line to say in the meeting.
- Keeps an archive by date, so trends are visible over weeks.

## How the daily update works
1. A scheduled agent run (Muse, ~7:30am IST) researches the last 24–72 hours across industries.
2. It writes `data/YYYY-MM-DD.json` and updates `data/latest.json` in this repository.
3. GitHub Pages serves `index.html`, which reads `data/latest.json` — so the public page shows the new briefing every morning with no server and no hosting cost.

## Honest limits
- GitHub Pages is static: the page displays data; the intelligence runs in the scheduled agent, not on GitHub.
- Free news APIs give headlines/metadata; summaries are written by the agent from sources, with links back to publishers.
- Vendor claims and survey self-reports are labelled as such; measured results are marked separately.

## Roadmap
- Industry filters and trend charts from the archive.
- AgentTrust check on every source before publishing (Allow / Review / Deny + audit record).
- Client version: private deployment, client industries only, paid model API or local model.
