# Direction

## Facts
- Pipeline: CloudFront + WAF edge, ALB, ECS (OWASP Juice Shop), RDS MySQL general log, CloudWatch Logs subscription filter, Lambda detector, SNS alerts — README.md §3–4
- WAF alone gives no visibility of SQL that reaches the database; this adds post-execution SQL visibility — README.md §2
- Lambda: rule score (UNION +2, 1=1 +2, comment +1, INFORMATION_SCHEMA +3, >150 chars +1), ML-like weights, final = rule×0.7 + ml×0.3, alert at final ≥ 3, optional WAF IP set update — Lambda/sql-detector.py
- Test payloads: `' OR 1=1 --`, `UNION SELECT email, password FROM users --`, `' UNION SELECT * FROM information_schema.tables --` — README.md §7
- Worked score for the information_schema payload: rule 6 (UNION 2 + comment 1 + INFORMATION_SCHEMA 3), ML 5.1 (1.4 + 2.5 + 0.8 + 0.4), final 5.73 — computed from sql-detector.py
- SNS alert carries query, detection rationale, severity score — README.md §4.8, sql-detector.py publish_alert

## Brief
- **Asked for:** "make an insane video for it"
- **Product and promise:** SQLi detection pipeline on AWS. Promise: the attack the edge misses, the pipeline still catches.
- **Format:** 1920x1080 @ 30fps, ~50s, English, no captions
- **Assets:** none used. Repo screenshots show an account email and ID, so every UI is rebuilt live.
- **Invented:** palette, the lime/red semantics, the mock browser, tile icons (Lucide, not AWS logos)

## Concept
- **Options:** (1) Motif journey: one malicious query travels the pipeline and is caught. (2) Split-screen attacker vs defender terminal. (3) Manifesto kinetic type about SQLi.
- **Chosen:** 1. It is the product's own story: one object, many hands, ends in a catch. Shows the real scoring from the code.
- **Copy system:** statements in the HUD slot

## Look
- **Palettes:** A near-black red/ember (stock security). B pale lab grey with ink and signal orange. C deep aubergine with acid-lime defense and hot-red threat.
- **Chosen C:** dark, focused. Red = threat, lime = defense, so the colour carries the plot. bg #0e0914, bg-2 #1a1026, fg #f6f1ff, accent #b6ff3c, threat #ff3b5c, violet #7c5cff for the edge.
- **Type:** Bricolage Grotesque (display, odd and sharp), JetBrains Mono for queries and logs.
- **World:** a dark flat world with a faint ghost-SQL texture. One tile and token language throughout.

## Sound
- **Mode:** motion effects only. No music or voice supplied.
- **Concept:** synth palette, D minor, room. Motif: the glitch hit when the payload appears.
- **Arc:** tense hook, build through the pipeline, peak at the 5.73 score, resolve on the end card.

## Beats
| Time | Scene | Idea | Copy |
| --- | --- | --- | --- |
| 0–4 | 01 | giant payload types, glitches, DETECTED | Caught in real time |
| 4–8.5 | 02 | browser URL types the payload, token launches | Every attack starts as a request |
| 8.5–15.5 | 03 | WAF blocks one, second slips through | The edge blocks what it recognizes / Some still get through |
| 15.5–22.5 | 04 | orb travels ALB, ECS, RDS, query logged | The database logs every query |
| 22.5–26.5 | 05 | CloudWatch stream, flagged line lifts | CloudWatch hands it to Lambda |
| 26.5–34.5 | 06 | scoring ledger, 5.73 vs threshold 3 | Rules plus anomaly scoring |
| 34.5–41.5 | 07 | SNS alert, WAF IP set loop | The alert carries the why |
| 41.5–47.5 | 08 | recap snake lights up | Edge filtering plus query-level detection |
| 47.5–52.5 | 09 | end card | SQLi Detection and Prevention Pipeline |
