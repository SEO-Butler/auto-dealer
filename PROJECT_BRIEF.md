# Vehicle Dealer Automation Blueprint (Holistic, ROI-driven)

## 1) Executive summary

Build a unified growth & operations stack that **captures every lead**, **qualifies & routes instantly**, and **closes the loop** from marketing → sales → finance → delivery → after-sales. Use **n8n** as the orchestration spine, a **single Customer & Vehicle Profile** as the source of truth, and LLMs for triage, enrichment, and personalized messaging. The result: faster “speed-to-lead”, higher test-drive/show rates, tighter finance throughput, and measurable uplift in repeat sales & services—**with dashboards that prove ROI**.

---

## 2) Reference architecture (tool-agnostic but n8n-first)

**Flow:** Ingest → Normalize/Deduplicate → Enrich → Score/Route → Engage (WA/SMS/Email/Voice) → CRM/Tasks → Finance/Service Ops → Feedback/NPS → Analytics.

**Suggested stack**

* **Orchestration:** n8n (all connectors + custom nodes).
* **Data hub:** Postgres (or Firestore if you prefer serverless), with a light **CDP schema**.
* **Messaging:** WhatsApp Business API (conversation templates), Email (SES/SendGrid), optional SMS.
* **Voice:** VAPI/voice agent for call-back & pre-qualification.
* **Docs/OCR:** file intake + AI extraction (IDs, payslips, bank statements).
* **LLMs (Anthropic/OpenAI):** intent classification, entity extraction, summarization, lead scoring hints, reply drafts, routing tags, NPS/sentiment, document QA.
* **Media:** FFmpeg workers for image/video compositions; object storage (MinIO/S3) + CDN.
* **Web:** Dealer site + SEO, vehicle landing pages, RSVP microsites, vCards, QR endpoints.
* **Dashboards:** Metabase/Superset or Looker Studio on the warehouse.
* **Governance:** consent registry, audit logs, role-based access, error queues (dead-letter), idempotency keys.

---

## 3) Core modules (what it does → how it works → KPIs → ROI lever)

| Area                         | Purpose                                                                                                          | Triggers & Automations (n8n)                                                                                                                            | KPIs                                                  | ROI Lever                        |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- | -------------------------------- |
| **Omni-lead capture**        | Catch 100% of leads from FB/IG/Ads, website, WA, walk-ins, events, phone                                         | Webhooks from FB Lead Ads, site forms, WA keywords, kiosk QR; **normalize + dedupe (phone/email)**; create **Lead** + **Interaction**; auto-consent log | Lead capture rate, duplicates avoided, speed-to-lead  | No-lead-left-behind              |
| **LLM triage**               | Classify intent (buy/sell/service/parts/finance), extract entities (brand/model/year/budget/location), sentiment | LLM prompt: label & extract → add tags & confidence → route                                                                                             | Routing accuracy, first-message personalization score | Better conversions via relevance |
| **Lead enrichment**          | Fill gaps legally (name, employer, location)                                                                     | Append from first-party history; lawful enrichment APIs; LinkedIn/Google **only if TOS-compliant**                                                      | Enrichment coverage, % contactable                    | Higher reach rates               |
| **Scoring & routing**        | Prioritize by urgency/fit; send to right team/outlet                                                             | Rule+ML score (budget, stock match, proximity, past interactions); assign owner; SLA timers                                                             | SLA compliance, contact rate, show rate               | Work the best leads first        |
| **WhatsApp concierge**       | Instant, personalized replies 24/7                                                                               | Welcome + 3 quick-reply chips (Book test drive / Finance options / Speak to agent); human-handover on intent or low confidence                          | Time-to-first-response, self-serve resolution         | Faster cycles, less manual       |
| **Test-drive booking**       | Book, confirm, remind, collect testimonial                                                                       | Slot finder → WA confirmation → reminder T-24h/T-2h → arrival check-in QR → post-drive NPS & quote request                                              | Booking rate, show rate, drive→quote %, drive→sale %  | Moves people to lot              |
| **Finance pre-check**        | Accelerate approvals                                                                                             | WA doc checklist → secure upload → OCR/LLM extraction → red-flag checks → pack to underwriter; **equity checker** for existing clients                  | Time to completeness, approval rate, fallout reasons  | Deals approved faster            |
| **Trade-in & equity mining** | Proactive upgrade offers                                                                                         | VIN decode, mileage estimator, settlement fetch (where allowed); **breakeven forecast**; trigger “time-to-upgrade” campaigns                            | Equity opportunities found, upgrade response rate     | Repeat sales engine              |
| **After-sales service**      | Book, track, upsell                                                                                              | WA “Book Service” flow; live status updates; post-service NPS; accessories offers                                                                       | Service bookings, NPS, upsell rate                    | Service margin lift              |
| **Referrals & kickbacks**    | Turn customers into scouts                                                                                       | vCard/QR “Refer a friend”; unique codes; payout workflow; leaderboard                                                                                   | Referral volume, CVR, CAC↓                            | Low-cost acquisition             |
| **Mall activations**         | Scan → info → lead → report                                                                                      | Per-vehicle QR → WA keyword replies w/ spec sheet & media; geo/time stamped; auto post-event report                                                     | Scans→Leads→Bookings, best vehicles/locations         | Proves event ROI                 |
| **Digital signage / kiosks** | In-store conversion                                                                                              | Pull live stock; tap to WA; scan to save brochure; queue display                                                                                        | Interactions, QR scans, handovers                     | Convert footfall                 |
| **Social media quick-post**  | Keep content flowing                                                                                             | n8n task → image/video composition (logo/text), auto-UTM links; schedule; auto-comment keyword triggers                                                 | Post velocity, CTR, lead origination                  | Top-of-funnel volume             |
| **NPS & reputation**         | Close the loop                                                                                                   | WA NPS after sale/service; route Detractors to manager; auto-request public review from Promoters                                                       | NPS, review velocity, recovery time                   | Retention & brand moat           |
| **Territory & brand ops**    | National footprint control                                                                                       | Territory rules (distance, capacity), brand expertise flags; load balancing; override console                                                           | Fair routing, outlet conversion                       | Scale & governance               |
| **Reporting & ops**          | Evidence for MD                                                                                                  | Daily pipeline, SLA breaches, cohort LTV, channel CAC, equity pool, finance bottlenecks                                                                 | Board-ready metrics, trend clarity                    | Confident decisions              |

