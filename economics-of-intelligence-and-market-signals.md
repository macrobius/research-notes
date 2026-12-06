---
title: "The economics of intelligence and market signals"
subtitle: "Research productivity, coordination, disclosure and defensive adjustment"
author: "Prompt Neurons LLC | Research working note v0.1"
date: "5 December 2026"
geometry: margin=0.85in
fontsize: 11pt
---

## Executive summary

The economic significance of this week's cryptographic disclosures is not confined to the value of any particular cryptosystem. They provide a candidate observation of a structural change in the production of knowledge, together with a measurable institutional response. The research question is whether declining quality-adjusted discovery costs, widening access to capable models and improved organizational coordination will predict changes in capital expenditure, labour demand, market concentration, security investment and asset risk premia.

The working hypothesis is an asymmetry: intellectual production can accelerate more rapidly than physical investment, regulated-system qualification and the replacement of installed trust infrastructure. This generates demand for complementary capital and assurance services, but does not imply that their suppliers capture the resulting surplus or that their securities are undervalued. Competition, pricing, expectations, financing and substitution determine that outcome.

This note proposes a measurement and identification programme, not a fitted forecast or an investment recommendation. It builds on the PN notes on frontier capability growth (RN-26120-012 and -013), structured analysis, BI operational security and organizational intelligence. No new serial number is assigned.

## 1. Evidence and calibration

The following observations are anchors for the proposed model. Source identifiers refer to the bibliography. They are not equivalent observations of the same latent variable.

| Source | Observation | Measurement status |
|---|---|---|
| Kaplan [1] | Most 2026 Claude releases used under $10^{26}$ training FLOPs; pretraining loss omits important post-training gains. | Lab disclosure; not total R&D cost. |
| Binder [2] | 32 top-100 problems reportedly resolved over roughly six months; historical rate around 1% per problem-year. | Provisional outcome count; heterogeneous verification. |
| Binder [2] | Mean estimated successful-run compute cost $110 (9 observations); formalization $940 (49). | Modeled marginal costs, not invoices. |
| Imas–Koh–Legg [3] | Competence and coordination can have different equilibrium effects on firm scale. | Theory; not a calibrated market threshold. |
| Hurst [4] | 340 affected CA certificates, eight of 43 CA owners; roughly 23% of unexpired certificates have affected chains. | Public infrastructure census; not unique sites or monetary loss. |
| Google [5] | ECDSA issuance suspension and replacement intermediates planned; RSA issuance unchanged near term. | Announced action, not completed migration. |
| Labs [6] | Separate mathematical findings, accelerated migration targeted for first half of 2027. | Joint institutional report; methods withheld. |

Binder's conversion assumptions include $3 per H100-hour and 10% utilization. His estimates omit or incompletely observe failed trajectories, human direction and organizational costs. He also identifies exceptional cases, including an estimated $2.7 million successful-run compute cost for Navier–Stokes research. These are author-reported estimates, not independently validated mathematical results or accounting records. His 47–96-fold annualized resolution accelerations across rank groups warrant replication, not extrapolation as a permanent growth rate. Multiple problems may be resolved by one result. [2]

The confidential cryptanalytic claims are not a calibration of discovery cost. The reported $25 million ECC figure concerns an alleged execution cost, remains unverified, and has undefined scope. It should be excluded from baseline numeric estimation and retained only as a scenario label. Separate laboratory discoveries do not establish independent discovery of the same theorem.

## 2. Economic architecture: stocks, flows and prices

Distinguish the stock of usable knowledge, the stock of installed infrastructure, the flow of new accepted discoveries, and the flow of investment. The price of an input (tokens, electricity or labour) is not its productivity; the price of a security is not the quantity of productive capital.

Let $B_t$ denote a capability vector, $p_{I,t}$ the quality-adjusted price of inference, $E_{jt}$ research expenditure, $K_t$ accepted knowledge and $\kappa_t$ organizational coordination. The proposed production chain is:

