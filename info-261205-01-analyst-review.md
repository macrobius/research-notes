---
title: "INFO-261205-01: Reported ECC Attack-Cost Estimate"
subtitle: "Analyst background, collection guidance and evidentiary review"
author: "PQC Under Uncertainty | Working research programme"
date: "December 5, 2026"
geometry: margin=0.8in
fontsize: 10pt
colorlinks: true
---

**Status:** Open investigation · Working review v0.1 · Human and AI analyst audience

**Decision context:** MLS-01, MDS-01, MDS-02; H2, H3b, H6, H7; institutional hypotheses IE2 and IE4. **Evidence scope:** E105–E113. This note is an analytical briefing, not a tasking authority, accredited intelligence product, or assertion of a confirmed cryptographic break.

# 1. Executive briefing

A supplied screenshot of a Gödel Terminal item dated December 5, 2026, reports that an elliptic-curve key pair can be broken with USD 25 million or less of compute. The article attributes the estimate to a technology-company CEO, who reportedly received information from a CISO present at an NSA briefing. It claims that this CEO differs from the previous day's source. The original publication, transmission chain, and underlying mathematical claim have not been independently authenticated for this review.

The report potentially matters because it advances a concrete operational-cost allegation beyond general institutional warnings. It does not identify the curve, mathematical mechanism, success probability, cost boundary, prerequisites, or whether execution was demonstrated. The central collection objective is to resolve those ambiguities without seeking restricted attack implementations or identifying anonymous sources through unauthorized means.

The accompanying GPU comparison is arithmetically testable and implies an unusually high rental rate. This is an undercutter of the publisher's quantitative interpretation, not a refutation of the alleged attack. The estimate itself remains unverified.

**Initial disposition:** retain MLS-01 (material classical cryptanalytic progress and accelerated migration); prioritize MDS-01 (selective operational compromise) for investigation and defensive stress testing; retain MDS-02 (rapid commoditization) as a conditional escalation. H3b and H6 remain unresolved. No foundational complexity result follows from this report.

# 2. Method and analyst instructions

This review adapts the approach of Gheorghe Tecuci and colleagues: evidence in search of hypotheses, hypotheses in search of evidence, and evidentiary testing of hypotheses. Disciple-CD and Wigmore-inspired argumentation motivate recursive question decomposition and separate assessments of relevance, believability and inferential force. The identifiers, tables and workflow below are proposed working conventions, not a native Disciple-CD representation or a formally executed inference network.

For every collected item, record what was directly observed, what was asserted by a source, what was derived by the analyst, and what remains unknown. Preserve competing interpretations and provenance. Do not equate an authenticated statement with an authenticated mathematical result. Do not treat repetition by distinct intermediaries as independent evidence of the underlying claim. Record contradictory evidence and explicit collection failures.

Human and AI analysts should work from the same collection contracts. AI-generated summaries and judgments are proposed analytical outputs requiring review, not additional independent sources. Do not fabricate citations, infer confidential identities, access restricted systems, or obtain operational attack code. Use public sources and authorized high-level assessments. Do not treat these proposed directives as permission to contact sources or perform any external action.

# 3. INFO intake and intelligence question

| Field | Value |
|---|---|
| INFO identifier | INFO-261205-01 |
| Reported publication | 2026-12-05 09:57:07; timezone unspecified |
| Publisher as shown | Gödel Terminal |
| Collection medium | User-supplied screenshot, HYy0y0MaQAAViaB.webp |
| Intelligence type | Reported HUMINT mediated by commercial publication |
| Claim | ECC key compromise with USD 25 million or less of compute |
| Reported origin | NSA briefing |
| Reported transmission | CISO at briefing → CEO → Gödel → public |
| Independence | Distinct CEO claimed; information independence unestablished |
| Authentication | Screenshot content observed; original publication pending |
| Technical validation | Absent in supplied material |
| Domains | Cryptanalysis, provenance, institutional behavior, disclosure policy |

**IQ-01:** Is there a presently available capability to recover an ordinary, properly generated private key for a deployed elliptic-curve construction from its public key, at an expected computational cost of USD 25 million or less?

This is an operationalized test question, not an exact quotation or established claim. In particular, public-input recovery and expected cost are additional qualifications to be tested. A narrower outcome may still matter even if IQ-01 is not established.

