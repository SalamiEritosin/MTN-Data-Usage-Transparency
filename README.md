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
| Risk ID | Risk Description | Likelihood	| Impact	| Mitigation Strategy |
| --- | ---------------- | -------- | --------- | --------------- |
|**RSK-01**| High-volume CDR streaming overloads OCS/billing database during peak evening hours.	| Medium	| High | Decouple analytics via asynchronous Kafka topics and hot/warm time-series storage. |
|**RSK-02**| Encrypted SNI / VPN traffic masks specific app names, causing 'Unclassified Traffic' confusion.	| High	| Medium	| Categorize encrypted flows cleanly (Encrypted / VPN / Cloud Sync) with clear device-level diagnostic tips. |
|**RSK-03**| Third-party VAS aggregators attempt to bypass consent flows.	| Medium	| High	| Enforce network-level OTP token verification in OCS before any third-party charging API succeeds. |
|**RSK-04**| False-positive outage credits triggered by localized device signal loss rather than tower downtime.	| Low	| Medium	| Correlate subscriber HLR/VLR cell IDs directly against verified NOC SNMP/alarm heartbeats. |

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

![](https://github.com/SalamiEritosin/MTN-Data-Usage-Transparency/blob/main/BPMN/AS-IS%20PROCESS.png)

<br>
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
<br>

**ROOT-CAUSE ANALYSIS TABLE**
| Findings 	| Dataset Evidence 	| Business & Customer Implication |
| --------- | ---------------- | ------------------------------- |
| **1. 4G/5G High-Bitrate Video Auto play** |	30.0% of tickets (450/1500)	| Faster 5G/4G throughput defaults social apps to 1080p/4K auto play, exhausting monthly bundles in ~3.6 days without user awareness. |
| **2. Unmetered Background App Sync & OS Updates** |	25.3% of tickets (380/1500); avg 3,702 MB unexplained device variance.	| Overnight cloud backups and app updates drain huge data blocks while users sleep, driving 'data vanished overnight' accusations. |
| **3. Silent VAS & Unsolicited Subscription**	| 17.3% of tickets (260/1500) | Unconsented third-party billing erodes subscriber trust and triggers regulatory sanctions. |
| **4. Opaque CDR Aggregation (No Traceability)** |	14.7% primary driver (220/1500); highest variance (7,248 MB).	| Without itemized session logs, CS agents cannot prove legitimacy, forcing customers to escalate to NCC 622. |
| **5. Outage-Induced Bundle Expiry** | 8.7% primary driver (130/1500); avg 131.1 mins outage per affected ticket; CSAT 1.37/5.	| Subscribers lose paid validity windows during tower downtime, amplifying perceived high cost of data. |
| **6. Hotspot / Multi-Device Tethering Spikes** | 4.0% of tickets (60/1500); avg 4,431 MB variance when tethered laptops pull desktop updates.	| Users underestimate desktop OS/browser background consumption over mobile hotspots.|

<br>
<br>

**REQUIREMENTS SPECIFICATION** <br>

**BUSINESS REQUIREMENTS**
| ID	| Business Requirement	| Priority |
| --------- | ---------------- | ------- |
| **BR-01**	| Subscribers must be able to view an itemized, timestamped breakdown of their data consumption by session and traffic category.	| High |
| **BR-02**	| Subscribers must be able to configure self-service spend limits, burn-rate alerts, and data-saving controls (background block & video cap). |	High |
| **BR-03**	| All third-party VAS subscriptions must require explicit cryptographic double opt-in and support a single-click global block. |	High |
| **BR-04**	| Data bundle validity periods must automatically extend when a subscriber's serving cell site experiences an outage exceeding 60 minutes.	| High |
| **BR-05**	| Customer Service agents must have a unified diagnostic console displaying session CDRs, VAS history, and tower outages to resolve disputes on first contact.	| High |
| **BR-06**	| Subscribers must be able to export a digitally signed CDR usage statement for independent verification or NCC 622 escalation.	| Medium |
<br>
<br>

**FUNCTIONAL REQUIREMENTS**
| ID |	Functional Requirement	| Business Link |
| ----------| -------------- | ------------ |
| **FR-01**	| Interim CDR sessions from OCS/PCRF to the Usage Ledger within 5 minutes, tagging timestamp, MB consumed, RAT (4G/5G), and DPI category (Video, Background/Cloud, Social, Browsing, Hotspot).	| BR-01 |
| **FR-02**	| Render an interactive 'Where My Data Went' receipt in MyMTN App and a top-3 drain SMS summary via *323# USSD.	| BR-01 |
| **FR-03**	| Allow subscribers to set a Daily Data Budget Cap (e.g.,500MB, 1GB) with selectable action: Alert Only or Pause.	| BR-02 |
| **FR-04**	| Provide network-level PCRF policy toggles for Background OS/App Update Blocker and Smart Video Saver (480p bitrate cap).	| BR-02 |
| **FR-05**	| Trigger an automated Push/SMS Burn-Velocity Alert when consumption exceeds 3x the user's rolling 7-day hourly baseline.	| BR-02 |
| **FR-06**	| Intercept all third-party VAS charging requests at OCS and reject any transaction lacking a valid OTP double-opt-in token; provide a global 'Block All VAS' switch.	| BR-03 |
| **FR-07**	| Correlate NOC cell-site outage alarms (> 60 mins) with HLR/VLR subscriber location logs to extend active bundle expiry by +24 hours and credit pro-rata SLA goodwill MB.	| BR-04 |
| **FR-08**	| Provide CS Agents with a Unified / Usage Console showing session CDRs, device vs. network delta, VAS logs, tower outages, and 1-click goodwill refund up to 2GB.	| BR-05 |
| **FR-09** |	Generate a SHA-256 signed PDF/CSV CDR audit report with unique Ticket ID upon customer dispute submission.	| BR-06 |
<br>
<br>

**NON-FUNCTIONAL REQUIREMENTS**
| ID | Requirement	| Category |
| ---------- | ----------- | --------- |
| **NFR-01** |	OCS charging & VAS OTP validation latency must not exceed 15 ms at the 99th percentile.	| Performance |
| **NFR-02** |	Usage Ledger API (GET /v1/usage/cdr) must respond in < 400 ms under 50,000 concurrent requests/sec.	| Scalability |
| **NFR-03** |	CDR ingestion pipeline and USSD balance/guard endpoints must maintain 99.99% availability.	| Availability |
| **NFR-04** |	All subscriber CDRs and signed dispute receipts must be encrypted at rest (AES-256) and retained for 12 months per NCC rules.	| Security & Compliance |
| **NFR-05** |	MyMTN Data Receipt and USSD flows must meet WCAG 2.1 AA contrast standards and support English, Pidgin, Yoruba, Hausa, and Igbo SMS alerts.	| Usability & Localization |
<br>
<br>

**API, INTEGRATION REQUIREMENTS & SOLUTIONS** <br>
1.	**OCS / PCRF -> Kafka CDR Event Bus (topic: mtn.ocs.cdr.v1):** Streams real-time session accounting records (msisdn, session_id, start_utc, end_utc, bytes_up, bytes_down, rat_type, dpi_app_category, cell_id) into Apache Flink for 5-minute rollups and anomaly scoring.<br>
2.	**Granular Usage Ledger API (GET /api/v1/subscribers/{msisdn}/usage-ledger):** Accepts query parameters (from, to, category, page) and returns bundle_summary, timestamped sessions[] (duration, MB, category, RAT), and unexplained_variance_flag.<br>
3.	**PCRF Policy Guard API (PATCH /api/v1/subscribers/{msisdn}/data-guard):** Accepts JSON policy payloads (daily_cap_mb, cap_action, block_bg_updates, video_saver_480p, block_all_vas) and updates subscriber PCRF profiles in < 200 ms via Diameter Gx/Sy interface.<br>
4.	**NOC Outage Correlation Webhook (POST /api/v1/network/outage-events):** Ingests verified NOC cell-site downtime events (cell_id, outage_start, outage_end, severity), queries affected active data subscribers, and invokes OCS POST /v1/bundles/extend-validity automatically.<br>
<br>
<br>

**BUSINESS RULES**<br>
•	**BRULE-01 (Validity Freeze Rule):** If a serving cell site is unavailable for >= 60 consecutive minutes, any active bundle on impacted lines automatically receives a +24-hour validity extension and 10% pro-rata data credit (capped at 1GB).<br>
<br>
•	**BRULE-02 (VAS Consent Rule):** Any third-party billing request without a cryptographic OTP verified within the preceding 120 seconds must be auto-declined with HTTP 403 CONSENT_MISSING<br>
<br>
•	**BRULE-03 (Burn-Rate Anomaly Rule):** If a subscriber consumes >= 500 MB within 15 minutes while screen/session state indicates background sync or idle tethering, trigger an immediate free SMS/Push warning.<br>
<br>
•	**BRULE-04 (First-Contact Goodwill Rule):** CS Agents are authorized to auto-credit up to 2 GB on verified first-time billing variance or outage disputes without supervisor approval.<br>
<br>
<br>

**MoSCoW PRIORITIZATION**<br>
•	**Must Have:** Session-level Usage Receipt (FR-01, FR-02), Daily Data Cap & Background/Video Controls (FR-03, FR-04), VAS Double Opt-In & Kill Switch (FR-06), Automated Outage Validity Freeze (FR-07), CS Unified 360° Diagnostic Console (FR-08).<br>
<br>
•	**Should Have:** Burn-Velocity 3x Anomaly Alerts (FR-05), Signed PDF CDR Audit Export (FR-09), Multilingual SMS Drain Summaries.<br>
<br>
•	**Could Have:** AI-powered weekly 'Bundle Optimizer' recommending cheaper social/night plans based on personal usage patterns.<br>
<br>
•	**Won't Have (This Release):** Retroactive manual recalculation of historical CDRs older than 90 days prior to platform launch.<br>
<br>
<br>
<br>


**USER STORY & ACCEPTANCE CRITERIA**
|  ID  |	User Story	| Acceptance Criteria (Given / When / Then) |
|  -------  | ----------- | ------------ |
|  **US-001**  |	As a mobile data subscriber, I want to see an itemized session breakdown of where my data went so that I can verify every megabyte deducted.	| Given a subscriber has an active data bundle and completed a data session, when they open Data Usage Receipt in MyMTN App (or dial *323#), Then they must see timestamped sessions with exact MB used, network type (4G/5G), and traffic category within 5 minutes of session end. |
|  **US-002**  |	As a cost-conscious subscriber, I want to set a daily data cap and block background updates/HD auto play so my monthly bundle does not finish prematurely.	| Given a subscriber enable Daily Cap = 500MB, Background Blocker = ON, and 480p Video Saver = ON, when their daily usage hits 500MB or an OS update attempts to run over mobile data, then background updates are blocked, video streams cap at 480p, and data pauses/throttles at 500MB with an SMS/Push alert. |
|  **US-003**  |	As a subscriber affected by a network outage, I want my bundle expiry frozen and compensated automatically so I do not lose paid data during downtime.	| Given a serving tower experiences a NOC-verified outage exceeding 60 minutes, when service is restored, then a subscriber’s active bundle validity is automatically extended by +24 hours, a goodwill MB credit is applied, and they receive a confirmation SMS. |
|  **US-004**  |	As a subscriber, I want third-party VAS deductions blocked unless I confirm via OTP so my data/airtime is never drained silently.	| Given a third-party VAS provider initiates a subscription charge on a subscriber’s line, when no OTP double opt-in token exists (or Block All VAS is ON), Then OCS must reject the charge immediately and logs a blocked attempt without deducting balance. |
|  **US-005**  |	As a CS Agent (180), I want a unified diagnostic view of a customer's CDRs, VAS, and tower outages so I can resolve depletion disputes on the first call.	| Given a customer calls 180 reporting rapid data loss, When a CS Agent enters their MSISDN in the Unified Console, Then they must see session-level usage, VAS status, and local tower outage history on one screen and can issue a 1-click goodwill credit or signed CDR receipt. |
<br>
<br>
<br>

**TO-BE PROCESS** <br>
1. Customer purchases a bundle and optionally activates Data Guard (Daily MB Cap, Background Update Blocker, 480p Video Saver, VAS Lock<br>
2. OCS / PCRF enforces policy rules in real time, blocks unauthorized VAS charges, and streams session CDRs to the Usage Ledger API<br>
3. If NOC Telemetry detects a cell-site outage > 60 mins, the Outage Shield Engine automatically freezes bundle validity (+24h) and credits SLA goodwill MB.<br>
4. Customer views live session receipts in MyMTN App or *323# USSD; if an anomaly occurs, Burn-Rate Engine alerts the user immediately.<br>
5. If Customer contacts 180, the CS Agent inspects the Unified 360° Diagnostic Console, resolves the issue with verified evidence or instant goodwill credit, and provides a signed PDF receipt—preventing NCC 622 escalation.<br>

![](https://github.com/SalamiEritosin/MTN-Data-Usage-Transparency/blob/main/BPMN/TO-BE%20PROCESS.png)
<br>

![](https://github.com/SalamiEritosin/MTN-Data-Usage-Transparency/blob/main/BPMN/DFD.png)

<br>

**PROPOSED SOLUTION**
| Component	| Purpose	| Key Capabilities | 
| ---------- | ------- | ----------- |
| **1. Granular Usage Ledger & Receipt** |	Eliminate 'no trace' data exhaustion distrust	| 5-minute CDR ingestion, app-category tagging (Video, Background, Social, Hotspot), MyMTN App receipt, *323# USSD top-3 drain SMS, SHA-256 signed PDF export. |
| **2. Data Guard & PCRF Policy Engine** | Prevent rapid unintended consumption & high spend shock |	User-defined daily MB/GB spend caps, network-level OS/App background update blocker, 480p Smart Video Saver, and 3x burn-velocity push/SMS alerts. |
| **3. VAS Cryptographic Consent Gate** |	Eliminate silent third-party deductions |	Mandatory network-level OTP double opt-in before OCS charging, single-click 'Block All Third-Party Billing' toggle, full VAS audit history. |
| **4. NOC Outage Shield & Validity Freeze** |	Compensate subscribers fairly for network outages |	Automated cell-site alarm correlation (> 60m downtime), automatic +24h bundle validity extension, pro-rata SLA goodwill MB credit, proactive SMS notification. |
| **5. CS Agent 360° Unified Diagnostic View** |	Accelerate 180 resolution & deflect NCC 622 escalations |	Single-pane view of session CDRs, device vs. network delta, VAS logs, and tower outages; 1-click goodwill credit workflow; standardized NCC audit handoff. |
<br>
<br>
<br>

![](https://github.com/SalamiEritosin/MTN-Data-Usage-Transparency/blob/main/solutions%20prototype/first.jpeg)
![](https://github.com/SalamiEritosin/MTN-Data-Usage-Transparency/blob/main/solutions%20prototype/second.jpeg)
![](https://github.com/SalamiEritosin/MTN-Data-Usage-Transparency/blob/main/solutions%20prototype/third.jpeg)

<br>

![](https://github.com/SalamiEritosin/MTN-Data-Usage-Transparency/blob/main/solutions%20prototype/Frame%2010.png)

**AGILE PRODUCT BACKLOG**
| Sprint	| Epic	| User Stories	| Priority |
| ----- | ------- | ---------- | --------- |
| **Sprint 1** |	E1: Real-Time CDR Ingestion & Usage Ledger	| US-001 (Session CDR streaming, DPI traffic tagging, Usage Ledger REST API)	| Critical |
| **Sprint 2** |	E2: Customer Transparency UI & USSD	| US-001 (MyMTN 'Where My Data Went' screen, *323# SMS drain summary, Signed PDF export)	| Critical |
| **Sprint 3** |	E3: Data Guard & VAS Consent Shield	| US-002, US-004 (Daily MB cap, Background update blocker, 480p saver, VAS OTP gate & kill switch) 3x burn-velocity push/SMS alerts	| Critical |
| **Sprint 4** |	E4: NOC Outage Validity Freeze Engine	| US-003 (NOC alarm webhook, HLR/VLR cell correlation, +24h validity extension & goodwill credit)	| High |
| **Sprint 5** |	E5: CS Agent 360° Console & Burn Alerts	| US-005 (Unified CS diagnostic dashboard, 1-click refund workflow)	| High |
<br>
<br>
<br>

**UAT TEST CASES**
| ID	| Scenario	| Precondition	| Action	| Expected Result |
| --- | --------- | ------------- | --------| --------------- |
| **UAT-001** |	Session-level usage receipt accuracy	| Subscriber has active 10GB bundle and streams 250MB video on 5G.	|Open MyMTN Data Usage Receipt 5 minutes after session ends.	| Session appears with exact timestamp, 250 MB deducted, 5G badge, and Video Streaming category. |
| **UAT-002** |	Daily data cap & background blocker enforcement |	Subscriber sets Daily Cap = 500 MB and toggles Background Update Blocker = ON.	| Trigger background OS update and browse until daily usage hits 500 MB. |	Background update traffic is blocked; at 500 MB, data throttles/pauses and SMS alert is delivered. |
| **UAT-003** |	Automated outage validity freeze & credit |	Subscriber has active bundle; serving cell site logs 75-minute NOC outage. |	NOC publishes outage restoration event to Outage Correlation API.	| Bundle expiry automatically extends by +24 hours, goodwill MB is credited, and confirmation SMS is sent. |
| **UAT-004** |	Unauthorized VAS charge rejection	| Subscriber has Block All VAS = ON (or no OTP double opt-in completed).	| Third-party VAS aggregator sends charging request to OCS.	| OCS blocks deduction (403 CONSENT_MISSING), balance remains unchanged, and attempt is logged. |
| **UAT-005** |	CS Agent 360° first-contact dispute resolution	| Subscriber calls 180 disputing rapid depletion on line with recent background sync.	| CS Agent searches MSISDN in Unified Diagnostic Console.	| Agent views session CDR breakdown, tower status, and VAS history on one screen and exports signed PDF receipt. |
<br>
<br>
<br>

**REQUIREMENT TRACEABILITY MATRIX**
| Business Requirement |	Functional Requirement	| User Story	| UAT Test Case |
| -------------------- | ------------------------ | ----------- | ------------- |
| **BR-01 (Itemized Session Usage)** | FR-01, FR-02	| US-001	| UAT-001 |
| **BR-02 (Spend Caps & Data Saver Controls)** |	FR-03, FR-04, FR-05	| US-002	| UAT-002 |
| **BR-03 (VAS Double Opt-In & Kill Switch)** | FR-06	| US-004	| UAT-004 |
| **BR-04 (Outage Validity Freeze & Credit)** |	FR-07	| US-003	| UAT-003 |
| **BR-05 (Unified CS 360° Diagnostic View)** |	FR-08	| US-005	| UAT-005 |
| **BR-06 (Signed CDR Audit Statement)** | FR-09	US-001, | US-005	| UAT-005 |
<br>
<br>
<br>


**BUSINESS KPIs TABLE**
| Business KPI |	Current Baseline (2026)	| Target Post-Implementation (6 Months) |	Measurement Source |
| ------------ | ------------------------ | ------------------------------------- | ------------------ |
| **NCC 622 Data Depletion Escalations** |	12,212 complaints (52% industry share) |	<= 4,800 complaints (-60%)	| NCC Consumer Portal & Regulatory Logs |
| **Average Perceived Monthly Bundle Longevity** |	~3.6 days (86.5 hrs in audit sample) |	>= 14 days (+280% longevity)	| OCS Bundle Lifecycle Analytics |
| **CS 180 First-Contact Resolution (FCR)** | Rate	38%	| >= 82%	| CS CRM & Unified Console Telemetry |
| **Unexplained Billing Variance Disputes** |	14.7% of depletion tickets	| < 1.0%	| Usage Ledger Audit Engine |
| **Unauthorized / Silent VAS Complaints** |	17.3% of audit tickets	| 0.0% (Eliminated)	| OCS Consent Gate Rejection Logs |
| **Outage-Impacted Lines Auto-Compensated** |	< 5% (Manual claims only)	| 100% (Outages > 60 mins)	| NOC Outage Correlation Engine |
| **Customer Satisfaction (CSAT) on Data Transparency** |	1.48 / 5.0	| >= 4.2 / 5.0	| Post-Interaction MyMTN & 180 Surveys |
<br>
<br>
<br>
<br>

**AUTHOR**

**[Eritosin Salami]**
<br>
  [Business Analyst]

- 🔗 [www.linkedin.com/in/eritosin-salami]
- 💼 [https://github.com/SalamiEritosin]
- 📧 [salamieritokede@gmail.com]

---

*Last updated: [Dec. 2026]*