$$ B_t=F(C_{T,t},A_t,R_t),\qquad Y_{jt}=G_j(B_t,E_{jt},K_t,\kappa_t,H_{jt}). $$

Here training compute $C_T$, algorithmic efficiency $A$, post-training $R$ and human expertise $H$ are distinct inputs. Accepted discovery output $Y$ is measured in deduplicated results with verified scope, not generated tokens. Different tasks require separate quality definitions. Research labour and inference may be complements at one stage and substitutes at another.

Endogenous improvement is represented by $\dot A_t=f(B_t,E_{AI,t},H_{AI,t})$. This is a hypothesis about feedback, not proof of explosive growth. Bottlenecks in experiments, energy, capital, validation and organizational learning may impose diminishing returns. The extensive margin (more capable organizations) and intensive margin (higher productivity per organization) must be separately estimated.

### Cost accounting

For an internally developed system, an allocated programme cost is

$$ C_R=aC_T+C_O+C_D+C_F+C_V, $$

where $C_O$ is coordination and human labour, $C_D$ successful discovery, $C_F$ failed attempts and $C_V$ verification. Execution cost $C_X$ is separate. For rented models use access charges rather than adding the vendor's training expenditure again. Measure all components in constant dollars; distinguish economic opportunity cost from cash expenditure. Report cost per accepted result, not cost per successful attempt.

## 3. Econometric factor dictionary

These are candidate explanatory variables, not established priced risk factors. Maintain point-in-time vintages, original units, revisions and missingness flags. Prefer direct observations to proxy composites.

| Factor | Operational measurement | Frequency / candidate source |
|---|---|---|
| CAP | Domain-specific benchmark score and fixed-budget success rate | Model release; Epoch, accredited evaluations |
| PRICE | Dollars per accepted fixed-task output; input/output tariff separately | Monthly; vendor prices, controlled tests |
| RD | Training, research and inference resources; real R&D spending | Quarterly; disclosures, filings, Epoch |
| DISC | Verified unique mathematical results per open problem-year | Monthly; zbMATH, proof repositories |
| ORG | Accepted outputs per total agent-hour; rework and handoff costs | Experiment; firm telemetry |
| DIFF | Count of organizations passing fixed capability and cost criteria | Quarterly; reproducible evaluations |
| EXP | Pre-event share of relevant installed systems or revenue exposed | Quarterly/event; CCADB, CT, filings |
| MIG | Baseline-adjusted completed migration, procurement and implementation cost | Monthly; CA data, contracts, surveys |
| SURP | Timestamped new disclosure, classified by novelty and reliability | Event; official statements, archives |
| LAB | Employment, hours, wages and vacancy mix by occupation | Monthly/quarterly; BLS, Census |
| INFRA | Accelerator shipments, electricity load, capacity and utilization | Monthly/quarterly; filings, EIA |
| FIN | Rates, credit spreads, earnings revisions and sector returns | Daily/quarterly; FRED, filings, market feeds |

Capability diffusion is not the same as release count. Estimate a frontier lag using the date at which another organization passes the *same* task, budget and reliability criterion. Count organizations, not model versions. Public scores may be censored by withheld models; failed evaluations should be retained. No public capability threshold establishes confidential cryptanalytic reproducibility.

## 4. Discovery productivity and depletion

Green's historical literature-based effort proxy and Binder's problem census suggest a survival model. For problem $j$ still unresolved at time $t$, propose

$$ h_j(t)=h_{0j}(t)\exp[\beta_B B_t+\beta_P\log p_{I,t}+\beta_E\log(1+E_{jt})+\beta_K K_t+\beta_O\kappa_t]. $$

The price coefficient may be negative conditional on the expenditure measure: cheaper inference buys more attempts. Avoid double counting if effort is already measured in physical compute. Use problem-family frailty, field strata and clustered uncertainty for related results. Fix cohorts before the observation interval; separate claimed, formally checked and independently accepted outcomes. Right-censor unresolved problems and track newly introduced problems separately. Formal checking verifies a formal statement, not necessarily its equivalence to the intended conjecture.

