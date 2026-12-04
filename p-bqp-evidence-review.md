---
title: "The P = BQP Rumor: Missing Mathematical Obligations"
subtitle: "Foundational ACH, derandomization and the evidence of cryptanalytic disruption"
date: "December 4, 2026"
geometry: margin=0.85in
fontsize: 11pt
colorlinks: true
---

**PQC Under Uncertainty | Companion research report | Working assessment**

# Executive summary

A December 4 screenshot attributes to Martin Shkreli a source-based report that OpenAI has disclosed a proof of $P=BQP$ to the intelligence community, with a presently galactic algorithm expected to mature. This is an investigative lead, not an authenticated mathematical result. Scott Aaronson's objection, in comments 74 and 77 on *Facts only* (December 3), provides a useful discriminator: the claim entails both classical simulation of quantum decision computation and universal classical derandomization. Neither need be a separate proof, but both conclusions must hold.

The existing cryptographic reports are more directly compatible with a narrower advance in classical elliptic-curve cryptanalysis. They do not independently establish general quantum simulation, much less derandomization. A direct deterministic simulation theorem remains logically possible. The strongest new collection requirement is to determine the exact theorem, including its treatment of randomness, scope, uniformity and resource bounds.

# 1. The December 4 observation

The supplied screenshot shows a repost attributed to Andrew Curran of statements attributed to Martin Shkreli, reporting that OpenAI disclosed $P=BQP$ to the intelligence community; the algorithm is presently galactic; sources anticipate a non-galactic implementation; most cryptography will be affected; and NSA/NIST actions are intended to mitigate the consequences.

Three propositions must remain separate: (i) the attributed report was genuinely published, (ii) its sources have accurate access to the discovery, and (iii) the theorem is correct. The earlier discussion reported finding evidence of rumors by November 26, but did not establish independent confirmation of the December 4 claims. Authentication of a post would not authenticate its sources or prove its mathematical content.

| ID | Observation | Accreditation |
|---|---|---|
| E50 | Late-November rumors of $P=BQP$ | Prior discussion reports circulation; underlying result unverified |
| E51 | OpenAI allegedly discovered $P=BQP$ | Supplied screenshot; primary publication unverified |
| E52 | Alleged intelligence-community disclosure | Unverified source claim |
| E53 | Algorithm described as galactic | Unverified technical characterization |
| E54 | Practical maturation anticipated | Unverified forecast |
| E55 | NSA/NIST mitigation attributed to result | Unverified causal interpretation |

E51–E55 constitute one correlated evidence cluster, not five independent confirmations.

# 2. What the equality would mean

The established inclusions are

$$P\subseteq BPP\subseteq BQP\subseteq PSPACE.$$

P denotes deterministic polynomial-time decision computation; BPP denotes randomized polynomial-time decision computation with bounded error; BQP is its quantum counterpart. Thus

$$P=BQP\ \Longrightarrow\ P=BPP=BQP.$$

The exact rumor is stronger than Henry Yuen's hypothetical $BPP=BQP$ scenario. It does not imply $P=NP$ or the nonexistence of all classical one-way functions. Impagliazzo's Cryptomania may survive with different assumptions. Quantum-native cryptography may also retain physical and information-theoretic advantages.

A qualification is essential: a collapse of ordinary decision-language classes alone should not be silently upgraded to a collapse of promise or function classes. A sufficiently general simulation of bounded-error quantum computations would yield classical factoring and discrete logarithms via search-to-decision techniques; the precise promise and uniformity conditions of the alleged theorem must be checked before asserting these corollaries. Asymptotic tractability would not by itself establish practical compromise of RSA or ECC.

# 3. Galactic complexity and Green's framework

Suppose the claimed classical algorithm has a running time of the form

$$T(n)=Cn^k.$$

Even a polynomial algorithm can be prohibitively expensive at deployed input sizes. The following illustrative operation counts omit constants, memory and reduction overhead, and are not estimates of the undisclosed result.

| Input bits | $n^3$ | $n^{10}$ | $n^{20}$ |
|---:|---:|---:|---:|
| 256 | $2^{24}$ | $2^{80}$ | $2^{160}$ |
| 384 | $2^{25.8}$ | $2^{85.8}$ | $2^{171.7}$ |
| 2048 | $2^{33}$ | $2^{110}$ | $2^{220}$ |