---

## 4) Unified data model (minimum viable CDP)

**Entities**

* **Person**(person_id, name, phones[], emails[], consent[], location, language, tags[])
* **Vehicle**(vehicle_id, VIN, make, model, year, variant, mileage, price, condition, stock_status, media[], attributes JSON)
* **Lead**(lead_id, person_id, source, channel, captured_at, intent, priority, owner, status, score, notes)
* **Interaction**(interaction_id, lead_id/person_id, channel, direction, text_summary, sentiment, transcript_url, ts)
* **Opportunity**(opp_id, lead_id, vehicle_id, stage, est_value, probability, next_action, close_date)
* **TestDrive**(td_id, vehicle_id, person_id, slot, outlet, outcome, feedback)
* **FinanceApp**(fa_id, person_id, employer, income, docs[], status, reasons[])
* **TradeIn**(ti_id, vehicle_id (customer), appraisal, offer, delta_to_equity)
* **ServiceCase**(case_id, person_id, vehicle_id, booking, status, promised_time, upsells[])
* **Referral**(ref_id, referrer_person_id, referred_person_id, reward_status)
* **Consent**(consent_id, person_id, purpose, channel, granted_at, source, expiry)
* **Event/Activation**(event_id, name, location, dates, qr_codes[], results)

**Identity resolution:** phone (E.164) + email + WA id + FB lead id; fuzzy name + prior device fingerprint if available.
**Audit & privacy:** immutable consent log, purpose-bound processing, right-to-be-forgotten job.

---

## 5) Lead lifecycle playbooks (concrete n8n flows)

1. **FB Lead → Sale**

* Webhook → **Normalize/Dedupe** → LLM classify/extract → Score & **Route** (owner, outlet) → **WA instant reply** (chips: *Test drive*, *Finance*, *Talk to agent*) → create **Tasks & SLA** → escalate if no reply in 5 min → dashboard event.

2. **QR Vehicle (mall/shop) → Details → Test drive**

* Scan → WA keyword with vehicle code → send **specs + images + price + “Book drive” CTA** → capture preferences → create **Lead + Interaction** → schedule & reminders → post-drive NPS → auto send **quote/finance** if positive.

3. **Finance pre-check**

* WA “Apply” → checklist → upload → OCR/LLM extract & validate → **completeness score** → underwriter packet + webhook → status notifications → reasons feedback loop to marketing.

4. **Equity mining**

* Nightly job: financed customers → settlement/mileage estimator → **breakeven month** predictor → if within 3–6 months, send WA “Upgrade options” with 2–3 stock matches → book valuation day → track accept/decline.

5. **Post-service NPS & review**