**Decision supported:** determine whether MDS-01 remains a stress scenario or warrants adoption as a selected operational planning baseline. Secondary decisions concern authentication migration, hardware trust, PQC diversity, OTS + APR evidence continuity and customer assurance. No production changes are authorized by this review.

## 3.1 Subquestions

| ID | Question |
|---|---|
| SQ-01 | Is the original report authentic? |
| SQ-02 | Did the reported sources have the claimed access? |
| SQ-03 | Was the quantitative information transmitted accurately? |
| SQ-04 | Does a relevant mathematical method exist? |
| SQ-05 | Does the method affect deployed full-size parameters? |
| SQ-06 | Has practical feasibility been demonstrated? |
| SQ-07 | What exactly does the quoted cost measure? |
| SQ-08 | Is exploitation possible from public inputs without a privileged witness? |

These questions form an argument dependency structure, not eight independent votes. An authenticated publication can answer SQ-01 while leaving the remainder unresolved.

# 4. Local explanatory hypotheses

| ID | Proposition |
|---|---|
| IH01 | The estimate describes demonstrated execution against a deployed full-size ECC construction. |
| IH02 | The estimate describes a technically reviewed projection, not demonstrated execution. |
| IH03 | Material prerequisites are omitted: preprocessing, privileged information or other costs. |
| IH04 | The estimate concerns a narrower construction or parameter class than the headline suggests. |
| IH05 | A genuine quantitative estimate changed meaning during transmission. |
| IH06 | The estimate is an institutional worst-case planning assumption. |
| IH07 | The quantitative assertion is materially inaccurate. |
| IH08 | The capability predates the recent AI discoveries and was previously classified. |

These propositions overlap. IH02 can coexist with IH04; IH08 can coexist with IH01 or IH03. Do not normalize their probabilities to sum to one. IH01 and IH02 refer to the basis of the particular estimate, not whether a mathematical technique exists in any other context.

# 5. Priority intelligence requirements

P1 is the critical path for interpreting the present estimate; P2 concerns scope, history and downstream effects; P3 concerns disclosure dynamics. Priority is a proposed decision ranking, not an assessment of collection success.

| PIR (prefix PIR-INFO-) | Requirement | Priority | Related hypotheses |
|---|---|---|---|
| 01 | Demonstrated execution or projection? | P1 | IH01, IH02, IH06 |
| 02 | Identify problem, curve and parameter class. | P1 | IH01, IH04 |
| 03 | Establish cost inclusions and exclusions. | P1 | IH01, IH03, IH05 |
| 04 | Determine whether a privileged witness is necessary. | P1 | IH03, H3b |
| 05 | Establish source-chain provenance and dependence. | P1 | IH05, IH07 |
| 06 | Determine cross-construction applicability. | P2 | IH04, H2, H7 |
| 07 | Establish any earlier possession of the capability. | P2 | IH08, H6 |
| 08 | Identify unexpected defensive adjustments. | P2 | IH01, IH06 |
| 09 | Establish the basis for maturation forecasts. | P2 | MDS-02 |
| 10 | Determine relationship to managed disclosure. | P3 | IE2, IE4 |

## 5.1 Specific information requirements

| SIR | PIR suffix | Collection question |
|---|---|---|
| 01 | 01 | Was successful full-size execution observed? |
| 02 | 01 | Who produced the estimate: laboratory, NSA or later intermediary? |
| 03 | 01 | Was the estimate independently reviewed? |
| 04 | 02 | P-256, another curve or a broader family? |
| 05 | 02 | Ordinary full-strength keys or restricted instances? |
| 06 | 03 | Upper bound, expected cost or illustrative estimate? |
| 07 | 03 | Are one-time and recurring costs distinguished? |
| 08 | 03 | What success probability accompanies the figure? |
| 09 | 04 | Is nonpublic information besides the method required? |
| 10 | 05 | Is distinct source identity independently attested? |
| 11 | 05 | Do the two sources share an underlying briefing? |
| 12 | 05 | At which stage did the numerical figure enter the report? |
| 13 | 06 | Has cross-curve applicability received independent review? |
| 14 | 07 | Is authenticated dated evidence of earlier possession available? |
| 15 | 08 | Have earlier migration deadlines changed? |
| 16 | 08 | Are completed adjustments or incremental costs documented? |
| 17 | 09 | Is maturation forecast based on observed improvements or conjecture? |
| 18 | 10 | Is the reported information consistent with authorized disclosure categories? |