Binder's illustrative 32/100 over six months annualizes to 64 resolutions per 100 initial problems per year, versus a 1% historical rate. If 75% survive review, this becomes 48, not an estimated hazard ratio. A fixed-cohort constant-hazard transformation instead gives $-2\log(1-0.24)=0.549$ per year. Neither calculation reproduces Binder's changing ranked population or adjusts for related discoveries. The distinction matters for forecasts: a finite stock of problems cannot sustain a constant number of resolutions indefinitely.

Publication counts are noisy proxies for effort, affected by incentives and indexing. The model is not identified from two laboratory successes or a short aggregate series. Use repeated fixed-budget evaluations and total attempt denominators as a complementary micro panel.

## 5. Organization and labour substitution

Imas, Koh and Legg [3] motivate separate measures of individual competence and organizational scale. As a bounded-scale engineering comparator, use Gunther's Universal Scalability Law:

$$ Q(N)=q_1\frac{N}{1+\alpha(N-1)+\beta N(N-1)}. $$

For $0\leq\alpha<1$, $\beta>0$, the continuous interior optimum is $N^*=\sqrt{(1-\alpha)/\beta}$, subject to feasible team sizes. $q_1$ measures accepted throughput of one agent; $\alpha$ and $\beta$ capture contention and coherency costs. This is a throughput model, not a market equilibrium model. Nonnegative USL coefficients cannot capture sustained superlinear organizational returns; complementarity or a different production function is needed for that regime.

Fit the curve in authorized, non-sensitive analytical tasks using replicated team sizes, fixed task mix and model versions. Record failed runs, shared-resource saturation, elapsed time, labour and verification cost. Randomize coordination architecture and hold model competence constant. A measured reduction in coordination friction is a plausible leading indicator of adoption, but does not by itself predict industry concentration.

Labour impact depends on output demand and complementarity. For labour per unit $l$ and quantity $Q$, employment hours $L=lQ$ imply $\Delta\log L=\Delta\log l+\Delta\log Q$. Lower unit labour requirements can coexist with rising employment if demand expands sufficiently. Test occupation-level changes against task exposure, adoption and industry demand; avoid inferring displacement from model benchmark gains alone.

## 6. Defensive adjustment and capital rigidity

A disclosure changes perceived exposure before physical infrastructure can adjust. Let $S_t$ denote the exposed installed stock, $m_t$ completed replacements and $n_t$ new exposure. Then $S_{t+1}=S_t+n_t-m_t$. A proposed quadratic adjustment-cost function is

$$ C_m(m_t)=c_t m_t+\frac{\psi}{2}m_t^2,\qquad 0\leq m_t\leq \bar m_t. $$

Capacity $\bar m_t$ reflects qualified staff, hardware, software compatibility and approval. An accelerated deadline can increase near-term expenditure, backlog and unit costs even when total replacements over the asset lifetime remain unchanged. Distinguish pulled-forward expenditure from incremental lifetime demand. In queueing terms, rising arrivals relative to service capacity lengthen lead times; observed backlog may reflect both demand and bottlenecks. A high backlog is not automatically realized revenue.

Hurst's CA census [4] is an unusually useful exposure measure. Use certificate chains rather than domains, deduplicate renewals, distinguish root/intermediate and subscriber keys, and track replacement cohorts. Chrome's announced March 15, 2027 cutoff is a prospective milestone, not a realized outcome. Google announces changes to issuing infrastructure [5]; do not infer an exact attack mechanism from this policy. Private PKI and other regulated deployments have different replacement processes. Most affected subscriber certificates may expire naturally before the deadline, so the exposed share cannot be multiplied by a uniform emergency replacement cost.

## 7. Strategic disclosure and market information

Chamley's social-learning framework motivates distinguishing information externalities from payoff externalities. A firm's migration can reflect private technical information, contractual dependency or a browser mandate. After a common policy announcement, actions may become less informative about the hidden threat even as their economic cost grows.

