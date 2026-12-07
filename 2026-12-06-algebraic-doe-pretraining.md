---
title: 'Algebraic Experimental Design for AI Pretraining'
subtitle: 'Ablation, orthogonal response spectra, and the economics of recursive research'
date: '6 December 2026'
geometry: margin=0.85in
fontsize: 11pt
colorlinks: true
---

**Research note | ML and Scaling Laws | Working synthesis**

## Abstract

Pretraining is not simply the execution of a final model training run. It is an experimental programme in which architectures, optimizers, data mixtures and training schedules are discovered and validated. This note connects three approaches to that programme: controlled ablation, algebraic design of experiments (DOE), and orthogonal polynomial representations of response surfaces. Recent work on language-model data mixtures, orthogonal additive Gaussian processes and deep polynomial chaos establishes practical precedents for parts of this framework. We propose a research scaling law relating experimental compute and research-agent capability to the accuracy of recovered response surfaces. The proposal provides a testable mechanism for recursive self-improvement (RSI) and for increasing aggregate training expenditure despite falling production costs. It is not an empirical fit to frontier-laboratory data.

## 1. Motivation: discovery compute versus production compute

Gavin Baker's argument, as supplied in the preceding discussion, is that training expenditure can accelerate even if the final pretraining run becomes extremely inexpensive. The scarce resource shifts from executing a known recipe to discovering better recipes. AI research agents could increase the throughput of scientifically useful experiments, increasing demand for experimental compute. This complements the endogenous-growth interpretation in RN-26120-013.

Let total training expenditure be

$$S=p_C\left(C_f+\sum_{i=1}^{N}C_i\right),$$

where $C_f$ is final-run compute, $C_i$ is experimental compute and $p_C$ is its unit price. If experiments cost $c$ each and demand is $N=Bc^{-\epsilon}$, then experimental spending is

$$S_R=Bc^{1-\epsilon}.$$

For $\epsilon>1$, falling experiment costs increase aggregate spending, holding other conditions fixed. RSI could also increase $B$ by expanding the set of worthwhile hypotheses. This is a conditional economic argument, not evidence that the relevant elasticity exceeds one. In particular, rising rental prices for coherent GPU clusters would be consistent with this mechanism but would not establish it uniquely.

## 2. Ablation as experimental science

An ablation removes, disables or substitutes a component of a baseline system to measure the change in response. In pretraining the component can be architectural, algorithmic or data-related. An ablation is usually a conditional contrast rather than a context-independent causal contribution.

| Configuration (illustrative) | Validation loss | Change |
|:--|--:|--:|
| All innovations | 1.850 | — |
| Revert attention mechanism | 1.940 | +0.090 |
| Revert optimizer | 1.880 | +0.030 |
| Remove data curriculum | 2.010 | +0.160 |
| Revert normalization | 1.852 | +0.002 |

These hypothetical results do not identify interactions or sampling uncertainty. Runs should be replicated across seeds where feasible, with data, token budget, compute accounting and evaluation held comparable. Fixed-FLOP and fixed-token comparisons answer different questions; both can be useful. A change in architecture may affect throughput and memory as well as loss.

Ablations at proxy scale are economical, but their conclusions need not transfer. For methods A and B, consider

$$L_A(C)=L_\infty+aC^{-\alpha},\qquad L_B(C)=L_\infty+bC^{-\beta}.$$

If $b>a>0$ and $\beta>\alpha>0$ with compute expressed in a common dimensionless unit, B is worse at unit compute but better beyond the crossover $C_*=(b/a)^{1/(\beta-\alpha)}$. This motivates multi-fidelity experiments and scale-dependent effect estimation.

Twenty binary factors already imply $2^{20}=1,048,576$ configurations in a full factorial design. Fractional factorial designs, Taguchi orthogonal arrays, response surfaces, Bayesian optimization and sequential screening offer ways to manage this cost. Optimization alone, however, need not identify the structure of the response or its confounding.

## 3. Algebraic DOE and structural identifiability

Pistone and Wynn [1] formalize experimental confounding using polynomial ideals. For a finite design $D\subset\mathbb R^p$, let

$$R=\mathbb R[x_1,\ldots,x_p],\qquad I(D)=\{f\in R:f(x)=0\ \forall x\in D\}.$$

The quotient $R/I(D)$ represents polynomial functions distinguishable on the design. Two candidate responses agree at every design point precisely when $f-g\in I(D)$. Gröbner bases provide a computational representation of these equivalences; standard monomials form a basis of the quotient. This is structural identifiability on the design, not a guarantee of accurate estimation under noise or extrapolation beyond it.