The Green research-effort framework, as developed in our preceding notes, separates discovery, maturation and execution. Discovery establishes the result; maturation improves the exponent, constants, memory or specialized reductions; execution applies the resulting method economically to real parameters. The expectation that a galactic algorithm becomes practical is a forecast about maturation, not a theorem implied by polynomial complexity.

# 4. Aaronson's unbundling objection

In comment 74 of *Facts only*, dated December 3 at noon, Aaronson questions the bundling of two major complexity results; comment 77 adds distinctions involving promise problems and sampling. The preceding discussion located these comments and reported that he distinguishes his subjective assessment of whether BPP equals BQP from whether an AI laboratory has already proved it. The present report carries forward that source attribution rather than freshly verifying the comment thread.

The two missing inclusions are

$$\underbrace{BQP\subseteq BPP}_{\text{A: classical simulation}},\qquad
\underbrace{BPP\subseteq P}_{\text{B: derandomization}}.$$

Together with the known reverse inclusions they establish equality. A single direct proof of $BQP\subseteq P$ would establish both. The objection is about mathematical structure and the likely distortion of reports in transmission, not a logical requirement for two papers.

Many complexity theorists expect P = BPP, while the absence of quantum decision advantage is a considerably more controversial proposition. Neither equality has been established in the public evidence considered here.

# 5. Obligation A: dequantization

For a uniform bounded-error quantum computation let its acceptance probability be

$$p(x)=\langle 0|U_x^\dagger\Pi_{\mathrm{accept}}U_x|0\rangle.$$

For inputs in a BQP language, acceptance is at least $2/3$ for yes instances and at most $1/3$ for no instances. One sufficient classical simulation would produce, in polynomial time and with sufficiently high probability, an estimate satisfying

$$|\widehat p(x)-p(x)|<1/6.$$

The decision can then be made by thresholding at $1/2$. This need not reconstruct the entire state. The obstacle is that an arbitrary state on $n$ qubits has $2^n$ amplitudes:

$$|\psi\rangle=\sum_{z\in\{0,1\}^n}\alpha_z|z\rangle.$$

| Simulation approach | Typical limiting condition |
|---|---|
| Stabilizer methods | Restricted gate structures |
| Tensor networks | Manageable contraction complexity |
| Monte Carlo | Manageable variance and sign problems |
| Low-rank approximations | Compact representations |
| Algebraic methods | Problem-specific structure |

General equality requires more than expanding the set of tractable special cases. Raz and Tal's oracle separation supplies an important barrier: there is an oracle $O$ such that $BQP^O\not\subseteq PH^O$. As relativized BPP is contained in PH, an ordinary relativizing proof of BQP = BPP cannot succeed. This is not an unrelativized separation theorem.

# 6. Obligation B: derandomization

Let $A(x,r)$ be a randomized polynomial-time decision algorithm correct with probability at least $2/3$ over a polynomial-length random string $r$. Exhaustive enumeration of $m(n)$ random bits requires $2^{m(n)}$ executions. Universal derandomization requires avoiding this exponential cost for every BPP language.

Impagliazzo and Wigderson (1997) established a conditional hardness-versus-randomness result: if a language in $E=\mathrm{DTIME}(2^{O(n)})$ requires circuits of size $2^{\Omega(n)}$, then P = BPP. An appropriate efficiently computable pseudorandom generator with logarithmic seed length can replace random strings:

$$G:\{0,1\}^{O(\log n)}\longrightarrow\{0,1\}^{\mathrm{poly}(n)}.$$

Enumerating its seeds costs $2^{O(\log n)}=n^{O(1)}$. The requisite hardness premise is not established in the present evidence. Other proof routes are possible; this is not a mandatory architecture for derandomization.

Derandomization has independent implications for pseudorandomness, randomized algebraic algorithms, and Boolean and arithmetic circuit complexity. Kabanets and Impagliazzo's polynomial identity testing results illustrate deep connections between derandomization and circuit lower bounds. Care is required: general PIT is naturally a promise/one-sided-error problem over specified representations, and precise lower-bound conclusions depend on the strength and form of the derandomization. Neither a specific new generator nor a specific circuit lower bound follows automatically from every proof of P = BPP.

# 7. Alternative proof architectures and scope

| Architecture | What it could establish |
|---|---|
| Universal randomized quantum decision simulation | BQP = BPP |
| Universal classical derandomization | BPP = P |
| Universal deterministic quantum decision simulation | P = BQP, hence both equalities |
| Restricted deterministic quantum simulation | A special-case result, not class equality |
| Classical algorithm for Shor-type problems | Factoring or DLP advances without general equality |