SIR identifiers use the prefix `SIR-`. A requirement can be partially answered; record the remaining uncertainty rather than close it by inference.

# 6. Collection directives and deliverables

All directives are proposed and initially open. Collection must remain within public or otherwise authorized sources. No directive calls for implementation of an attack, obtaining a secret witness, identifying anonymous individuals through private information, or bypassing disclosure restrictions.

| ID | Directive | Expected deliverable | PIR suffix |
|---|---|---|---|
| CD-01 | Locate original Gödel item and corrections. | Publication record, dates, revision history | 05 |
| CD-02 | Compare Dec. 4 and Dec. 5 reports. | Claim differences and source-path map | 05 |
| CD-03 | Collect public publisher clarifications. | Attributed clarification of cost and origin | 01, 03, 05 |
| CD-04 | Collect authorized review statements distinguishing execution from projection. | Capability assessment with limitations | 01 |
| CD-05 | Monitor CIRG and laboratories for high-level scope statements. | Algorithm-family comparison | 02, 06 |
| CD-06 | Collect contemporary public cloud-price references. | Audit of published cost analogy | 03 |
| CD-07 | Review published historical cryptanalytic literature. | Dated prior-art baseline | 07 |
| CD-08 | Compare informed organizations' prior and revised migration plans. | Baseline-adjusted action register | 08 |
| CD-09 | Track Bitcoin, browsers, CAs and hardware vendors. | Milestones and implementation evidence | 08 |
| CD-10 | Collect independent assessments of maturation forecasts. | Forecast premises and uncertainty | 09 |
| CD-11 | Compare official disclosures and subsequent reporting. | Disclosure-domain comparison | 10 |
| CD-12 | Record unavailable or restricted information. | Collection-gap register and reassessment triggers | All |

**First collection round:** CD-01, CD-02, CD-03 and CD-06 are relatively accessible validation tasks. CD-04 and CD-05 target the most decision-relevant technical uncertainties but may yield no additional information. CD-08 and CD-09 provide independent behavioral observations; they must distinguish prior plans, announcements, actual implementation and incurred cost. A gap is not a negative finding unless a justified expectation of observation exists.

## 6.1 Analyst return contract

Each collection return should specify: collection ID; parent PIR and SIR; source title and locator; event, publication and access dates (timezone if known); exact observed proposition or brief quotation; attribution; authentication status; information domain; source-path and possible dependency links; relevant hypothesis and premise; relevance, believability and inferential force; limitations and contradictions; recommended next action. If no source is found, document scope searched and why the question remains open. Never invent a result to complete a table.

# 7. Ground-truth and unresolved-proposition register

"Ground truth" here means a bounded proposition supported independently of the disputed claim, with its evidentiary basis explicit. It is not a blanket designation of infallibility. Institutional statements establish what an institution publicly asserted or committed to, not necessarily the underlying state of mathematics.

## 7.1 Direct artifact observations

| ID | Proposition supported by screenshot inspection |
|---|---|
| GT-01 | Supplied image contains a report attributed to Gödel Terminal. |
| GT-02 | Report alleges ECC compromise at USD 25 million or less. |
| GT-03 | Report claims a source distinct from the previous day's source. |
| GT-04 | Report describes CISO-to-CEO transmission. |
| GT-05 | Report acknowledges inability to verify the confidential algorithm. |
| GT-06 | Report compares the amount to 1,000 GPUs for ten days. |

These observations do not authenticate the original publication or the human sources.

## 7.2 Arithmetic and mathematical baseline

| ID | Proposition | Basis |
|---|---|---|
| GT-07 | 1,000 GPUs for ten days continuously equals 240,000 GPU-hours. | Arithmetic |
| GT-08 | USD 25 million divided by 240,000 GPU-hours is approximately USD 104.17 per GPU-hour. | Arithmetic |
| GT-09 | Conventional generic ECDLP algorithms have square-root group-order work scaling. | Established baseline |
| GT-10 | Hypothetical cube-root scaling for a 256-bit group gives about 85.3 work-factor bits. | Conditional arithmetic |
| GT-11 | Asymptotic complexity alone does not establish economic feasibility. | Methodological distinction |
| GT-12 | Distinct people can receive information from the same origin. | Logical observation |

The comparison can be reproduced without access to confidential cryptanalysis:

$$1000\times10\times24=240000\ \text{GPU-hours},\qquad\frac{25,000,000}{240000}\approx104.17\ \text{USD/GPU-hour}.$$