For a reported message $M_t$ and hypothesis $H$, use $P(M_t\mid H,\pi_t)$, where $\pi_t$ is the disclosure and selection process. Treat linked reports as dependent; do not count commentary as independent mathematical evidence. Zvi's synthesis [7] is useful for locating events and sources rather than supplying independent observations of confidential capabilities.

A candidate disclosure surprise index should encode first public timestamp, source type, novelty, affected asset class, verified versus claimed status and expected versus unexpected action. Freeze classifications before observing returns. Avoid coding vague headlines into fictitious cardinal threat probabilities. The sign of a disclosure's effect on market uncertainty is ambiguous: it may increase perceived exposure or resolve uncertainty.

## 8. Market hypotheses and transmission channels

The following hypotheses are deliberately conditional and falsifiable. They are research questions, not buy/sell signals. For traded assets, distinguish growth in underlying revenue from excess returns relative to market expectations.

| ID | Hypothesis / measurable outcome | Countervailing mechanism |
|---|---|---|
| M1 | Lower quality-adjusted inference price predicts higher usage volumes and adoption. | Demand saturation; total spending may fall. |
| M2 | Capability gains predict R&D output more strongly when coordination improves. | Verification and data bottlenecks; duplicated work. |
| M3 | Exposed firms accelerate security capex or opex after credible disclosures. | Existing migration plans; budget constraints. |
| M4 | Migration demand predicts supplier bookings and implementation backlogs. | Bundling, automation, price competition, pulled-forward orders. |
| M5 | Greater exposed legacy capital predicts adverse earnings revisions or elevated uncertainty. | Insurance, contractual pass-through, already priced risk. |
| M6 | Coordination improvements predict changes in firm size and concentration. | Entry, modular suppliers, interoperability and antitrust. |
| M7 | AI task exposure interacts with adoption to predict occupational wage/hour changes. | Demand expansion and complementary skilled labour. |
| M8 | Lower unit inference cost may raise power and compute demand through usage elasticity. | Efficiency gains exceed usage growth; capacity limits. |
| M9 | Cryptographic disclosure shocks increase relative volatility for exposed trust-dependent assets. | Rapid reassurance, common macro shocks, liquidity changes. |

For inference quantity $q(p)$ and absolute demand elasticity $\eta=-d\log q/d\log p$, expenditure $pq$ satisfies $d\log(pq)/d\log p=1-\eta$. A falling price raises expenditure only when elasticity exceeds one, all else equal. Physical power demand further depends on energy per unit, hardware utilization and workload mix. This prevents an automatic inference from cheaper AI to higher semiconductor revenues or electricity prices.

Monitor security software, PKI and hardware suppliers, systems integration, cloud infrastructure and regulated adopters as distinct economic exposures, not a single thematic portfolio. For digital assets, separate protocol migration governance, custody/authorization exposure, liquidity and market-wide risk appetite. Neither technical exposure nor a speculative attack-cost report determines a token's fair value.

## 9. Identification and prediction designs

### Event study: disclosure and policy shocks

Use November 25, November 30, December 2, December 3 and December 5 as candidate event dates from the prior chronology; verify precise publication timestamps, time zones and first public availability before inclusion. Overlap, anticipation and weekend releases make simple daily attribution hazardous. Define the event at the first tradable observation, with separate conventions for continuous crypto markets. Estimate expected returns using a pre-event market/sector model:

$$ AR_{it}=r_{it}-\widehat{\alpha}_i-\widehat{\boldsymbol\beta}_i'\mathbf f_t,\qquad CAR_i=\sum_{t\in W}AR_{it}. $$

Compare exposed and less-exposed firms using pre-event exposure measures. Pre-register windows (e.g. first tradable session, three and ten sessions) and correct for multiple comparisons. Include concurrent macro news and earnings, examine placebo dates, report confidence intervals and sensitivity to factor models. With a common event and few independent shocks, cross-sectional sample size does not create independent event observations. Use suitable clustered or randomization inference and interpret as association unless identification is credible.

