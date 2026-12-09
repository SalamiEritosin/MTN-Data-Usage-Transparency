# MTN-Data-Usage-Transparency
Data Usage Transparency, Billing Integrity & Outage Protection.<br> 
End-to-End Business Requirements Document (BRD), Root-Cause Audit, Process Models, API Architecture, Agile Backlog, UAT Suite &amp; KPI Framework

<br>

**PROJECT OVERVIEW** <br>
Project Shield & Clarity is a strategic customer-experience, billing-transparency, and network-resilience initiative designed for MTN Nigeria's mobile data operations. Following 2026 tariff adjustments and accelerated 4G/5G adoption across MTN's 100M+ subscriber base, customer complaints regarding unexplained rapid data exhaustion, high perceived cost per megabyte, and uncompensated network outages escalated sharply, with MTN accounting for 52% (12,212 of 23,396) of all formal data depletion complaints logged with the Nigerian Communications Commission (NCC) in H1 2026. While MTN's 'Data on Trial' town halls attributed fast depletion to high-bitrate video streaming and background app updates, subscribers lack itemized usage traceability and outage fairness mechanisms. This project closes that gap through real-time session metering, self-service spend guardrails, cryptographic VAS consent enforcement, and automated outage validity protection.

<br>

**BUSINESS PROBLEM STATEMENT** <br>
MTN subscribers experience rapid, untraceable exhaustion of purchased mobile data bundles alongside frequent 4G/5G service outages and slow first-line support resolution. Because customers receive only opaque summary balances without session-level attribution, self-service burn controls, or automatic bundle validity freezes during network downtime, they perceive systemic overbilling (‘data theft’), resulting in:<br>
•	Severe brand distrust and public backlash across social media and consumer forums.<br>
•	Elevated subscriber churn and mobile number porting to competing operators.<br>
•	Surging inbound support volume on the 180 call center and social care queues with low first-contact resolution.<br>
•	Heightened regulatory scrutiny and formal complaint escalations via the NCC 622 consumer portal.<br>

<br>
<br>