The implied price is unusually high relative to ordinary public GPU rental prices discussed in the preceding assessment. CD-06 should verify dated, like-for-like pricing, distinguishing GPU-hour from instance-hour and additional infrastructure costs. The arithmetic is established; the market comparison is provisional. The hypothetical complexity comparison is $\log_2((2^{256})^{1/3})=256/3\approx85.3$. It cannot be used to infer the actual attack exponent or convert dollars to security bits.

## 7.3 Institutional background propositions

The following are carried forward from preceding source reviews, not freshly authenticated in this conversion. Verify the exact primary document before accrediting a collection return.

| ID | Proposition | Qualification |
|---|---|---|
| GT-13 | Government agencies issued accelerated PQC guidance. | Public policy |
| GT-14 | OpenAI and Anthropic acknowledged mathematical weaknesses. | Institutional assertion |
| GT-15 | Both announced accelerated internal PQC migration. | Commitment, not completion |
| GT-16 | Joint statement withholds methods and precise chronology. | Disclosure policy |
| GT-17 | Bitcoin developers announced accelerated PQ signature proposals. | Organizational commitment |
| GT-18 | P-256 browser certificate-trust changes have been reported. | Exact primary policy reference remains outstanding |

## 7.4 Explicit unknowns

| ID | Unresolved proposition (not ground truth) |
|---|---|
| UG-01 | The quoted attack has actually been executed. |
| UG-02 | The attack concerns P-256. |
| UG-03 | All major 256-bit curves are affected. |
| UG-04 | No privileged witness is required. |
| UG-05 | All relevant prerequisites are included in the estimate. |
| UG-06 | The two CEOs possess independent technical information. |
| UG-07 | Frontier AI first discovered the capability. |
| UG-08 | The attack will become trivial soon. |
| UG-09 | The report constitutes unauthorized disclosure. |

# 8. Evidence credentials and argumentation

Assess three dimensions separately: relevance to a specified proposition; believability of the actual evidence; and inferential force given premises and competing explanations. The prior provisional Admiralty-style F3 label (source reliability not assessable, information possibly true) is not an official accreditation and must not replace these judgments.

| ID | Evidence | Relevance | Believability / inferential force |
|---|---|---|---|
| E105 | Claimed distinct CEO | High for provenance | Unresolved; weak until dependence assessed |
| E106 | CISO reportedly attended briefing | High for access | Unresolved; conditional |
| E107 | Quoted USD 25 million estimate | Very high for feasibility | Uncorroborated; potentially strong if validated |
| E108 | Implied operational capability | High | Derived, conditional on E107 semantics |
| E109 | GPU comparison | Moderate for validation | Observed content; limited force |
| E110 | Implied hourly price | High for arithmetic | Arithmetic reliable; pricing interpretation conditional |
| E111 | Speculative cube-root comparison | Moderate | Not evidence of actual complexity |
| E112 | Report acknowledges verification gap | High for accreditation | Observed content; prevents confirmation |
| E113 | Quantitative claim outside official statements | High for institutional inquiry | Conditional provenance; not proof of unauthorized disclosure |

All belong to the same reported publication cluster (proposed SC22). E108 and E110 are derived observations, not independent sources. E105–E107 require review before admission into a technical assessment. Context and validation observations must not inflate an ACH score.

## 8.1 Argument structure

The principal inference is E107 → IH01, conditional on the figure referring to actual full-size execution, credible transmission and adequate cost semantics. E105–E106 address source access and dependence; they cannot establish execution. Institutional concern supplies context, not a demonstration. E110 undercuts the publisher's analogy and potentially its quantitative interpretation; it does not directly contradict IH01. E112 records the missing verification. IH02 and IH06 challenge the interpretation of the estimate rather than necessarily its numerical accuracy.

Record separate argument relations for support, contradiction, premise dependency and undercutting. A conclusion should not inherit stronger confidence than warranted by its necessary premises. Do not mechanically multiply qualitative ratings or count correlated observations as independent confirmations.

# 9. Assumptions and tests