Aaronson's second distinction matters because ordinary languages, promise problems and sampling distributions are different objects.

| Claim | Scope |
|---|---|
| BQP = BPP | Decision languages |
| PromiseBQP = PromiseBPP | Bounded-error promise problems |
| SampBQP = SampBPP | Approximate classical sampling of quantum output distributions |
| P = BQP | Deterministic decision-language equivalence |

None should be silently substituted for another. A decision-class collapse does not automatically provide physical preparation, transmission or interaction with unknown quantum states. Quantum money, unclonable tokens, QKD and Microcrypt have distinct physical and security assumptions. Oracle separations in Microcrypt do not establish unconditional security in our world.

# 8. Reading the evidence against both obligations

| Observation from prior reviews | Relevance to A | Relevance to B |
|---|---|---|
| Schneier's P-256 source report | Compatible with narrower classical attack | None specific |
| Drake's classical ECDLP assertion | Compatible with narrower classical attack | None specific |
| FT: distinct valid discovery | Broad compatibility | None specific |
| FT: RSA-2048 not compromised | Compatible with impractical attacks | None specific |
| NSA and industry migration guidance | Broad compatibility | None specific |
| Prince's RSA/ECC precaution | Broad compatibility | None specific |
| Anthropic quantum lattice results | Not classical simulation evidence | None specific |
| Yuen's BQP = BPP scenario | Hypothetical relevance | None specific |
| Shkreli screenshot | Explicit unverified assertion | Explicit unverified implication |
| Aaronson's objection | Questions scope and transmission | Identifies missing corroboration |

Compatibility is not positive corroboration. Sources may share briefings or rumor chains. The available observations are better aligned with some narrower cryptanalytic improvement than with both general equalities. They do not even require general randomized quantum simulation.

A galactic general simulation could explain why a mathematical result coexists with no immediate practical compromise. Yet algorithm-specific guidance (e.g., P-256 versus P-384) could reflect additional specialized discoveries or pre-existing policy, rather than the general theorem alone. No particular complexity estimate follows from such guidance.

# 9. Revised foundational ACH

| ID | Hypothesis | Present disposition |
|---|---|---|
| F1a | BQP = BPP established, derandomization unestablished | Compatible; no proof reviewed |
| F1b | BPP = P independently established | No specific corroboration |
| F2a | Both equalities proved separately | Two unconfirmed advances |
| F2b | Direct deterministic simulation proves P = BQP | Coherent; uncorroborated |
| F3 | Efficient simulation of restricted quantum classes | Narrower alternative |
| F4a | Improved classical ECDLP algorithm | Most directly aligned with specific reports; unverified |
| F4b | Polynomial-time classical factoring or ECDLP | Stronger than evidence establishes |
| F5 | P = NP | Not implied |
| F7 | A narrower result exaggerated in transmission | Compatible with a genuine discovery |

These hypotheses overlap; F7 can coexist with a real algorithmic advance. This is a foundational register separate from H2 (general classical advance), H3b (exclusive witness-dependent capability exposed) and H6 (rediscovery of prior private general mathematics). Neither an ECC break nor class equality establishes prior classified knowledge or deliberate subversion.

# 10. Strategic disclosure and the missing result

If both equalities were established, the incentives to disclose them might differ. Practical factoring or ECDLP has direct security implications. Universal derandomization has wider theoretical consequences, and a separable proof might be easier to disclose without revealing a specific attack. However, a proof could share sensitive machinery with the attack, be inseparable from deterministic simulation, or be restricted for institutional reasons.

Thus silence about derandomization is at most weak negative evidence conditional on separability and a credible expectation of disclosure. It is not evidence of concealment by itself. In the Chamley framework, disclosure incentives and observable adjustment costs should be examined separately from the mathematical likelihood of the underlying claim.

# 11. Priority intelligence requirements

| Priority | Information sought | Diagnostic purpose |
|---:|---|---|
| 1 | Is the algorithm randomized or deterministic? | Tests missing derandomization component |
| 2 | Does it cover arbitrary uniform quantum circuits? | Tests universality |
| 3 | Is universal derandomization separately stated? | Tests F1b and F2a |
| 4 | Is there new PRG or circuit lower-bound machinery? | Possible independent corroboration |
| 5 | Does it cover promise problems, search and sampling? | Establishes precise scope |
| 6 | Are factoring and ECDLP corollaries or separate discoveries? | Distinguishes foundational from specialized results |
| 7 | What nonrelativizing technique is used? | Tests proof structure |
| 8 | What are exponent, constants, memory and uniformity? | Assesses maturation prospects |
| 9 | Has an independent complexity theorist reviewed it? | Accreditation |
| 10 | When discovered, verified and communicated? | Chronology and coordination |
| 11 | Are source chains independent? | Avoids double counting |
| 12 | Is derandomization separable for public release? | Tests disclosure incentives |

