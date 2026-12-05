---
title: "The P = BQP Rumor: Alternative Hypothesis and Corrective Disclosure"
subtitle: "Revised foundational ACH and the conditional P-256 incident baseline"
date: "December 4, 2026"
geometry: margin=0.75in
fontsize: 11pt
colorlinks: true
---

**PQC Under Uncertainty | Companion research report | Working assessment**

# Executive summary

A December 4 screenshot attributes to Will Depue and Dan Roberts statements denying that OpenAI possesses a proof of $P=BQP$. If authenticated and accurately understood, this is direct counterevidence to the specific discovery claim examined in *The P = BQP Rumor: Missing Mathematical Obligations*. It is not a proof that the mathematical equality is false, a denial of every possible simulation result, or a denial of the reported P-256 weakness.

This companion report preserves the original rumor assessment and introduces an alternative incident baseline: the foundational equality remains unresolved; Aaronson's principal source-critical and mathematical objections are borne out; and a P-256 break is independently confirmed. The last condition is a stipulation for scenario analysis, not a newly established empirical finding. Its nature, cost, scope and reproducibility remain unknown.

Under this baseline the principal problem is a cryptographic assurance shock rather than an established collapse of complexity classes. The immediate research priorities become classical ECC cryptanalysis, the distinct published quantum lattice research, infrastructure migration and the preservation of historical evidence. The correction itself provides a useful test of the Green–Chamley research programme and of append-only evidence management.

# 1. The alleged corrective disclosure

The supplied screenshot shows a post attributed to Andrew Curran, dated December 4 at 3:37 PM (displayed time; timezone not established). It reproduces a statement attributed to Dan Roberts: “Can confirm we do not have this result.” The nested post attributed to Will Depue reports that senior OpenAI sources deny the proof. The latter text uses “BPQ=P”, apparently a transposition in the context of the P=BQP rumor. We do not silently treat that spelling as a distinct complexity class.

The screenshot establishes what the user supplied, not the authenticity of the underlying posts or the completeness of the speakers' knowledge. Earlier discussion reported that the original posts had not yet been located in searchable sources. This report does not independently authenticate them. Curran's headline is an interpretation of the attributed statements, not a separate official institutional announcement.

| ID | Observation | Accreditation |
|---|---|---|
| E61 | Depue reports senior-source denial | Screenshot; primary authentication pending |
| E62 | Roberts confirms absence of the result | Screenshot; primary authentication pending |
| E63 | Denial targets the earlier foundational claim | Derived comparison of supplied texts |
| E64 | Aaronson identified missing proof obligations before the denial | Prior report identifies December 3 comments 74 and 77 |
| E65 | Shkreli reporting cluster requires reassessment | Derived source-reliability assessment |

E61 and E62 may be correlated through shared institutional information. E63 and E65 are analytical derivatives, not independent source observations. Preserve E51–E55 and the subsequent E56 practical-break claim; append the correction and change their accreditation rather than delete them.

# 2. Alternative hypotheses and proof obligations

The original report distinguished two conclusions implied by the alleged equality:

$$P\subseteq BPP\subseteq BQP,$$

$$P=BQP\ \Longrightarrow\ P=BPP=BQP.$$

A direct deterministic simulation proof could establish both inclusions at once; two distinct papers or proof techniques are not logically required. Aaronson's objection was that the rumor bundled two substantial achievements while the publicly reported cryptanalytic evidence supplied no separate indication of universal derandomization. A narrower advance can explain the observed ECC concern without either equality. Promise, search and sampling results must also be distinguished from total decision-language equality.

| Alternative | Interpretation |
|---|---|
| A0 | OpenAI possesses a valid general proof, as originally rumored. |
| A1 | No such OpenAI proof exists; a genuine narrower result was exaggerated in transmission. |
| A2 | No such proof exists; the rumor arose independently of any actual narrower discovery. |
| A3 | The denial is unauthenticated, incomplete or incorrectly interpreted; the specific discovery claim remains unresolved. |

A1 is the working alternative for the remainder of this note, conditional on the stipulated P-256 confirmation. A2 is retained because a false foundational report does not establish the origin of the rumor. A3 is retained pending authentication. The denial, if reliable, favors A1 or A2 over A0, but does not discriminate A1 from A2 on its own.

# 3. Revised foundational ACH

| ID | Hypothesis | Conditional disposition |
|---|---|---|
| F1a | $BQP=BPP$ | Open; not expressly denied |
| F1b | $BPP=P$ | Open; no specific corroboration |
| F2a | Both equalities proved separately | Substantially disconfirmed as an OpenAI discovery |
| F2b | Direct deterministic simulation proves equality | Substantially disconfirmed as an OpenAI discovery |
| F3 | Restricted quantum simulation | Remains open |
| F4a | Improved classical ECDLP | Remains open; incident-specific candidate |
| F4b | Polynomial-time factoring or ECDLP | Unconfirmed |
| F7 | Exaggeration during transmission | Strengthened conditionally |
| F8a | Foundational collapse produced practical P-256 attack | Substantially weakened |
| F8b | Separate foundational and practical results | Foundational component weakened |
| F8c | Genuine practical attack exaggerated into collapse | Compatible; practicality remains unverified |
| F8d | One or both reports inaccurate | Strengthened for foundational component |

