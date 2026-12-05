---
title: 'Strategic Cryptographic Assessment: Most Likely and Most Dangerous Supported Scenarios'
subtitle: 'PQC Under Uncertainty | Companion research note'
date: 'December 4, 2026'
geometry: margin=0.85in
fontsize: 11pt
colorlinks: true
linkcolor: blue
urlcolor: blue
---

## Executive assessment

This note consolidates the preceding December 4 assessment without assuming that P-256 has been broken. It distinguishes the most likely scenario (MLS) from the most dangerous scenario with substantial supporting indications (MDS). The latter is a stress-test envelope, not a claim that every component has been established. No calibrated probabilities are assigned.

| Dimension | MLS-01 | MDS-01 |
|---|---|---|
| Mathematical development | Significant classical public-key cryptanalysis, probably involving ECC | A substantial ECC advance with possible cross-curve consequences |
| Feasibility | Security margins reduced; execution cost unknown | Selective state-level exploitation potentially feasible |
| Scope | P-256 a leading candidate, not confirmed | P-256 and potentially other 256-bit groups |
| RSA | No demonstrated new compromise | Separate factoring advance possible, not required |
| PQC | Principal migration destination | Further structured-lattice research complicates assurance |
| Consequences | Accelerated modernization | Compressed reconstruction of digital trust |

The most dangerous conceivable scenarios are not necessarily supported scenarios. Neither $P=NP$, $P=BQP$, universal ECC failure nor a general hash-function break belongs in the immediate baseline. A provenance shock remains a separate high-consequence contingency.

## 1. Evidence and accreditation

The preceding investigation identified three especially useful developments: Mozilla's reported classical-cryptanalysis assessment and defensive assumption concerning selected high-value targets; Google's announced March 15, 2027 P-256 CA distrust deadline; and CIRG's November 30 assessment of the published structured-lattice work. These observations are carried forward from that investigation, not freshly authenticated in this conversion. The precise browser policy scope and implementation status should be checked against primary announcements before operational decisions.

| Observation | Evidentiary treatment | Implication |
|---|---|---|
| NSA/CISA acknowledge private discoveries | Official attribution | Distinct cryptographic concern |
| FT separates trigger from lattice publication | Sourced reporting | Multiple research tracks |
| Mozilla identifies classical cryptanalysis | Institutional assessment, not proof | Classical threat plausible |
| Chrome P-256 CA distrust plan | Reported concrete policy | Algorithm-specific adjustment |
| Mozilla P-384 fallback preference | Reported engineering plan | Broader ECC precaution |
| Schneier's P-256 report | Attributed unnamed source | Specific candidate |
| Drake's ECDLP report | Source-attributed claim | Possible general mechanism |
| Shkreli practical-break report | Weak, correlated rumor | Investigative lead only |
| OpenAI-associated denial of $P=BQP$ | Reported denial; primary authentication incomplete | Exclude claim from baseline |
| CIRG lattice assessment | Published assessment | Parallel PQC assurance concern |

Institutional assessments and journalism may share briefings. Independent decisions are additional behavioral observations, not necessarily independent mathematical corroboration. No public proof, concrete attack cost or verified full-size practical attack is established by this note.

## 2. MLS-01: selective classical advance and accelerated migration

A frontier research programme has reportedly produced significant classical cryptanalytic progress affecting at least one deployed public-key cryptosystem. ECC is a leading candidate, with P-256 receiving particular attention. The result may materially lower accepted security margins without making widespread exploitation economical. Separately, published quantum advances against structured lattices raise longer-term uncertainty over successor algorithms.

| Property | Working assessment |
|---|---|
| Classical advance | Strong support for broad claim |
| P-256 implicated | Substantial indications, no public proof |
| Practical key recovery | Unresolved |
| General ECDLP improvement | Plausible |
| Polynomial-time ECDLP | Insufficient evidence |
| Practical RSA-2048 break | Reported evidence weighs against |
| $P=BQP$ | Not supported as a current discovery |
| Practical ML-KEM or ML-DSA break | Not established |
| General hash break | No specific supporting evidence |

