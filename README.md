# CongestionCommander — Demo Video Script (5–6 min)

Target runtime **~5:35**. Built from the live Demo Handoff Report (23 Jun 2026). Every number
below is a confirmed on-screen value. Narration (SAY) is verbatim; tighten to taste.

---

## Before you record
- **Restart the frontend** (`pnpm dev` in `frontend/`) — the repo was reset earlier, so the running
  build may be stale.
- Browser window **1440 wide**, light theme, bookmarks bar hidden, no extensions visible.
- **Pre-load the Analyst map ~5s before recording that beat** — tiles + dots take 2–3s.
- Station selector on **"All stations"** for all city-wide beats.
- Have the two AI questions copy-pasteable so typing is fast.

## Honesty guardrails (do NOT do on camera)
- Do **not** claim a live Gi*/LISA significance layer, an Emerging Hot Spot layer, or a live
  backtest drill-down — those APIs aren't built; the landing-page numbers (81%, 58) are precomputed.
  Cite them as "from our held-out evaluation," do not click into them.
- Efficiency-gap (43 zones) is **API-only** — keep it off camera.
- Say "**~95%** coverage." The card reads 95.1%; don't also say 95.5%.
- PCIS appears on two scales (0–100 in the hotspot list, 0–1 in the priority table). Keep the
  hotspot list as **PCIS**, the priority table as **CHR** — never cross them in narration.
- Betweenness is a **topological proxy** — we have no traffic-flow sensors. Frame it as "the share
  of shortest paths through a segment," never as measured flow.
- The What-If Simulator **projects, it doesn't promise** — no enforcement-outcome data exists to
  calibrate it. Frame as a transparent scenario tool, not a guaranteed result.
- **ASTraM** is BTP's own platform (not a competitor — safe to name). Say "ASTraM-ready / sits
  alongside it." Do **not** claim live integration — ASTraM has no public API.

---

## Beat 1 — Cold open: the problem  ·  0:00–0:30
**SCREEN:** Start on `/`. Hold hero 3s, then slow-scroll to the proof numbers (95.1% / 81% / 298K / 58).
**SAY:**
> "Bengaluru is the second-most congested city on earth — seventy-four percent on the TomTom index
> — and a large, fixable share of that is illegal street parking. The traffic police log nearly
> three hundred thousand violations a year, but they have no way to know which ones actually choke
> traffic, or where to send patrols first. That's the gap we built CongestionCommander to close —
> and in our held-out evaluation, the top ten percent of zones carry eighty-one percent of next
> month's congestion impact."

## Beat 2 — The map: volume is not impact  ·  0:30–1:10
**SCREEN:** Click **Launch Dashboard** → **Analyst** (pre-loaded). Show the color-coded zones; let the
red central cluster read. Glance at the PCIS-tier counts in the sidebar.
**SAY:**
> "Here's every zone in the city, scored by our Parking Congestion Impact Score — PCIS. Red is
> critical. The core idea: volume is not impact. A zone ranks high not because it has the most
> tickets, but because it sits where a blockage does the most damage — we measure that with
> road-network betweenness, the share of the city's shortest paths that run through each segment.
> And the five factors behind the score aren't hand-tuned — their weights are derived from the data
> itself, and the ranking holds when we stress-test them. Four hundred sixty-four active hotspots,
> three hundred seventeen of them critical."

## Beat 3 — Drill in: a forecast as a range  ·  1:10–1:45
**SCREEN:** Right panel "Hotspots — Top 50 by PCIS" → click **City Market Circle** (PCIS 55, 9,186
violations). The Violation Forecast chart with the shaded CI band appears.
**SAY:**
> "Click any hotspot and we forecast its violations for the next twelve hours — but we never show a
> single number. We show a range: a shaded band. Telling a commander to 'expect forty-five' is a
> false promise. 'Expect forty-two to forty-eight' is honest — and it's something you can actually
> plan two patrols or three around."

## Beat 4 — The differentiator: calibrated uncertainty  ·  1:45–2:10
**SCREEN:** Scroll the Analyst right panel to the **Model Calibration** card (95.1% coverage, ±15.6).
**SAY:**
> "And here's why you can trust that band. Ninety-five percent empirical coverage: on held-out data,
> the true count landed inside our interval ninety-five percent of the time — a distribution-free
> guarantee, from conformal prediction. We checked the field; no comparable parking tool ships
> calibrated uncertainty. This is the edge."

## Beat 5 — Commander view: when to deploy  ·  2:10–2:50
**SCREEN:** Switch to **Commander**. Let the 6 KPI tiles read for a beat, then scroll to the
**When to deploy** heatmap. Point at the Sunday 10:00 cell.
**SAY:**
> "Step into the commander's seat. One screen: recoverable congestion hours, active hotspots,
> today's load. Then the question every duty officer asks — when do I deploy? The single busiest
> hour is Sunday, ten a.m. — over six thousand violations. The eight-to-noon shift alone is
> thirty-nine percent of the entire week. You don't spread patrols evenly. You concentrate them here."