| ID | Assumption | Required for |
|---|---|---|
| AS-01 | Screenshot accurately reproduces original publication. | Authentication |
| AS-02 | Reported source chain is genuine. | HUMINT accreditation |
| AS-03 | CISO understood the briefing's technical meaning. | Transmission reliability |
| AS-04 | Figure survived transmission without material distortion. | Cost assessment |
| AS-05 | Estimate concerns deployed parameters. | Infrastructure relevance |
| AS-06 | Estimate concerns execution rather than projection. | IH01 |
| AS-07 | Relevant prerequisites and resources are included. | Economic interpretation |
| AS-08 | No additional privileged information is necessary. | Public-input attack |
| AS-09 | Reported capability materially influenced institutional response. | Chamley inference |
| AS-10 | Defensive costs exceed prior migration baseline. | Revealed disutility |

Initial state: unresolved unless explicitly supported by subsequent evidence. Suggested states: `unassessed`, `supported`, `contradicted`, `stipulated`, `unresolved`. Stipulations must be scoped to a scenario, not treated as findings.

## 9.1 Evidentiary tests

| ID | Potential observation | Assessment effect |
|---|---|---|
| ET-01 | Accredited statement that no full-size execution occurred | Against IH01; favors IH02 |
| ET-02 | Figure explicitly a planning worst case | Favors IH06 |
| ET-03 | Demonstrated scope confined to one construction | Favors IH04 |
| ET-04 | Privileged input requirement established | Favors IH03; relevant to H3b |
| ET-05 | Publisher corrects amount or meaning | Favors IH05 or IH07 depending on correction |
| ET-06 | Sources trace to same technical assessment | Weakens independence claim, not necessarily claim truth |
| ET-07 | Independent accredited review confirms full-size execution and cost | Strong support for IH01 |
| ET-08 | Authenticated dated evidence of earlier possession | Supports IH08 and H6 |
| ET-09 | Informed organizations unexpectedly accelerate defense | Conditional support for severity |
| ET-10 | Prior commitments and coordination explain migration | Undercuts inference from disutility |

# 10. Preliminary local ACH

The following matrix reproduces the qualitative seed judgments of the preceding review. It is an exploratory worksheet, not an aggregate score. Rows describe claims or contextual observations at their stated evidentiary status; compatible does not mean confirmed. U marks unassessed/insufficient information; N marks assessed nondiagnostic; C means compatible; T means in tension; C* means conditional compatibility. In a software implementation, distinguish insufficient evidence from missing judgment explicitly. In particular, the disputed cost row is in tension with IH07 only **if its accuracy is established**; do not score this row as if established.

| Observation | IH01 | IH02 | IH03 | IH04 | IH05 | IH06 | IH07 | IH08 |
|---|---|---|---|---|---|---|---|---|
| Reported cost | C | C | C | C | C | C | T* | C |
| Claimed briefing access | C | C | C | C | C | C | U | C |
| No execution details | U | C | C | C | C | C | C | U |
| GPU cost discrepancy | N | N | N | N | C | N | C | N |
| Government reassurance | C* | C | C | C | N | C | N | N |
| Accelerated migration | C | C | C | C | N | C | N | C |
| No historical evidence | N | N | N | N | N | N | N | U |

T* indicates conditional tension. The primary result is low discriminating power across the local hypotheses. Preserve the matrix for analyst review; do not automatically rank hypotheses by compatibility counts.

# 11. Green–Chamley and institutional analysis

The same INFO dot supports three distinct investigations. Green's research-effort framework asks whether the alleged figure reflects discovery, verification, maturation or execution. A technical projection is not a demonstrated attack. Chamley's social learning framework asks whether defensive actions reveal updated private assessments. Costs caused by coordination, regulation or existing commitments do not establish independent knowledge. Institutional analysis asks whether the report is a residual observation outside the managed public disclosure process; this does not establish a leak or unauthorized disclosure.

The reported pathway is NSA briefing → CISO → CEO → Gödel publication → public observation. Distinct CEO identity, distinct briefing, distinct discovery and independent verification are separate properties. IE2 (coordination of defensive action) and IE4 (managed disclosure) can coexist with informal reporting. A technically false report can still be informative about communication dynamics; a true one can be economically nondiagnostic if the defensive response was already planned.

## 11.1 Collection value

| Opportunity | Diagnostic value | Feasibility (provisional) |
|---|---|---|
| Original publication authentication | Moderate | High |
| Execution versus projection clarification | Very high | Moderate–low |
| Affected construction identification | Very high | Moderate |
| Independent high-level technical review | Very high | Low |
| Public-price analogy audit | High for reporting; low for capability | High |
| Historical possession documentation | High for H6 | Low |
| Observable migration implementation | Moderate | High |
| Information-source independence | High | Low |