### Worked example: three-factor half-fraction

Let $A,B,C\in\{-1,+1\}$ encode attention, optimizer and curriculum choices. Select the fraction $C=AB$.

| Run | A | B | C |
|---:|---:|---:|---:|
| 1 | -1 | -1 | +1 |
| 2 | -1 | +1 | -1 |
| 3 | +1 | -1 | -1 |
| 4 | +1 | +1 | +1 |

The ideal is

$$I(D)=\langle A^2-1,B^2-1,C^2-1,AB-C\rangle.$$

In the quotient, $AB=C$, $AC=B$, $BC=A$ and $ABC=1$. Thus the full factorial response reduces to

$$\begin{aligned}L_D={}&(\beta_0+\beta_{ABC})+(\beta_A+\beta_{BC})A\\ &+(\beta_B+\beta_{AC})B+(\beta_C+\beta_{AB})C.\end{aligned}$$

The four contrasts are identifiable, but their constituent effects are not separately identifiable. A purported curriculum effect may actually be an attention–optimizer interaction. Replicating the four configurations estimates noise but cannot remove the aliasing. Adding the complementary fraction $C=-AB$ resolves these aliases in the full eight-point design.

For sequential experimentation,

$$I(D_1\cup D_2)=I(D_1)\cap I(D_2).$$

As new distinct points are acquired, the ideal of observational ambiguities contracts. In a specified finite-dimensional model space this can increase rank, but additional points need not improve every coefficient's precision equally. Design rank, conditioning and prediction uncertainty must all be monitored.

## 4. Direct precedents in modern pretraining

RegMix [2] uses proxy training experiments and regression to select data mixtures. Mao and Du [3] explicitly formulate pretraining data selection as a mixture experiment, using Scheffé response surfaces and I-optimal design. This is a direct bridge between classical DOE and modern language-model research.

For $d$ data domains, the mixture satisfies

$$x_i\geq0,\qquad \sum_{i=1}^{d}x_i=1.$$

The equality generates the ideal $\langle\sum_i x_i-1\rangle$; the inequalities restrict the feasible set to a simplex. A quadratic Scheffé model is

$$L(x)=\sum_i\beta_i x_i+\sum_{i<j}\beta_{ij}x_ix_j.$$

The constraint explains why a separate intercept and all unconstrained polynomial terms would be redundant. Optimal design can choose informative proxy mixtures rather than sample the simplex indiscriminately. I-optimality minimizes integrated prediction variance under a specified target measure and statistical model.

Published evidence supports regression-based mixture experiments and formal DOE. It does not establish routine use of Gröbner bases inside OpenAI or Anthropic. The algebraic extension proposed here should be distinguished from documented laboratory practice.

## 5. Orthogonal polynomial response surfaces

Choose a probability measure $\mu$ on the admissible configurations. Define the inner product

$$\langle f,g\rangle_\mu=\int f(x)g(x)\,d\mu(x).$$

An orthonormal polynomial basis satisfies $\langle\Psi_\alpha,\Psi_\beta\rangle_\mu=\delta_{\alpha\beta}$. For a square-integrable response in the closed span of that basis,

$$f(x)=\sum_\alpha c_\alpha\Psi_\alpha(x),\qquad c_\alpha=\langle f,\Psi_\alpha\rangle_\mu.$$

With $\Psi_0=1$, the mean is $c_0$ and the variance is $\sum_{\alpha\ne0}|c_\alpha|^2$. Polynomial chaos expansions (PCE) use this construction for surrogate modelling and uncertainty quantification.

| Reference distribution | Basis family |
|:--|:--|
| Gaussian | Hermite |
| Uniform on an interval | Legendre |
| Gamma | Generalized Laguerre |
| Beta | Jacobi |
| Uniform binary factors | Walsh contrasts |
| Independent multivariate inputs | Tensor products |
| Dirichlet on a simplex | Multivariate Jacobi-type polynomials |

Deep Polynomial Chaos Expansion [4] combines PCE with probabilistic circuits to address high-dimensional modelling while retaining useful moment and sensitivity calculations. Orthogonal additive Gaussian processes [5] impose orthogonality to obtain identifiable functional components. Functional ANOVA [6] has also been used to study hyperparameter importance.

For independent inputs under a product measure, functional ANOVA yields mutually orthogonal components $f_S$ indexed by subsets of variables:

$$f=f_0+\sum_{S\ne\varnothing}f_S,\qquad \operatorname{Var}(f)=\sum_{S\ne\varnothing}\|f_S\|_\mu^2.$$