**BUSINESS OBJECTIVES** <br> 
1.	**Transparency & Trust:** Deliver accurate session-level data usage attribution ('Where My Data Went') across MyMTN App and USSD (*323#) within 5 minutes of session closure. <br>
2.	**Spend & Burn-Rate Control:** Empower subscribers with real-time burn-rate alerts, daily MB/GB spend caps, and background/video data-saver controls to extend perceived bundle longevity by at least 30%.<br>
3.	**Outage Fairness & SLA Protection:** Automatically freeze data bundle validity timers and issue pro-rata SLA goodwill credits when serving cell-site outages exceed 60 consecutive minutes.<br>
4.	**Billing Integrity & Zero Silent VAS:** Enforce cryptographic double opt-in for all Value-Added Services (VAS) and third-party deductions, eliminating unauthorized data and airtime drains.<br>
5.	**Support & Regulatory Deflection:** Reduce data-depletion-related 180 call center tickets by 45% and NCC 622 escalations by 60% within 6 months post-launch.<br>

<br>
<br>

**PROJECT SCOPE** <br>
•	Real-time Call Detail Record (CDR) aggregation and app-category metering pipeline from Online Charging System (OCS) / Policy & Charging Rule Function (PCRF).<br>
•	Customer-facing itemized usage ledger, daily data caps, background update blocker toggle, and 480p smart video saver in MyMTN App and USSD (*312# / *323#).<br>
•	Automated Network Operation Center (NOC) outage correlation engine triggering bundle validity extension (+24h) and pro-rata SLA goodwill credits.<br>
•	Unified CS Agent 360° Billing, VAS, and Tower Outage Diagnostic Console with 1-click goodwill credit and signed PDF export.<br>
•	Cryptographic double opt-in gateway and single-click VAS kill switch.<br>

<br>
<br>

**OUT OF SCOPE** <br>
•	Core radio access network (RAN) hardware rollout or physical fiber tower construction.<br>
•	Wholesale revision of NCC-approved base data tariff pricing tiers.<br>
•	Enterprise/corporate leased-line SLA contracts (postpaid M2M/enterprise custom SLAs).<br>

<br>
<br>

**PROJECT ASSUMPTIONS** <br>
•	OCS/PCRF nodes already log session start/stop timestamps, byte counts, and Server Name Indication (SNI) / Deep Packet Inspection (DPI) traffic categories that can be streamed via Kafka without degrading charging          latency. <br>
•	NCC Quality of Service (QoS) Business Rules and Consumer Code of Practice remain the governing regulatory baseline.<br>
•	Subscribers have access to either the MyMTN smartphone app or USSD/SMS channels on feature phones. <br>

<br>
<br>

**CONSTRAINTS** <br>
•	Latency Constraint: Real-time charging interception and VAS OTP verification must add < 15 ms to packet data protocol (PDP) context establishment.<br>
•	Regulatory Retention Constraint (Storage & infrastructure burden): Dispute audit logs must retain immutable CDR records for a minimum of 12 months per NCC audit guidelines.<br>
•	Scale Constraint: Architecture must sustain peak concurrency across 100M+ active lines and 57M+ active data users.<br>

<br>
<br>

**RISK**
| Risk ID	| Risk Description | Likelihood	| Impact	| Mitigation Strategy |
| --------- | ---------------- | -------- | --------- | --------------- |
| **RSK-01**	| High-volume CDR streaming overloads OCS/billing database during peak evening hours.	| Medium	| High | Decouple analytics via asynchronous Kafka topics and hot/warm time-series storage. |
| **RSK-02**	| Encrypted SNI / VPN traffic masks specific app names, causing 'Unclassified Traffic' confusion.	| High	| Medium	| Categorize encrypted flows cleanly (Encrypted / VPN / Cloud Sync) with clear device-level diagnostic tips. |
| **RSK-03**	| Third-party VAS aggregators attempt to bypass consent flows.	| Medium	| High	| Enforce network-level OTP token verification in OCS before any third-party charging API succeeds. |
| **RSK-04**	| False-positive outage credits triggered by localized device signal loss rather than tower downtime.	| Low	| Medium	| Correlate subscriber HLR/VLR cell IDs directly against verified NOC SNMP/alarm heartbeats. |

<br>
<br>

**SUCCESS CRITERIA** <br>
•	95%+ of active data subscribers can view itemized session consumption within 5 minutes of usage.<br>
•	0 confirmed incidents of single-click/silent VAS activation without double opt-in OTP verification.<br>
•	100% of verified cell-site outages > 60 minutes trigger automated validity extensions within 15 minutes of restoration.<br>
•	First-Contact Resolution (FCR) on 180 data depletion inquiries increases from 38% to > 82%.<br>

<br>
<br>

**STAKEHOLDER NEEDS & ELICITATION PLAN** <br>
| Stakeholder	| Information to Elicit	| Techniques	| Sample Elicitation Questions |
| ------------- | ------------------- | ---------------------- | ---------------------- |
| **Sponsor**	| Strategic business objectives, success KPIs, budget boundaries, regulatory urgency, and executive risk tolerance.	| Executive Interviews, Steering Committee Briefings, Document Analysis. | "What primary business and NCC compliance outcomes must Project Shield & Clarity achieve at launch to be considered a success?" |
| **Product Management**	| Feature prioritization across MyMTN App and *323# USSD, Data Guard control rules, MVP scope boundaries, and roadmap trade-offs.	| Requirements Workshops, Prototyping/Wireframe Reviews.	| "Which Data Guard controls and itemized usage views are mandatory across both MyMTN App and *323# USSD?" |
| **Network Engineering**	| Core Net constraints (OCS, PCRF, DPI/SNI, HLR/VLR), NOC outage verification (> 60 minutes), SNMP telemetry, and inline latency thresholds (< 15 ms p99).	| Technical Architecture Workshops, SME Interviews, Interface & Telemetry Analysis.	| "How do we verify a true cell-site outage exceeding 60 minutes via NOC/SNMP telemetry without introducing blocking latency on live OCS/PCRF sessions?" |
| **Software Engineering**	| API/event contracts, asynchronous Kafka decoupling design, database partitioning under peak evening CDR volume, and integration dependencies.	| Technical Design Reviews, System Interface Analysis	| "What Kafka topic partitioning, batching, and fallback mechanisms are required to prevent peak evening CDR streaming from overloading downstream databases?" |
| **Billing & Charging**	| Real-time bundle deduction rules, CDR ingestion stability, usage ledger accuracy, and bundle validity/credit adjustment workflows.	| Document Analysis, Structured Interviews	| " What percentage of disputed deductions stem from third-party VAS renewals, and what credit cap can agents auto-approve? |
| **Customer Experience**	| Self-service journey pain points, plain-language SNI/DPI traffic categorization, outage notification clarity, and friction-free Data Guard UX.	| Customer Journey Mapping	| "How should encrypted or unclassified mobile data traffic be labeled in MyMTN App and *323# so subscribers understand their usage without confusion?" |
| **Customer Service**	| 180 contact-center lookup needs, peak-hour complaint drivers, dispute/NCC 622 evidence requirements, and outage credit visibility for agents.	| Observation, Focus Groups.	| "What exact session, VAS consent, and outage details do 180 agents need on a single screen to resolve unexplained data depletion calls on first contact?" |
| **Marketing**	| Customer messaging guidelines, educational framing for Data Guard and usage transparency, and alignment with active data bundle promotions.	| Stakeholder Interviews, Workshops.	| "How should we communicate Data Guard controls and proactive outage extensions so customers view them as trust-building transparency rather than service restrictions?" |
| **Finance**	| Revenue assurance guardrails, thresholds to prevent false-positive outage credits from localized device signal loss, and adjustment audit controls.	| SME Interviews, Financial Threshold & Leakage Analysis, Control Sign-Off Reviews.	| "What verification rules and financial caps are needed on automated outage credits to prevent revenue leakage from localized handset dead spots?" |
| **Data Analytics**	| Asynchronous Kafka event schemas, SNI/DPI enrichment logic, 5-minute itemized usage visibility SLA, and executive KPI reporting definitions.	| Data Mapping & Schema Workshops	| "Which CDR and session attributes must be published to Kafka topics so itemized usage receipts populate within 5 minutes and feed KPI dashboards?" |
| **Legal/Compliance** |	Mandatory NCC retention periods for billing, VAS OTP consent logs, NCC 622 dispute audit trails, and consumer protection rules. |	Regulatory & Policy Document Analysis, Compliance Audits. |	"What exact retention duration, immutability, and audit log fields are legally required for VAS consent records and NCC 622 dispute trails?" |
| **Retail Data Subscribers**	| Real-world frustration with sudden data depletion, unwanted VAS deductions, lack of itemized usage clarity, and unfair outage experiences.	| Complaint Ticket Trend Analysis, survey	| "When your data bundle drops faster than expected, what specific usage breakdown or control would immediately give you clarity and confidence?" |

<br>
<br>

**RACI MATRIX** <br>
Legend: R = Responsible | A = Accountable | C = Consulted | I = Informed<br>
| Project Activity 	| Sponsor	| Product Mgt | Network Eng | Software Eng |	Billing & Charging	| CX	| CS | Mktg	| Finance	| Data Analytics | Legal | Customers |
| --------------- | --- | ---- | ---- | ---- | ----- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| **Project Scope & Budget Sign-Off**	| A |	R	| C	| C	| C	| C	| C	| I	| C	| I	| C	| I |
| **Data Guard & Usage Transparency Requirements**	| I	| A/R |	C	| C	| C	| R	| C	| I	| I	| C	| C	| C |
| **Core Net Policy, DPI/SNI & NOC Outage Rules (> 60m)**	| I	| C	| A/R	| C	| C	| I	| C	| I	| C	| C	| I	| I |
| **Asynchronous Kafka Streaming & CDR Pipeline Build**	| I	| C |	C	| A/R	| C	| I	| I	| I	| I	| R	| I	| I |
| **OCS / Billing Ledger & Peak CDR Load Mitigation** | I	| C	| C	| R	| A/R |	I	| I	| I	| C	| C	| I	| I |
| **MyMTN App & *323# Self-Service UI/UX Delivery***	| I	| A	| I	| R	| I	| R	| C	| C	| I	| I	| I	| C |
| **180 Agent Tools & NCC 622 Dispute Workflow** | I	| C	| I	| R |	C	| C	| A/R |	I	| C	| I	| C	| I |
| **Outage Credit & +24h Validity Guardrails (Anti-False-Positive)** |	C	| C	| R |	C	| R	| I	| C	| I |	A	| C	| C	| I |
| **NCC Retention, VAS Consent & Audit Compliance** |	I	| C	| C	| C	| C	| I	| C	| I	| C	| C	| A/R	| I |
| **Customer Launch Comms & Usage Education**	| I |	C	| I	| I	| I	| C	| C	| A/R	| I	| I	| C	| I |

<br>
<br>

**AS-IS PROCESS** <br>
1. Customer purchases a data bundle (e.g., 10GB Monthly) via USSD or MyMTN App and uses mobile data across 4G/5G.<br>
2. Network/OCS deducts megabytes in real time without alerting the user to high-bitrate video autoplay, OS background sync, or silent VAS renewals; bundle validity timer continues running even during regional tower outages.<br>
3. Customer receives a sudden 'Data Exhausted' SMS with no itemized breakdown, dials 180 or posts complaints on social media.<br>
4. CS Agent views only total bundle purchase and zero-balance timestamp (no granular CDR trace), delivers a scripted explanation ('check background apps'), and closes the ticket without evidence.<br>
5. Customer remains dissatisfied, logs an escalation via NCC 622, or ports out to a competitor.<br>

<br>
<br>

**GAP ANALYSIS TABLE**
|Dimension	| Current State (As-Is)	| Desired State (To-Be)	| Identified Gap |
| ----------------------- | ----------------- | ------------------- | ----------------- |
| **Usage Traceability**	| Subscribers see only aggregate remaining MB/GB; zero session or app-level breakdown.	| Timestamped, session-by-session itemized usage receipt ('Where My Data Went') via App & USSD.	| Lack of real-time CDR aggregation API and user-facing usage ledger. |
| **Burn-Rate & Spend Control**	| Only generic 80% and 100% exhaustion SMS alerts; no user-set daily caps or background blocks.	| Configurable daily MB/GB spend caps, burn-velocity alerts, background update blocker, and 480p video saver.	| No policy-control (PCRF) subscriber self-service rules engine. |
| **Outage Fairness**	| Bundle validity clock counts down during cell-site outages; manual/rare compensation.	| Automated NOC outage correlation freezes bundle expiry and grants pro-rata SLA bonus MB.	| Disconnected NOC tower alarm telemetry and OCS validity management. |
| **VAS & Third-Party Billing**	| Legacy single-click web banners allow unintended VAS subscriptions that drain balance.	| Mandatory network-level OTP double opt-in and 1-click 'Block All Third-Party Billing' toggle.	| Missing cryptographic consent validation gate in OCS charging flow. |
| **CS & NCC Dispute Handling**	| Agents lack granular session logs, leading to scripted denials and high NCC 622 escalations.	| Unified 360° Agent Console with instant CDR audit, 1-click dispute refund, and signed PDF export.	| Siloed billing, VAS, and network outage tools in CS CRM. |

<br>
<br>

**5 WHYs & ROOT-CAUSE ANALYSIS**<br>
**5 Whys Diagnostic Chain**<br>
•	**Why 1:** Why are MTN customers complaining en masse and escalating to the NCC (622)? <br>
Because their newly purchased data bundles exhaust far faster than expected, leaving them feeling overcharged or defrauded.<br>
<br>
•	**Why 2:** Why do bundles exhaust faster than customers expect? <br>
Because 4G/5G high-bitrate video auto play (30.0%), unmetered OS/cloud background syncs (25.3%), and silent VAS deductions (17.3%) consume gigabytes within hours, while network outages waste validity days (8.7%).<br>
<br>
•	**Why 3:** Why don't customers realize or stop these high-drain activities before their bundle hits zero? <br>
Because MTN provides no real-time burn-velocity warnings, no daily MB spend caps, and no network-level controls to block background updates or throttle HD video auto play.<br>
<br>
•	**Why 4:** Why do customers blame MTN for 'data theft' even when consumption came from their own device?<br>
Because MTN's billing systems expose zero session-level transparency (14.7% pure traceability gap) and CS agents respond with generic scripts rather than verifiable, timestamped usage receipts.<br>
<br>
•	**Why 5 (Root Cause):** Architectural disconnect between core network charging (OCS/PCRF/NOC) and customer-facing transparency, leaving subscribers blind to session-level consumption, unprotected against silent VAS/background drains, and uncompensated during network outages.<br>

<br>



