# CampusDesk | Multilingual Complaint Routing

**Code Fuzion 2026 · Lovely Professional University · 24-hour hackathon · M1 (Moderate)**

[Open hosted demo](https://hinglish-complaint-router.netlify.app/) · [Portfolio](https://souravgupta.vercel.app/#projects) · [GitHub profile README](../../README.md)

## Executive summary

CampusDesk is a service-desk prototype that converts campus complaints in English, Hinglish and romanised Punjabi into structured tickets. It predicts the responsible department, extracts the reported location, prioritizes urgency and flags uncertain results for staff review.

## Try the demo

1. In **New complaint**, select the **English**, **Hinglish** or **Punjabi** sample to prefill the form.
2. Select **Route complaint** to see the predicted department, location and urgency in **Latest result**.
3. Try the **Unclear** sample and check **Ticket queues** for the review workflow.

The hosted page was verified to load on 28 November 2026.

## Business problem and requirements

The official M1 challenge, organized by Student Organisation Vizion Forge, required six department categories, location extraction, confidence-based human review, at least 75% department accuracy on unseen complaints, and per-complaint cost and latency reporting. The 75% target is a challenge requirement, not a confirmed judge score.

## Solution and process

1. Accept a free-text complaint.
2. Normalize text and rank departments using weighted multilingual rules, phrase context, negation/healthy mentions and explicit causes.
3. Extract block, floor and room when explicitly present; infer urgency from distinct cues.
4. Return a predicted department, heuristic confidence and an explanation. Send weak or conflicting predictions to a human review queue (72% heuristic threshold).
5. Let staff assign or resolve tickets and retain the original prediction for auditability.

Departments: Plumbing, Electrical, Wi-Fi, Mess, Academic and Other.

## Architecture

- JavaScript rule-based text classifier; no runtime LLM or external API.
- Responsive HTML/CSS/JavaScript interface.
- Static Netlify demo stores tickets in the current browser; it is not a shared campus database.
- Separate local Node.js HTTP API with SQLite persistence for a shared prototype queue.
- Node test runner and labeled synthetic complaint benchmarks.

## Evaluation

The supplied source was rerun on Node.js 22.16.0 on 24 November 2026. All eight automated tests passed, including a server restart/persistence test and human-review behavior.

| Known synthetic benchmark | Correct / total | Accuracy | Rerun p95 classifier latency |
| --- | ---: | ---: | ---: |
| Standard | 54/54 | 100% | 0.8892 ms |
| Challenge | 36/36 | 100% | 1.7413 ms |
| Context | 54/54 | 100% | 0.6691 ms |
| Additional vocabulary | 36/36 | 100% | 3.7406 ms |
| Combined | 180/180 | 100% | Not pooled |

These are regression datasets used during development, not independent unseen judge data. All 180 benchmark cases had a single intended category; tests separately cover ambiguous inputs. Latency is environment-specific classifier time, not network or end-to-end service time. External API spend is INR 0 per complaint; hosting and hardware costs are excluded.

## Business analytics relevance

- Translate stakeholder pain points into measurable classification, coverage and latency metrics.
- Design an operational workflow with human escalation and ticket lifecycle controls.
- Evaluate classification via labeled data, confusion matrices and language-level accuracy.
- Proposed production metrics: misrouting rate, time to assignment, resolution SLA, review rate and recurrence by location. No live operational impact or savings have been measured.

## Limitations and next steps

The rule-based score is not a calibrated probability. Unseen dialects, ambiguous multi-issue reports and spelling variants require broader independent evaluation. A production service needs authentication, authorization, privacy and retention policies, monitoring, and campus-user validation.

## Source history and release readiness

The supplied Git bundle was verified with Git's integrity checks: seven original commits, 43 unique historical file blobs (41 text, two binary), and no matching common credential, private key, email, Indian mobile or 12-digit identifier patterns in historical text. No environment, key or SQLite database files were tracked. The two current image assets had no EXIF tags. This targeted scan is not a security certification.

A separate history-preserving source package contains one additional documentation commit and retains all seven original commit hashes. The source repository is private. A public source release depends on team and asset permissions.

The local shared API is intended for synthetic data in a controlled environment. Public deployment requires access controls.

## Attribution

Sourav Gupta’s participation in Code Fuzion is documented by a certificate dated 20 November 2026. [View participation certificate (PDF)](https://souravgupta.vercel.app/credentials/experience/code-fuzion-participation-certificate.pdf)

Individual contribution breakdown, teammates and competition ranking have not been independently established. The original project README declares ChatGPT/Codex assistance for prompt analysis, implementation and synthetic tests. No award or solo authorship is claimed.

Source: supplied CampusDesk project archive and official Code Fuzion 2026 M1 problem statement (pp. 1–2). Source code and original Git history remain in the supplied archive; this page documents the project rather than republishing team code.