Operationally, this is security-margin deterioration combined with migration debt. Expected responses include accelerated certificate replacement, interim classical parameter review, hybrid PQ key establishment, PQ authentication and hardware trust-anchor assessment. Managed transition remains possible, but some equipment and credentials may require premature retirement.

The broad ACH interpretation is $H_2+H_4+H_5+H_1$: classical cryptanalysis as candidate trigger, migration latency as an amplifier, multiple discoveries as a possibility, and the separately published lattice concern. H6 (prior private knowledge), H3b (exclusive witness-dependent capability) and H7 (accidental construction-specific weakness) remain unresolved alternatives or refinements. The notation denotes a composite narrative, not arithmetic or independent events.

## 3. MDS-01: selective operational ECC compromise and compressed transition

Use this scenario for resilience testing: some affected systems may already be vulnerable to well-resourced actors, and mathematical maturation may outrun defensive deployment. Mozilla's reported defensive assumption supports including this possibility in planning; it does not verify actual exploitation. Wider cross-curve effects and compound PQC weakness are conditional escalation branches with weaker evidence.

| Pressure | Potential consequence |
|---|---|
| Material ECC weakness | Existing authorization loses assurance |
| Selective practical capability | High-value systems exposed before mass exploitation |
| Authentication migration | Certificates, passkeys, firmware and identities must change |
| Hardware and institutional latency | Replacement cannot be completed universally at once |
| Successor uncertainty | Further lattice research may require additional migration |
| Historical signature weakness | Independent prior-existence evidence becomes important |

The dangerous conjunction is not a universal complexity collapse. It is a reduced attack margin, continuing mathematical advances and slow replacement. Stress testing should include recovery and continuity when a classical interim algorithm must itself be retired. Current NIST PQC standards are not assumed practically broken.

## 4. MDS-P: separate provenance contingency

Exposure of a previously exclusive capability or deliberate subversion could cause institutional disruption even without general exploitability. Under H3b, a privileged witness may remain inaccessible despite public demonstration of the mechanism. Under H6, disclosure of a general private method may instead erode informational exclusivity.

| Dimension | MDS-01 | MDS-P |
|---|---|---|
| Failure | Computational security | Provenance and institutional trust |
| Scarcity | Computational resources | Privileged witness |
| Publication | May facilitate exploitation | May reveal asymmetry without recovery |
| Response | Replace algorithms | Replace algorithms and review provenance |
| International consequence | Shared technical problem | Potential dispute over trust relationships |

Historical precedents and coherent mechanisms do not establish a contemporary trapdoor. MDS-P should be retained as a high-consequence contingency, not promoted to the evidence-supported MDS baseline.

## 5. Scenario support landscape

| Scenario | Qualitative support | Conditional severity |
|---|---|---|
| S1 Material classical advance | Strong | High |
| S2 P-256-specific material weakness | Moderate | High |
| S3 General 256-bit ECC advance | Moderate | Very high |
| S4 Selective state-level feasibility | Limited to moderate | Very high |
| S5 Private mathematics rediscovered | Limited | High |
| S6 Exclusive trapdoor exposure | Limited | Potentially extreme |
| S7 Concurrent practical ECC/PQC failure | Limited | Extreme |
| S8 Foundational complexity collapse | Very weak; reported denial | Variable to extreme |

These ordinal judgments are analytical assessments, not probabilities. The scenarios overlap. In particular, support for a defensive assumption must not be confused with evidence of a demonstrated attack.

## 6. Green framework: attack maturation versus migration latency

Let $W_j(t)$ denote estimated concrete attack work under the best method available to the specified adversary. Define

$$b_j(t)=\log_2 W_j(t),\qquad \Delta b_j=b_j(t_1)-b_j(t_0).$$

The initial discovery shock is distinct from subsequent deterioration, represented where differentiable by

$$g_j(t)=-\frac{db_j(t)}{dt}.$$

This is an extension of the discovery--maturation--execution interpretation of Green's framework, rather than a calibrated result from his whitepaper. The relevant quantity is estimated attainable work, not an observed intrinsic hardness constant. Memory, communication, preprocessing, success probability and access to the method also affect feasibility.