## Beat 6 — Why targeting pays: Gini  ·  2:50–3:15
**SCREEN:** Scroll to **Zone concentration** (Lorenz curve, Gini 0.85, top-decile 75.9%).
**SAY:**
> "And concentrate in space, too. This Lorenz curve gives a Gini of point-eight-five — the busiest
> ten percent of eight hundred zones produce seventy-six percent of all violations. Enforcement
> spread thin wastes itself. That's the entire targeting argument, in one chart."

## Beat 7 — From ranking to decision: priority + what-if  ·  3:15–4:05
**SCREEN:** Scroll to the **Enforcement Priority** table (Rank 1: Kempe Gowda Circle, CHR 13.3, 12 min).
Then the **What-If Simulator**: Upparpet, +2 units, 1 week → run → +36.1%, 95% CI 21–51%.
**SAY:**
> "So where, exactly? The system ranks every zone by Congestion Hours Recovered per patrol — Kempe
> Gowda Circle tops it: over thirteen hours of congestion recoverable, twelve minutes away. And
> before you commit a single unit, you can test the call. Add two patrols to Upparpet for a week —
> the model projects a thirty-six percent gain in that station's recoverable hours, with a confidence
> range of twenty-one to fifty-one. It's a transparent scenario tool: anchored to the diminishing-
> returns curve from hot-spot policing research, and honest that it's projecting, not promising."

## Beat 8 — The officer's route  ·  4:05–4:35
**SCREEN:** Switch to **Patrol**. Show the route on the map + the numbered stop list (Shivajinagar,
5 stops, 60 min, 12-min dwell each).
**SAY:**
> "For the officer on the ground, it becomes a route. Five stops, sixty minutes, twelve minutes at
> each — and that dwell isn't guessed; it's the Koper curve, the hot-spot policing finding that
> deterrence peaks around eleven to fifteen minutes a visit. The stops aren't nearest-neighbor
> either — selecting and sequencing them together is an NP-hard orienteering problem, solved to
> recover the most congestion inside one shift."

## Beat 9 — Ask it anything (grounded + honest)  ·  4:35–5:15
**SCREEN:** Open **AI Assistant**. Show the provider selector (Groq cloud / local oMLX).
Q1 — type: **"Why is City Market Circle a top hotspot?"** → wait for the grounded answer + "Sources:
hotspot_engine, zone_stats · Confidence: high".
Q2 (optional, the honesty beat) — type a real-time question it must refuse, e.g.
**"How many violations happened in Electronic City last night?"**
**SAY:**
> "Finally — a commander who doesn't want to read dashboards can just ask. It pulls the real drivers
> for that exact zone and cites its sources. It runs on the cloud by default, or fully offline and
> on-premise, so police data never leaves the building. And ask it something the data can't support
> — it refuses, instead of inventing. For a government buyer, that restraint is the feature."

## Beat 10 — Close  ·  5:15–5:45
**SCREEN:** Return to `/` (or hold the AI panel).
**SAY:**
> "BTP already runs ASTraM for macro traffic — and ASTraM still lists smart parking as future work.
> This is that missing module. It scales across all fifty-five stations, and it turns three hundred
> thousand violations and eight hundred zones into one patrol shift that's targeted, calibrated, and
> honest about what it doesn't know. That's CongestionCommander."

---

## Source lines for Q&A (defensible, from the research corpus)
- **#2 / 74%** congestion — TomTom Traffic Index.
- **Betweenness** as flow-disruption proxy — Tu et al. 2025 (length-weighted edge BC, local cutoff);
  honest caveat: topological proxy, no flow sensors.
- **CRITIC** weights + sensitivity (Spearman ~0.97 vs expert, 500 perturbations) — OECD/JRC composite-
  indicator handbook; defuses "why these weights."
- **Conformal** coverage ~0.955 (split-conformal) — distribution-free; verified no code-read peer in
  the field ships calibrated uncertainty.
- **81% / impact-PEI ~0.95 / NDCG ~0.98** — held-out enforcement-ranking backtest (PAI/PEI, the
  predictive-policing standard, Springer 2023).
- **Koper curve** — Koper 1995, revisited 2024–25: hot-spot deterrence optimal 11–15 min/visit.
- **Orienteering Problem** — NP-hard select-and-route under a shift budget; solved with OR-Tools.
- **ASTraM** — BTP's live macro-traffic platform; lists smart parking as "future-ready, not yet
  adopted." We complement it; no public API, so "ASTraM-ready," not "integrated."

## Cut-to-5:00 option
Drop Beat 6 (fold one line — "Gini point-eight-five, ten percent of zones, seventy-six percent of
violations" — into the end of Beat 5) and skip the Beat 9 refusal question. Lands ~4:55.

## On-screen numbers used (all live-confirmed)
464 hotspots · 317 critical · 1,976/day · PCIS 55 (City Market Circle) · 95.1% coverage / ±15.6 ·
Sun 10:00 = 6,363 · 08–12 = 39% · Gini 0.85 / 75.9% / 802 zones · CHR 13.3 (Kempe Gowda Circle) ·
what-if +36.1% (CI 21–51%) · patrol 5 stops / 60 min / 12-min dwell · 298K records.