### Panel: adjustment and adoption

For firm or infrastructure cohort $i$, estimate

$$ y_{it}=a_i+d_t+\sum_{k\ne-1}\theta_k X_i\,1[t-t_0=k]+\gamma'Z_{it}+u_{it}. $$

$X_i$ is exposure fixed before the event; $y$ may be migration expenditure, bookings, renewal success or labour hours. The coefficient describes differential change, not the common policy effect absorbed by time fixed effects. Check pre-trends, changing composition, spillovers and simultaneous policies. CA-level concentration limits effective sample size; matched controls may share browser policy exposure. For staggered adoption use cohort-specific estimators rather than naive two-way fixed effects with heterogeneous treatment timing.

### Predictive model: real-time forecasting

For a chosen outcome $y$ and horizon $h$, use a parsimonious distributed-lag baseline:

$$ y_{t+h}=a_h+b_h y_t+\boldsymbol\theta_h'\mathbf x_t+\varepsilon_{t+h}. $$

Candidate inputs are capability-adjusted prices, accepted discovery rates, exposure-weighted announcements, completed migration and order backlogs. Estimate separately for monthly demand, quarterly earnings and daily market risk; do not mix frequencies without explicit aggregation or a mixed-frequency model. A local projection can characterize dynamic associations, but a causal impulse response requires an identified shock.

Use expanding-window or rolling-origin evaluation, vintage data, publication lags and embargoes for overlapping targets. Compare with persistence, historical mean, sector and macro baselines. For returns include transaction costs and liquidity in any simulated strategy; no strategy is proposed here. Report out-of-sample error, interval coverage and stability, not just in-sample significance. A feature only becomes a useful market predictor if it improves genuinely prospective forecasts.

## 10. Scenarios and observable discriminators

| Scenario | Leading evidence | Expected economic signature |
|---|---|---|
| S0: gradual efficiency | Falling price; stable validated output growth | Incremental adoption, modest adjustment |
| S1: discovery acceleration | Rising accepted resolution hazard across fields | More verification demand and faster innovation cycles |
| S2: coordination transition | Larger efficient teams, falling rework per accepted output | Changing firm boundaries, labour mix and unit costs |
| S3: defensive shock | Accelerated deadlines and verified implementation costs | Temporary capacity pressure, accelerated replacement |
| S4: joint transition | S1–S3 jointly observed | Competing innovation, assurance and infrastructure demands |

These scenarios overlap. No probabilities or target returns are assigned. The relevant strategic comparison is between capability diffusion and defensive migration horizons, with overlapping tasks and uncertain completion dates. A useful leading indicator is the fraction of exposed assets expected to remain at each deadline, not a guessed date of cryptographic collapse.

## 11. Collection and reproducibility plan

Phase A: reproduce Binder's ranked cohorts and cost calculations, retaining admission and result-family identifiers. Phase B: build a CA exposure panel using CCADB and certificate transparency snapshots, tracking actual replacement and expiry. Phase C: build a point-in-time capability and price panel with repeated standardized tasks. Phase D: join public financial and labour data, pre-register hypotheses and perform event and panel analyses. Phase E: run PN's controlled organizational experiment with fixed tasks and variable team structure.

Candidate public data sources include Epoch AI (capability/compute), zbMATH Open (bibliography), CCADB and CT logs (trust infrastructure), SEC EDGAR company filings (financial and risk disclosures), BLS and Census (labour and firm data), EIA (power), FRED (macro series), and appropriately licensed historical market data. These are collection targets, not datasets downloaded for this note.

Every row should include `observation_id`, `source_id`, `effective_at`, `available_at`, `retrieved_at`, `vintage`, `unit`, `population`, `admission`, `dependency_cluster` and `measurement_method`. Keep estimates and scenario inputs separate from observations; retain revisions. Store sensitive customer exposure in isolated workspaces. APR can preserve provenance of admitted snapshots but does not establish their truth. The ACH fixture remains a software development artifact, not an accredited intelligence register.