Dependent inputs, such as mixture proportions, do not generally admit this same canonical independent-input variance decomposition. Orthogonality of a basis is not sufficient to establish a unique causal attribution to variables.

### Combining ideals and orthogonality

For a finite design and positive weights $w_i$ with sum one,

$$\langle f,g\rangle_D=\sum_i w_i f(x_i)g(x_i).$$

Its null space is exactly $I(D)$. Therefore the inner product descends to $R/I(D)$ and becomes positive definite. A Gröbner basis removes algebraic redundancies; Gram–Schmidt or numerically stable QR factorization constructs orthogonal contrasts on the quotient.

A crucial distinction is between the empirical measure on sampled configurations and the target measure over the full configuration space. Orthogonality on an adaptive or fractional design does not imply orthogonality on the full space. In the half-fraction example, the aliased terms remain indistinguishable even after orthogonalization.

## 6. Orthogonal expansions inside learning theory

For independent uniform binary inputs, the Walsh–Fourier representation is

$$f(x)=\sum_{S\subseteq[d]}\widehat f(S)\prod_{i\in S}x_i.$$

This is precisely the contrast basis of a full two-level factorial design. Main effects correspond to degree-one terms; two-factor interactions correspond to degree-two terms. Sparse spectra correspond to a limited number of active contrasts.

Modern work on the merged-staircase property [7] studies how hierarchical Fourier structure affects learning by particular neural-network architectures and SGD regimes. Compare

$$f_A=x_1+x_1x_2+x_1x_2x_3,\qquad f_B=x_1x_2x_3.$$

The first presents a sequence of nested signals; the second is a pure parity interaction. Such structure can make learning dynamics very different under the assumptions of the relevant theory. This is analogous to effect hierarchy and heredity in DOE, but is not a universal equivalence or a result about frontier language-model training.

The distinction is between using orthogonal bases externally to study the training process and using them internally to characterize the computational learnability of target functions.

## 7. Proposed spectral theory of pretraining scaling

Let $C$ now denote dimensionless training compute and $x$ denote the training configuration. A nonstationary scaling family is

$$L(C,x)=L_\infty(x)+a(x)C^{-\alpha(x)}.$$

Expand its parameters over a chosen orthonormal basis:

$$\begin{aligned}L_\infty(x)&=\sum_\nu b_\nu\Psi_\nu(x),\\ \log a(x)&=\sum_\nu c_\nu\Psi_\nu(x),\\ \log\alpha(x)&=\sum_\nu d_\nu\Psi_\nu(x).\end{aligned}$$

The logarithmic links enforce positive $a$ and $\alpha$. The asymptotic loss may require its own constrained link. Several compute levels and replicated runs are needed to distinguish coefficient, exponent and asymptote; a narrow compute range can make them practically nonidentifiable.

For an orthogonal response expansion at each compute level, define the degree spectrum

$$E_k(C)=\sum_{|\nu|=k}|c_\nu(C)|^2.$$

Here $c_\nu(C)$ denotes coefficients of the loss itself, not the preceding log-amplitude coefficients. Polynomial degree coincides with interaction order for binary multilinear bases, but not generally for continuous polynomial bases. For continuous inputs use the number of active variables when measuring interaction order.

Candidate hypotheses include exponential decay $E_k\propto e^{-\lambda k}$, power-law decay $E_k\propto k^{-\gamma}$, and isolated high-order spectral peaks. Rapid decay favors low-order models; slow decay or isolated peaks may demand broader designs. All are proposed hypotheses, not measured frontier properties.

A scale-dependent increase in high-order spectral energy would suggest that low-order proxy ablations miss important frontier interactions. Conversely, a stable low-order spectrum would favor efficient sparse or fractional designs. Either outcome is informative for research-compute economics.

## 8. Sequential design, value of information and RSI

The research loop can combine three distinct mathematical layers: algebraic identifiability, statistical uncertainty and economic value. Following the decision-theoretic approach associated with De Groot and the value-of-information framing discussed in connection with Chamley, let $\theta$ be uncertain response parameters, $a$ a downstream decision, and $Y_e$ the outcome of experiment $e$.

$$\begin{aligned}\mathrm{EVSI}(e)={}&\mathbb E_{Y_e\mid D}\left[\max_a\mathbb E[U(a,\theta)\mid D,Y_e]\right]\\ &-\max_a\mathbb E[U(a,\theta)\mid D].\end{aligned}$$

Choose $e^*=\arg\max_e[\mathrm{EVSI}(e)-\mathrm{Cost}(e)]$, with utility and cost in comparable units. The formula is standard Bayesian decision theory, not a new theorem attributed to either author.