* Case closed → WA NPS → Detractor → create **hot ticket** for manager callback; Promoter → direct to **Google/Facebook review** with vehicle/outlet-tagged link.

6. **Referral engine**

* After sale → WA “Refer a friend” → generate unique link/QR → log referral, payout workflow → leaderboard badge back to referrer.

---

## 6) LLM use (practical & safe)

* **Classification & extraction:** intent, product attributes, budget, location from free-text.
* **Summaries & reply drafts:** human can approve; auto-fallback for off-hours.
* **Scoring hints:** combine with rules (stock availability, outlet distance).
* **Document QA:** check missing pages, expiry, mismatched names.
* **Sentiment & NPS text mining:** route save-churn cases.
* **Knowledge bot:** brand-agnostic answers (service intervals, warranty guidance), with **retrieval from your curated KB**; cite sources to agents.

---

## 7) KPIs that convince an analytical MD

**Acquisition**

* Lead capture rate (by channel), **Speed-to-lead** (median seconds), contact rate, MQL→SQL %, CAC per channel, cost per booked test drive.

**Sales**

* Test-drive booking rate, **Show rate**, test-drive→quote %, quote→sale %, days-to-close, margin per sale, equity-upgrade rate.

**Finance**

* Time-to-complete docs, approval rate, fallout causes, bank turnaround time.

**After-sales**

* NPS (sale & service), repeat service rate, accessories attach rate.

**Ops**

* SLA breaches by outlet/agent, routing fairness, lead aging, data completeness.

**Attribution**

* UTM-based revenue by source, event ROI (mall activations), referral LTV vs paid LTV.

---

## 8) Governance, compliance, and risk

* **Consent & purpose** recorded at capture; granular (marketing, service, finance).
* **Opt-out** honored across channels; suppression lists in n8n nodes.
* **PII & docs**: encrypted at rest; signed URLs; least-privilege access.
* **LLM safety:** no raw PII in prompts unless necessary; mask where possible; log prompts/outputs.
* **API resilience:** retries, exponential backoff, circuit breakers; dead-letter queues; idempotency keys.
* **Brand-agnostic support:** knowledge base covers brands you don’t service; route service queries to correct external providers (reduce reputational risk).

---

## 9) 90-day rollout (fastest path to ROI)

**Days 0–30 (Foundations & quick wins)**

* Stand up data hub & identity graph; FB/Website/WA capture; **instant WA concierge**; dedupe + SLA routing; initial dashboard (speed-to-lead, contact rate).

**Days 31–60 (Conversion levers)**

* Test-drive booking flow + reminders; finance pre-check intake; NPS loops; referral engine; first mall-activation kit (QRs, replies, reporting).

**Days 61–90 (Scale & proof)**

* Equity mining; voice pre-qual calls; digital signage/kiosk WA-handoff; territory load-balancing; executive dashboard with CAC, CVR, margin, and event ROI.

---

## 10) What you might be overlooking

* **Stock→Lead matching engine:** alert agents when new stock matches old leads.
* **Price-drop / new-arrival alerts** per saved preference.
* **Abandoned VDP watcher:** WA nudge when someone views a vehicle page and leaves (with consent).
* **Accessories/warranty attach** at sale & service checkout.
* **Parts e-commerce** low-friction flow linked to WA questions.
* **Competitor price intelligence** (only via compliant sources).
* **Agent assist panel:** one-screen 360 profile + LLM “next best action”.
* **QA & coaching:** score agent conversations; surface best practices.

---

## 11) ROI framing (how this pays for itself)

* **+10–30%** increase in contact & show rates from instant WA + SLA discipline.
* **+5–15%** lift in close rate from structured test-drive & finance pre-check.
* **+5–12%** incremental sales from equity mining & referrals.
* **Service revenue** lift via reminders and upsell prompts.
* **Operational savings:** fewer manual handoffs, less lead leakage, faster approvals.
  *Dashboards will attribute revenue to each module so the MD sees payback month by month.*

---

## 12) Implementation assets I can deliver next (no waiting, ready to build)

* n8n blueprints: **FB Lead → WA Concierge**, **Test-Drive Booking**, **Finance Intake OCR**, **Equity Mining**, **NPS & Review**, **Referral Engine**, **Mall Activation QR pack**.
* SQL/Firestore schemas + idempotent upsert patterns.
* WA message templates (marketing, service, finance).
* FFmpeg presets for social compositions (image/video).
* Executive dashboard spec (tables, metrics, drill-downs).

---

If you want, I’ll tailor this into a **board-ready one-pager** plus a **90-day Gantt** and the first **three n8n workflows** as JSON exports so you can deploy immediately.