A categorical answer to the first two questions would substantially improve the ACH without requiring release of an attack implementation.

# 12. Green, Chamley and the public observation programme

The preceding notes distinguish mathematical discovery from public knowledge and deployed capabilities. Here the public chronology moves from late-November rumors, through November 30 lattice research and CIRG recommendations, December 2 coordinated government/industry guidance, December 3 ECC-specific reports, and December 4 foundational claims. This is a chronology of reported public observability, not proof of the chronology of discoveries or a coordinated disclosure programme.

The observed convergence could reflect accumulating disclosure pressure or an informational cascade. Revealed defensive disutility (incremental costs relative to an existing migration baseline) offers a complementary channel, but shared mandates and briefings can correlate even costly actions.

A foundational result could also produce consequences outside cryptography: deterministic methods in randomized algorithms, new pseudorandom generators, circuit-complexity results and reassessments of quantum advantage. These may be less sensitive than specific attacks. The cross-domain discovery model proposed in earlier notes can treat these as candidate indicators of mathematical excitation, not necessary observable consequences of every proof.

| Framework | Contribution |
|---|---|
| Impagliazzo | Existence of cryptographic hardness |
| Green | Research effort, discovery, maturation, execution |
| Chamley | Social learning from information and actions |
| Inferential declassification | Public deduction of previously private knowledge |
| Cold War civil defense | Observable defensive adjustment around classified capabilities |
| Cryptographic agility | Real option under uncertain migration deadlines |
| Microcrypt | Quantum-native alternatives under weaker assumptions |

# Conclusion

The current reports warrant investigation, but the evidence is asymmetric: it is substantially more specific about potential classical ECC weakness than about universal simulation, and there is no separately accredited evidence for universal derandomization. A direct deterministic simulation could establish both equalities, so the absence of a separate announcement is not dispositive. The decisive missing information is the treatment of randomness and the exact scope of the theorem. The report remains a working ACH rather than a probability assignment or a proof of any alleged breakthrough.

# References and provenance

- User-supplied screenshot, December 4, 2026, attributed to Andrew Curran and Martin Shkreli; original posts and sources not independently authenticated for this report.
- Scott Aaronson, [Facts only](https://scottaaronson.blog/?p=10430), comments 74 and 77, December 3, as identified in the preceding analysis.
- Bruce Schneier, [NSA Urging Rapid Transition to Post-Quantum Cryptography](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html), December 3.
- Financial Times, [December 3 disclosure report (supplied archive)](https://archive.ph/lZONx).
- Filippo Valsorda, [NSA advisory analysis](https://words.filippo.io/nsa-advisory/).
- Justin Drake, [reported ECDLP statement](https://x.com/drakefjustin/status/2128545577956782355), supplied transcription in prior discussion.
- NSA, [Immediate transition announcement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/); [joint industry statement](https://openai.com/index/joint-statement-post-quantum-cryptography/).
- CIRG, [Statement 1](https://cirg.org/statements/1/), November 30; Matthew Green, *Public Cryptanalytic Effort in the Age of AI*, working draft v0.4, November 16, discussed previously.
- Henry Yuen, [Quantum Cryptography for the AI Age](https://youtube.com/watch?v=tpTp2WVhgJU), IAS talk; supplied scenario transcription.
- Ran Raz and Avishay Tal, *Oracle Separation of BQP and PH*, STOC 2019.
- Russell Impagliazzo and Avi Wigderson, *P = BPP if E Requires Exponential Circuits: Derandomizing the XOR Lemma*, STOC 1997.
- Valentine Kabanets and Russell Impagliazzo, *Derandomizing Polynomial Identity Tests Means Proving Circuit Lower Bounds*, Computational Complexity 13 (2004).
- Russell Impagliazzo, *A Personal View of Average-Case Complexity*, 1995.

**Scope note:** This report consolidates the preceding two assistant responses. References and reported source checks are carried forward, not freshly verified. Mathematical qualifications concerning promise/search reductions, practical resource bounds, and the conditional character of derandomization evidence are editorial refinements. No new empirical evidence or numerical posterior probabilities are introduced.