For a simple linear sensitivity exercise, use $b(t)=b_0-gt$, with adversary threshold $b_A$, positive erosion rate $g$ and migration latency $T_M$. Then

$$T_A=\max\{0,(b_0-b_A)/g\},\qquad M=T_A-T_M.$$

A positive margin $M$ means the modeled migration completes before the selected feasibility threshold. A negative margin indicates a planning shortfall. This is not a prediction: mathematical discoveries are irregular, and the threshold itself may change.

| Illustrative input | Value |
|---|---:|
| Initial revised margin $b_0$ | 105 bits |
| Erosion $g$ | 5 bits/year |
| Adversary threshold $b_A$ | 80 bits |
| Migration latency $T_M$ | 4 years |
| Time to threshold $T_A$ | 5 years |
| Migration safety margin $M$ | 1 year |

Sensitivity: at 10 bits/year with other inputs unchanged, the threshold arrives in 2.5 years and the margin is -1.5 years. These values preserve the preceding interactive example as a static illustration, not a measured attack estimate.

## 7. Chamley and cryptographic civil defense

The public consequences of classified assessments are partly observable even where technical capabilities remain secret. In a Chamley-style social-learning model, revised actions may reveal changed beliefs. In the Cold War civil-defense analogy, procurement, continuity preparations and infrastructure hardening form an observable perimeter around the classified core.

| Observer | Reported action | Interpretation |
|---|---|---|
| Google | P-256 CA distrust deadline | Specific trust-layer adjustment |
| Mozilla | Classical fallback changes | Broader ECC precaution |
| Mozilla | Authentication migration assessment | Recognition of identity exposure |
| NSA | Accelerated PQC guidance | Changed planning requirements |
| AI laboratories | Reported research restrictions | Concern about further discovery or disclosure |
| Markets | Price reactions | Uncertainty; weak mathematical diagnosticity |

Measure incremental disutility against the pre-event baseline, not the entire migration budget. Record announcements separately from implemented changes, actual spending, opportunity costs and stranded assets. Shared briefings, regulation, liability and informational cascades can explain correlated decisions. Persistence after the reported foundational-rumor correction would be informative but not conclusive.

### Evidence ledger additions

| ID | Observation | Qualification |
|---|---|---|
| E66 | Mozilla identifies classical progress | Institutional assessment |
| E67 | Mozilla adopts selective state-level feasibility assumption | Planning assumption, not demonstrated attack |
| E68 | Chrome announces March 15, 2027 CA distrust deadline | Monitor exact scope and implementation |
| E69 | Mozilla promotes P-384 in classical fallback | Reported engineering preference |
| E70 | FT reports government-requested research restrictions | Sourced report; verify independently |
| E71 | Social-media mirrors corroborate denial screenshot | Reproduction is not independent authentication |

Preserve prior evidence and corrections append-only. These identifiers continue the existing research ledger; they do not imply new independent validation.

## 8. Prompt Neurons: planning and stress tests

Use MLS-01 for ordinary planning and MDS-01 for assurance stress testing. These are proposed activities, not authorization for production changes.

| Component | MLS posture | MDS test objective |
|---|---|---|
| SSH | Inventory keys and hybrid support | Replace authentication without loss of access |
| TLS | Inventory chains and algorithms | Emergency trust-chain migration |
| GPG | Separate signing and encryption profiles | Replace vulnerable identity mechanisms |
| Tailscale | Review supplier capabilities | Alternative secure administration |
| Hardware appliances | Inventory fixed dependencies | Recover when trust mechanisms are retired |
| Authentik / Vault | Evaluate dependencies | Replace credentials and anchors |
| APR | Maintain digest/signature agility | Verify evidence without retired signatures |
| OTS | Retain Bitcoin anchoring | Verify historical checkpoints across forks |
| Private Merkle logs | Continue development | Independent witnesses and alternate anchors |
| Evidence packages | Portable verification | Maintain auditability through migration |