## 12. Implications for Prompt Neurons

PN's commercial hypothesis is that the scarce complement to inexpensive candidate intellectual output is a secure, repeatable organization that selects questions, validates evidence and delivers accepted decisions. Gerber's transferable business system becomes an experimentally assessable proposition: another authorized operator should complete a bounded case without founder context while meeting the same quality and handling contract.

Measure cost per accepted analytical deliverable, cycle time, rework, grounding errors, authorized information transfers, and independent handoff success. Compare single-agent and structured ACH/Disciple configurations using identical source packets and budgets. Include negative results and the cost of security review. Do not optimize raw throughput at the expense of assurance or customer confidentiality. The operational-security response-time problem is a separate metric: measure detection, decision and containment latency in authorized defensive exercises, not inferred attacker capability from general AI benchmarks.

These are research and product-design proposals. They do not authorize new expenditure, customer data ingestion or changes to PN's governance gates.

## Conclusion

The market-relevant variables are not simply model scores or cryptanalytic headlines. They are quality-adjusted input prices, accepted discovery productivity, coordination efficiency, diffusion, installed-stock exposure, adjustment capacity and the distribution of costs and surplus. The most immediately tractable natural experiment is the CA migration, paired with a replication of the mathematical discovery census. The larger ambition is a vintage-aware panel capable of distinguishing a genuine change in research productivity from changes in disclosure, research expenditure and market expectations.

No econometric model has been fitted in this note; no market data or historical returns have been collected. The proposed variables, signs and scenarios are hypotheses to test. Source reports have different accreditation levels and the confidential mathematics remains unverified. This document is research design, not financial advice or a prediction of securities prices.

## References and collection entry points

[1] Jared Kaplan, 4 Dec 2026, *Measuring model capabilities for pacing the frontier*. <https://www.anthropic.com/research/measuring-capabilities-pacing-frontier>

[2] Damon Binder, 2 Dec 2026, *Quantifying the mathocalypse*, including appendices. <https://defensesindepth.bio/quantifying-the-mathocalypse/>

[3] Alex Imas, Andrew Koh and Shane Legg, 29 Oct 2026, *The Economics of Intelligence*. <https://institute.deepmind.com/essays/the-economics-of-intelligence/>. Related formal paper: *Organizing Intelligence*, arXiv:2611.05417; full derivations not independently reviewed in this note.

[4] Ryan Hurst, 4 Dec 2026, *Why your CA is about to have a busy December*. <https://unmitigatedrisk.com/2026/12/why-your-ca-is-about-to-have-a-busy-december/>

[5] Google Trust Services, 3 Dec 2026, updated 5 Dec, *December 2026 – Issuing CA Defaults and Cryptographic Updates*. <https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults>

[6] Anthropic and OpenAI, 5 Dec 2026, joint statement on recent advances in cryptography. <https://www.anthropic.com/news/joint-statement-cryptography>

[7] Zvi Mowshowitz, 5 Dec 2026, *AI Makes Breakthroughs in Cryptography*. <https://thezvi.substack.com/p/ai-makes-breakthroughs-in-cryptography>

Conceptual background from the preceding PN research programme: Matthew Green, *Public Cryptanalytic Effort in the Age of AI*, v0.4; Christophe Chamley, *Rational Herds* (2004); Neil Gunther, *Guerrilla Capacity Planning* (2007); Michael Gerber, *The E-Myth Revisited*; Tecuci et al., *Intelligence Analysis as Discovery of Evidence, Hypotheses, and Arguments*. These are framework references, not freshly replicated empirical studies.

Data entry points: <https://epoch.ai/>; <https://zbmath.org/>; <https://www.ccadb.org/>; <https://www.sec.gov/edgar/search/>; <https://www.bls.gov/>; <https://www.census.gov/>; <https://www.eia.gov/>; <https://fred.stlouisfed.org/>.