A research agent can propose hypotheses, detect aliases, estimate uncertainty, select a fidelity, execute training, update the surrogate and repeat. Structural ambiguities are tracked by the design ideal; statistical ambiguities by the posterior or sampling distribution. AI can improve both experiment throughput and information efficiency.

Define held-out recovery error $\mathcal R=\mathbb E_\mu[(f-\widehat f)^2]$. A candidate research scaling law is

$$\mathcal R(C_R,M)=\mathcal R_\infty+A C_R^{-\eta}M^{-\zeta},$$

where $C_R$ is cumulative experimental compute and $M$ is an independently defined research-agent capability measure. This separable form is only a starting hypothesis; additive alternatives, interaction terms and saturation should be compared. Agent inference compute must be recorded separately and included in fully burdened research cost.

## 9. Proposed Phase 0 experiment

A synthetic experimental plant can test the method without expensive frontier pretraining. Use binary architectural factors, continuous optimizer factors, and simplex-constrained mixtures. Generate noisy loss trajectories from known scaling parameters with planted low-order and isolated high-order interactions, including crossovers. Fix an independent target measure and holdout set before running the experiment.

Compare equal-budget policies: random search, one-factor ablation, fractional factorial screening with foldover, Bayesian multi-fidelity optimization, and alias-aware sequential spectral DOE. Add an agent-assisted policy only after establishing deterministic baselines. Replicate across planted surfaces and random seeds; blind the agent to the ground truth.

Measure held-out response error, recovery of planted effects, exponent estimation error, regret in selecting the best architecture at target scale, cumulative compute, agent inference cost, and wall-clock time. Report uncertainty across independent replicates. A fixed total budget and a common target fidelity are essential for fair comparison.

Practical implementation candidates include R (FrF2, DoE.base, rsm, AlgDesign), Python (SymPy, NumPy, PyMC, BoTorch), and Singular or SageMath for ideals. APR can record configurations, seeds, code hashes, run outputs and analysis artifacts. Lean may verify algebraic identities and alias certificates independently of statistical estimation.

## 10. Conclusions and limitations

The strongest established connection is the application of mixture response surfaces and optimal designs to pretraining data selection. Orthogonal polynomial methods and algebraic statistics supply mature complementary tools, while learning theory offers a separate account of hierarchical spectral learnability.

The novel synthesis is to treat automated AI research as the recovery of a scale-dependent experimental response spectrum, subject to algebraic identifiability, statistical uncertainty and economic constraints. This makes RSI amenable to controlled measurement rather than relying solely on claims of accelerating capability.

Baker's expenditure thesis is consistent with rising information productivity and expanding experiment demand, but neither the loss curves nor the literature cited here establish that expenditure must rise. No private laboratory data, empirical spectral fit, or implemented experimental harness is presented. The proposed scaling equations and numerical example are illustrative. This note is a working research synthesis, not a validated forecast.

## References

1. Pistone, G., and Wynn, H. P. (1996). Generalised confounding with Gröbner bases. *Biometrika*, 83(3), 653–666. [DOI](https://doi.org/10.1093/biomet/83.3.653).
2. Liu et al. (2025). RegMix: Data Mixture as Regression for Language Model Pre-training. ICLR. [arXiv:2407.01492](https://arxiv.org/abs/2407.01492).
3. Mao, Y., and Du, H. (2026). Data Mixing as Mixture Experiment: Response Surface Methodology and Optimal Design for Large Language Model Pretraining. Preprint. [arXiv:2608.23922](https://arxiv.org/abs/2608.23922).
4. Exenberger, J., Ranftl, S., and Peharz, R. (2026). Deep Polynomial Chaos Expansion. AISTATS, PMLR 300, 4033–4041. [Proceedings](https://proceedings.mlr.press/v300/exenberger26a.html).
5. Lu, X., Boukouvalas, A., and Hensman, J. (2022). Additive Gaussian Processes Revisited. ICML, PMLR 162, 14358–14383. [Proceedings](https://proceedings.mlr.press/v162/lu22b.html).
6. Hutter, F., Hoos, H., and Leyton-Brown, K. (2014). An Efficient Approach for Assessing Hyperparameter Importance. ICML, PMLR 32. [Proceedings](https://proceedings.mlr.press/v32/hutter14.html).
7. Abbe et al. (2022). The Merged-Staircase Property. COLT, PMLR 178. [Proceedings](https://proceedings.mlr.press/v178/abbe22a.html).