The denial concerns possession of a theorem, not its mathematical truth. It also weakens the reliability of the reporting channel responsible for the practical-break claim, without directly refuting that claim. Schneier's separately attributed report of a mathematical break remains distinct; source independence is not established. No numerical likelihood ratios or posterior probabilities are assigned.

# 4. Conditional mathematical baseline

For the scenario analysis below, assume P-256 has a confirmed material mathematical weakness, but do not assume a practical attack. The underlying mechanism could be classical, quantum, construction-specific or more general; classical ECC remains the principal line of investigation given the earlier reports.

| Issue | Disposition |
|---|---|
| $P=BQP$, $BPP=BQP$, $P=BPP$ | Ordinary open-problem status |
| $P=NP$, ETH, polynomial hierarchy | No new implication from stipulated P-256 result |
| Quantum sampling | No demonstrated collapse |
| Classical factoring | Independent evidence required |
| P-256 | Material weakness stipulated; concrete severity unknown |
| General ECDLP | Principal outstanding scope question |
| Structured lattices | Published quantum advance remains a separate concern |
| Unstructured LWE, hashes | No established general break from this baseline |
| Microcrypt | Longer-term exploratory research |

A mathematical break is not necessarily an operational compromise. In particular, no inference from a fixed-size attack to a polynomial-time algorithm is warranted. The theoretical Impagliazzo world, the known constructions and the operationally deployable systems remain distinct.

# 5. Main incident ACH and remaining scope

| ID | Hypothesis | Disposition under the baseline |
|---|---|---|
| H1 | Published quantum lattice advances | Separate concern; insufficient alone to explain advisory if FT account holds |
| H2 | New general classical cryptanalysis | Principal candidate, not established mechanism |
| H3a–d | Trapdoor, existence disclosure, provenance or recovery | Unresolved; deliberate design and recovery uncorroborated |
| H4 | Precaution and migration latency | Important complementary explanation |
| H5 | Multiple discoveries | Remains relevant |
| H6 | Rediscovery of private general mathematics | Unresolved; prior possession requires evidence |
| H7 | Accidental construction-specific weakness | Explicit alternative to both general cryptanalysis and deliberate subversion |

The mechanisms need not be mutually exclusive. Scope may range from P-256 alone, through similarly sized elliptic-curve groups, through general ECDLP improvement, to polynomial-time ECDLP or a broader advance including factoring. An exclusive witness-dependent capability would add an institutional risk dimension even without public exploitability.

The previously discussed cube-root model illustrates why curve-size discrimination might matter. It is not an estimate of the actual break:

$$T(n)\sim 2^{n/2}\quad\text{versus}\quad T(n)\sim 2^{n/3}.$$

| Subgroup bits (approx.) | Generic square-root work (bits) | Hypothetical cube-root work (bits) |
|---:|---:|---:|
| 256 | 128 | 85.3 |
| 384 | 192 | 128 |
| 521 | 260.5 | 173.7 |

These are idealized exponents, not standardized security ratings or measured resource requirements. Existing NSA preferences for P-384 predate the incident, so guidance compatible with the model does not validate it.

For H3b versus H6, the key question remains whether the complete mathematical method suffices for exploitation from public inputs, or an independently inaccessible privileged witness is required. H6 additionally requires evidence of historical private possession. H7 prevents the investigation from equating curve-specific weakness with intentional subversion.

# 6. Chronology and the Green–Chamley research programme

The prior reports identified late-November rumors, the November 30 lattice publication and CIRG statement, December 2 government-industry guidance, December 3 ECC-specific reports and December 4 foundational claims and alleged correction. July rumors and their connection to the specific later result remain insufficiently authenticated. The existence of a directed private research programme, Green's intended relationship to CIRG, and rumor pressure as a cause of disclosure timing remain research questions rather than findings.

Green's framework remains relevant on two tracks: (A) the stipulated ECC discovery, its concrete complexity, maturation and execution; and (B) the published quantum lattice result, its reductions, galactic costs and implications for standardized parameters. In our extension, effective research effort is

$$E_j^*(t)=\int_0^t\rho_j(u)e_j(u)\,du,$$

where $e_j$ is research input and $\rho_j$ is its effectiveness. The expression is a proposed model, not a calibrated discovery forecast.

Chamley's social-learning perspective suggests a candidate event study around the alleged correction. Observe the persistence of baseline-adjusted defensive disutility after the denial rather than infer private knowledge from dramatic statements alone. Let

$$\Delta C_i(t)=C_i(\text{revised plan},t)-C_i(\text{prior plan},t).$$

This difference is an expenditure proxy, not the full measure of disutility. Opportunity costs, reversibility and institutional costs also matter. Persistence following correction would suggest that defensive behaviour did not depend solely on the foundational rumor, but pre-existing obligations, common briefings, sunk costs and policy inertia are confounders. The correction is not an exogenous randomized experiment.

