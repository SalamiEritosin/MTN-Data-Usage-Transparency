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
|RSK-01	| High-volume CDR streaming overloads OCS/billing database during peak evening hours.	| Medium	| High | Decouple analytics via asynchronous Kafka topics and hot/warm time-series storage. |
| RSK-02	| Encrypted SNI / VPN traffic masks specific app names, causing 'Unclassified Traffic' confusion.	| High	| Medium	| Categorize encrypted flows cleanly (Encrypted / VPN / Cloud Sync) with clear device-level diagnostic tips. |
| RSK-03	| Third-party VAS aggregators attempt to bypass consent flows.	| Medium	| High	| Enforce network-level OTP token verification in OCS before any third-party charging API succeeds. |
| RSK-04	| False-positive outage credits triggered by localized device signal loss rather than tower downtime.	| Low	| Medium	| Correlate subscriber HLR/VLR cell IDs directly against verified NOC SNMP/alarm heartbeats. |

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