OTS + APR separates content integrity, authorization and proof of prior existence. General ECC failure would not automatically invalidate hash commitments, but could undermine Bitcoin authorization and network economics. New anchoring and archived checkpoint verification require distinct assurance policies. Evidence renewal must occur before the relevant security assumptions fail.

## 9. Commercial implications

| Potential offering | MLS demand | MDS demand |
|---|---|---|
| CBOM / cryptographic inventory | Planned migration | Emergency dependency identification |
| Agility assessment | Architecture improvement | Operational continuity |
| Private APR register | Auditability | Independent evidence preservation |
| OTS and alternatives | Temporal assurance | Checkpoint continuity |
| Evidence renewal | Archival planning | Urgent preservation |
| Migration verification | Preparedness | Independent replacement assurance |
| Diligence and handoff | Governance support | Defensible emergency decisions |

Cryptographic continuity assurance is the proposed durable product category: maintain operational trust and historical evidence across cryptographic changes. These are candidate offerings, not implemented or certified capabilities or commercial commitments.

## 10. Indicators and revision triggers

| Observation | Assessment change |
|---|---|
| Independently verified practical full-size P-256 attack | Elevate selective compromise |
| Same attack across independent curves | Elevate general ECDLP scenario |
| Inadequate P-384 margin | Increase MDS severity |
| Authenticated privileged-witness evidence | Elevate H3b |
| Dated prior private possession | Elevate H6 |
| Practical classical factoring | Expand RSA scope |
| Material attack on deployed ML-KEM parameters | Elevate compound disruption |
| Withdrawal of migration commitments | Reassess defensive urgency |
| Implemented Chrome trust changes | Strengthen behavioral evidence |
| Further independent mathematical discoveries | Reassess research productivity |

Priority information requirements remain the mathematical scope, concrete cost and witness dependence of the classical advance. Independently measurable engineering costs and actual replacement commitments are the primary economic collection targets.

## 11. Recommended baseline and limitations

**MLS-01:** Significant but incompletely disclosed classical public-key progress accelerates an already necessary PQC transition. Security assurance is diminished but viable replacements remain available.

**MDS-01:** Selected deployed asymmetric systems may be vulnerable to well-resourced actors while further discoveries compress migration schedules. Use as a resilience envelope, not a finding of actual compromise.

**MDS-P:** Exposure of an exclusive capability could create a provenance crisis. Monitor separately; direct affirmative evidence is absent.

The strategic concern is repeated, unpredictable transitions between usable cryptographic foundations occurring faster than institutions can restore assurance. Neither a confirmed P-256 break nor foundational complexity collapse is assumed. No fresh source authentication or empirical calibration was performed for this conversion. The previous response is the basis of this note; its source assessments remain provisional wherever the underlying technical evidence is unavailable.

## References and companion work

The following links identify background sources used in the preceding research series; links and contemporary claims were not freshly verified for this note. The Mozilla and Chrome policy observations above are carried forward from the preceding assessment; exact primary URLs were not exposed in its prose and are not reconstructed here.

- [NSA immediate transition announcement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), December 2, 2026.
- [Joint industry statement](https://openai.com/index/joint-statement-post-quantum-cryptography/), December 2, 2026.
- [CIRG statement](https://cirg.org/statements/1/), November 30, 2026.
- [Financial Times report](https://archive.ph/lZONx), December 3, 2026; user-supplied transcription.
- [Bruce Schneier, NSA urging rapid transition](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html), December 3, 2026.
- [Filippo Valsorda, NSA advisory analysis](https://words.filippo.io/nsa-advisory/), December 2, 2026.
- [Scott Aaronson, Facts only](https://scottaaronson.blog/?p=10430), December 3, 2026 discussion.
- Matthew Green, *Public Cryptanalytic Effort in the Age of AI*, working draft v0.4, November 16, 2026.
- Companion notes: *Revealed Disutility and Cryptographic Civil Defense*; *Secure Time and Evidence Continuity*; *The P = BQP Rumor: Alternative Hypothesis and Corrective Disclosure*.