| Observable response | Research significance |
|---|---|
| Accelerated migration persists | Concern may be independent of foundational rumor |
| P-256-specific replacement | More specific indication of ECC-related assessment |
| RSA acceleration slows | Potential differentiation, if baseline-adjusted |
| Research restrictions persist | Continuing concern; motives not uniquely identifiable |
| Hardware trust changes | Potential stranded investment and long-term cost |
| PQC research investment increases | Possible reassessment of surviving assumptions |

The Cold War civil-defense analogy remains useful: civilian defensive preparations are observable even when capabilities and classified threat estimates are not. Corrective disclosure is consistent with partial social learning, but does not prove the absence of babbling in every communication channel. The origin and propagation of the rumor remain unverified.

# 7. Engineering and product disposition

The engineering programme need not be redesigned around an unproven complexity collapse. Preserve independent integrity, authorization, time and evidence-renewal layers. Proposed actions below are planning dispositions, not certifications or implemented changes.

| Component | Working disposition |
|---|---|
| SHA-256 content digests, Merkle trees, SQLite APR | Retain; support algorithm agility |
| OTS | Retain; monitor Bitcoin authorization, consensus and historical checkpoints separately |
| Blinded commitments | Continue development; protect opening material |
| Evidence renewal | Continue as priority assurance capability |
| P-256 authentication | Priority inventory and migration assessment |
| Ed25519, X25519, SSH | Review exposure; evaluate alternate and hybrid profiles |
| GPG | Separate confidentiality and authentication migration |
| RSA | Do not assume a new break; transitional policies only |
| ML-KEM, ML-DSA | Continue evaluation under current guidance; maintain alternatives |
| SLH-DSA | Assumption-diverse candidate, subject to validation |
| Hardware trust anchors | Inventory fixed primitives and replacement constraints |

The OTS + APR architecture remains appropriate because hash-based evidence can survive signature failures under the relevant hash and historical-checkpoint assumptions. This is not a guarantee that every anchor or private log remains trustworthy. Fork-aware verification, independent witnessing, confidential commitments and renewal before algorithm failure remain product research directions.

# 8. Revised priority intelligence requirements

| Priority | Information requirement |
|---:|---|
| 1 | Exact mathematical nature of the P-256 break |
| 2 | Concrete computational and memory requirements; practical adversary class |
| 3 | Applicability to independently designed curves |
| 4 | Dependence on privileged nonpublic information |
| 5 | Remaining margins for P-384 and P-521 |
| 6 | Separate classical factoring result, if any |
| 7 | Unpublished results affecting standardized ML-KEM or ML-DSA |
| 8 | Authenticated evidence of prior private possession |
| 9 | Realized incremental defensive costs versus existing plans |
| 10 | Chronology of discovery, verification and institutional coordination |

Separately authenticate the denial and reassess the practical-break source cluster. Universal simulation, derandomization and sampling return to the ordinary mathematical watchlist rather than remain principal incident PIRs. Preserve the original foundational register so that later evidence can reopen the question without rewriting its history.

# Conclusion

Under the alternative baseline, the incident is a major assurance shock rather than a demonstrated complexity collapse. The theoretical world has not been reclassified; the known security of one important construction has deteriorated by stipulation; and deployed infrastructure may need to adapt. The research methodology benefits from preserving a failed or weakened rumor alongside its correction: mathematical obligations, source accreditation, conditional hypotheses and observable costs are separate evidentiary channels.

The practical question is whether mathematical assurance is deteriorating faster than institutions can renew digital trust. That question survives the denial of a foundational result.

# References and provenance

- User-supplied screenshot, *Screenshot 2026-12-04 3.58.11 PM.webp*, attributed to Curran, Depue and Roberts; primary posts not authenticated here.
- Companion report: *The P = BQP Rumor: Missing Mathematical Obligations*, December 4, 2026, `p-bqp-evidence-review.md` (inspected for continuity of IDs and terminology).
- Scott Aaronson, [Facts only](https://scottaaronson.blog/?p=10430), comments 74 and 77, December 3, as identified in prior analysis.
- Bruce Schneier, [NSA Urging Rapid Transition to Post-Quantum Cryptography](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html), December 3.
- Financial Times, [December 3 disclosure report (supplied archive)](https://archive.ph/lZONx); [Valsorda analysis](https://words.filippo.io/nsa-advisory/).
- [CIRG Statement 1](https://cirg.org/statements/1/); Matthew Green, *Public Cryptanalytic Effort in the Age of AI*, v0.4, November 16.
- [Joint industry statement](https://openai.com/index/joint-statement-post-quantum-cryptography/), December 2.
- Companion notes: *Revealed Disutility and Cryptographic Civil Defense*; *Secure Time and Evidence Continuity*; *The Scope of a P = BQP Collapse*.

**Scope and limitations:** This is a synthesis of the preceding two responses, with an explicit alternative-hypothesis structure and source-dependence qualifications. References and prior source checks are carried forward without fresh external verification. The denial remains alleged; P-256 confirmation is stipulated for the scenario. No new empirical findings, numerical posterior probabilities or production changes are claimed.