Prioritize expected decision value, feasibility, timeliness and expected reliability together, rather than diagnosticity alone. These are qualitative priorities, not calibrated collection probabilities. Do not infer an attack budget or feasibility threshold from the unverified cost assertion.

# 12. Cognitive assistant implementation guidance

| Entity | Role |
|---|---|
| InfoDot | Original observation and collection context |
| IntelligenceQuestion / SubQuestion | Principal problem and decomposition |
| Hypothesis | Candidate proposition and scope |
| PIR / SIR / CollectionDirective | Requirements and proposed collection |
| GroundTruth / Unknown | Bounded established and unresolved propositions |
| Evidence / EvidenceCredential | Observation, relevance, believability, force |
| Assumption | Explicit premise and state |
| ArgumentNode / ArgumentEdge | Inference structure and typed relations |
| SourcePath | Reported transmission and dependence |
| EvidentiaryTest | Potential discriminator and expected effect |
| AssessmentRun | Versioned judgments and admission policy |
| DecisionLink | Scenario and engineering decision relationship |

The argumentation layer complements the existing normalized ACH fixture. A matrix cell expresses a comparative judgment, whereas the argument graph identifies its premises, source dependence and potential defeaters. Preserve stable identifiers, separate event dates from publication and assessment dates, and record new judgments without silently overwriting the previous assessment. This is a software design proposal, not a modification to the CSV fixture or an APR registration.

## 12.1 Mixed-initiative workflow and handoff

1. Register INFO and separate claims from direct observations.
2. Generate local hypotheses and decompose questions.
3. Generate collection tasks and expected discriminating results.
4. Collect permitted evidence and assess credentials; record negative searches and gaps.
5. Update premise states and argument relations; review conditional judgments and source dependence.
6. Reassess ACH and decision implications; retain earlier versions.
7. Return a short analyst report, updated collection backlog and explicit limitations. Generate new hypotheses or questions when findings warrant them.

**Completion criteria for an analyst round:** every attempted directive has a documented outcome; evidence locators and source status are recorded; missing items remain open; derived claims are distinguished from observations; the assessment states what changed and why. The investigation itself need not close until sufficient accredited information exists. If evidence remains insufficient, retain the current scenario baseline and specify the next highest-value collection opportunity.

# 13. Initial disposition and reference material

The current claim is potentially decision-relevant but unverified. Mathematical scope, public-input reproducibility, cost semantics, execution, provenance and independent source access are unresolved. MLS-01 is retained; MDS-01 merits further collection and defensive stress testing, not automatic promotion. H3b/H6 and the institutional equilibrium remain separate open questions. No numerical posterior is assigned.

**Source basis and limitations:** this note consolidates the immediately preceding INFO-dot analysis and the supplied Gödel screenshot. It does not perform a new external source investigation. The earlier contextual references below are starting points for analyst verification; their inclusion does not imply new authentication. The original report URL is still a collection gap. The original CSV fixture and earlier notes are unchanged.

- Tecuci et al., *Intelligence Analysis as Discovery of Evidence, Hypotheses, and Arguments*, [Cambridge University Press](https://www.cambridge.org/core/books/intelligence-analysis-as-discovery-of-evidence-hypotheses-and-arguments/DA94BFE2790A48EADA63911BA9FDBCEC). Methodological background.
- [OpenAI–Anthropic joint statement, December 5](https://www.anthropic.com/news/joint-statement-cryptography). Institutional background.
- [NSA immediate transition advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/). Public policy baseline.
- [CIRG statement](https://cirg.org/statements/1/). Separate published lattice research context.
- [Bitcoin developer joint statement](https://www.dci.mit.edu/posts/cory-fields-signs-joint-statement-on-post-quantum-signature-prioritization). Migration milestone.
- [Neil Madden, Is elliptic curve crypto broken?](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/). Prior discussion of speculative complexity; verify during collection.
- Companion internal notes: *Strategic Cryptographic Assessment* (Dec. 4); *Convergence on ECC, Divergence on Foundational Complexity* (Dec. 5); *ACH Data Model and Design Review* (Dec. 5); *Revealed Disutility and Cryptographic Civil Defense* (Dec. 3).

**Analyst takeaway:** transform a potentially important but ambiguous report into a tractable evidence problem. The goal is to resolve the meaning and provenance of the claim, not to presume its truth or disprove it by default.
