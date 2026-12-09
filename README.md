# Event Manager AI — PromptWars

Plan any event with three AI agents working as a team:

- **🧠 Mastermind** — breaks the event down into workstreams and assigns each one.
- **🐎 Workhorse** — builds the schedule, costs the budget and writes the checklist.
- **😈 Devil's Advocate** — audits the draft plan, flags real mistakes (short lead time, thin catering budget, venue capacity…) and sends faulty work back for rework.

Enter the event type, date, budget and guest count — the pipeline runs live in the browser and produces:

- a day-of **schedule** (timeline),
- a **budget split** that always sums to your budget exactly, to the cent,
- a **checklist** you can tick off.

## How the three agents work

- **Mastermind** decomposes the event by type (wedding, birthday, corporate, conference, baby shower, graduation, product launch, family reunion) into workstreams and assigns each one.
- **Workhorse** builds the schedule from the event template, splits the budget with a largest-remainder method so the total always equals the input budget to the cent, and writes the checklist.
- **Devil's Advocate** audits the draft against rules computed from that specific plan — short lead time (under 7 days), catering under $30 per person, 150+ guests vs. venue capacity, high per-person spend with thin contingency, idle gaps of 75+ minutes, back-to-back segments under 30 minutes, contingency under 6%, a missing photo moment (golden-hour for social events, press wall for conferences), and no weather backup for outdoor events. Each finding is fixed for real (times moved, money re-allocated, items added) and listed on the results page with before/after.

## Assumptions

- Budget splits are planning estimates per event type, not vendor quotes; the per-person catering benchmark is $30 and the contingency standard is 5–10%.
- Sunset is estimated by month (winter ~17:00, spring/autumn ~18:00, summer ~19:00) to place the golden-hour photo session.
- Schedule times are planning blocks, not vendor-confirmed timings. All computation happens in the browser; no data leaves the device.

## Run it

Open `index.html` in any browser, or visit the deployed site:

**https://zymphotography.github.io/promptwars-event-manager-ai/**

100% client-side — a single static HTML file, no build step, no backend, no data leaves your browser.

## PromptWars

Built for the PromptWars hackathon (2026-12-09) — theme: **event manager ai**.
