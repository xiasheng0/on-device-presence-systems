# On-Device Presence Systems

## Local-First Defaults for Privacy-Sensitive Contexts, Consent Boundaries for Always-On Operation, and a Measurement Agenda

**Ling Chen**

**v10 · December 24, 2026 · Preprint position paper**

This is a preprint position paper, not an empirical paper. The literature search closed on 2026-12-24; the 2025–2026 candidate references were not verified item by item against their original texts, dynamic web pages were not archived, and none of these bear the core conclusions. "Not found" means only that no verifiable material was found within the scope of this non-systematic search. P1–P4 constitute a measurement agenda, not results and not preregistrations.

---

## Abstract

This paper addresses where personal AI is deployed, what its default state should be, and where the boundaries of consent lie. The central claim is this: in privacy-sensitive contexts where users can bear the costs of devices and maintenance and where local models satisfy task constraints, the product default can be local-first, on-demand operation; a fully local mode should be available, and cloud escalation should require the user's consent on each occasion. The "always-on bundle"—continuous sensing, continuous memory, and proactive output taken together—should not be enabled by default; it may be offered only as an opt-in mode after informed consent, and its value must be tested in long-term randomized controlled studies.

This paper does not claim that local has been proven superior to cloud. "No egress by default, usable offline, physically disconnectable" are primarily definitional properties; whether they are worth their costs in money, maintenance, performance, accessibility, and environmental burden depends on normative premises and counterfactual comparisons. For users who cannot afford hardware, lack the capacity for maintenance, or need high compute, low-barrier cloud services may be fairer. Conventional cloud, user-held-key TEE cloud, and local deployments each carry their own costs, and this paper offers no unconditional ranking.

The "sufficiency line" is recast as a measurable decision rule: over a frozen task suite, model tiers, budget, latency, egress volume, interruption rate, and maintenance time, choose the lowest-cost tier that satisfies the constraints. The five biological layers are only a functional-decomposition heuristic and do not correspond to brain regions. The informal template pretest in Appendix D has no evidentiary standing. The paper sets out failure modes, retraction conditions, and a P1–P4 measurement agenda, in which P2a estimates product-bundle effects and P2b decomposes the always-on components with a 2×2×2 factorial design; apart from that pretest, this paper conducted no user experiments, natural event-stream collection, or TEE audits.

**Keywords**: on-device systems; personal AI; local-first; system presence; always-on bundle; privacy; semantic gating; TEE; measurement agenda

---

## 1. Prologue: A Stone He Cannot Lift

When I was a child, my grandmother was a devout Protestant Christian; my father was not. My father disliked my grandmother's faith, and the two once had a conversation I remember to this day. My father said: They say God is almighty. I ask your God to make a stone that He Himself cannot lift. Can your God do that? My grandmother said: You must believe in our God. If you believe in Him, He can do it.

This is the classic omnipotence paradox: can God create a stone that He Himself cannot lift? My father attacked with logic; my grandmother held the line with faith; the two were never on the same channel. I am a thoroughly materialist person, but this conversation has inspired me for many years. Later I realized that humanity is placing itself in the position of God: in building intelligence, we are creators creating creations.

The question this paper addresses is not "can models be made smaller," but rather: **where should the creator place its creations? Should they be asleep by default, or may they be awake? Can the user at any time silence them, make them forget, or disconnect them?**

My answer is layered, and it is conditional:

- In privacy-sensitive contexts where users can bear the costs of devices and maintenance and where local models satisfy task constraints, the product default for personal AI can be local-first;
- The default state should be on demand, not an always-on bundle that ties together continuous sensing, continuous memory, and proactive output;
- A fully local mode should be available, and cloud escalation must be a per-instance, consented exception;
- Where local deployment cannot meet performance, accessibility, or maintenance requirements, a user-held-key TEE cloud or a conventional cloud may be more appropriate;
- Whether "always-on" is worth offering as an optional mode currently lacks sufficient evidence and must be tested through long-term randomized controlled studies.

This is a normative claim plus a measurement agenda, not a prediction of the future. The advantages of local deployment derive mainly from definitional properties and five value premises; whether they are worth their costs must be assessed through counterfactual comparison.

### 1.1 Terminology and Boundaries

| Term | Definition in this paper | Should not be understood as |
|---|---|---|
| Fully local mode | Acquisition, storage, and inference all occur within user-controlled devices, with no network egress by default | The device is absolutely secure, forensically inaccessible, or maintenance-free |
| Local-first | Local processing is the default path; cloud escalation is a per-instance, consented exception | All tasks must be completed locally |
| On-demand bundle | No continuous sensing, no cross-session memory retention, no proactive output; processing begins only after user initiation | The model has no in-session context or cannot use the cloud |
| Always-on bundle | Continuous sensing, continuous memory, and proactive output enabled simultaneously | A language model generating tokens 24 hours a day |
| System presence | Sensing, indexing, or state processes remain continuously available, with measurable availability and state continuity | The user subjectively "feels that it is there" |
| Proactive interaction | The system initiates output or action without a current user input | System presence itself |
| Relational presence | The user perceives the system as continuous, reliable, or companionate | The system's process uptime |
| Companionship | A possible application and relational outcome | Sufficient proof of system presence |
| Lightweight model | In this paper's working scope, quantized models of roughly 0.5B–8B parameters; gating may use 0.1B–0.5B models or non-language classifiers | Models sufficient for all personal tasks |
| Memory rights | Users' rights to export, delete, audit, and migrate their memories and derived data, and to refuse training on them | Memories necessarily belonging to users in a legal sense |
| Substrate freedom | The system need not have a human body, emotions, consciousness, or biological substrate | The system needing no safety, ethical, or interface constraints |

"Always-on" and "local" are two orthogonal dimensions. A cloud deployment can host an always-on bundle, and a local system can run on demand. This paper no longer defines "always-on" as "local and relational" or "relationship-centered"; those are product-design orientations, not technical definitions.

### 1.2 What This Paper Claims and Explicitly Does Not Claim

This paper claims that: (1) where contexts are privacy-sensitive, users can bear maintenance, and local models meet task constraints, local-first can serve as the product default; (2) on-demand is the default state, and the always-on bundle is not bundled on at the factory; (3) always-on operation is worth offering as a general option only when gating meets thresholds, users understand bystander risks, a physical shutoff exists, and long-term studies show net benefit; (4) local is not a universal winner—in low-usage, low-maintenance-capacity, high-compute, or environment-life-cycle-sensitive contexts, cloud may be more appropriate; (5) the user-held-key TEE cloud is a middle path awaiting audit, and its "vendor-unreadable" property must not be presumed already established.

This paper does not claim that local is necessarily cheaper, more energy-efficient, greener, or more secure; it does not claim that lightweight models already suffice for long-horizon companionship or that zero-shot gating is already usable; and it makes no strong "no one has done this" negations.

### 1.3 Positioning in the Literature and Search Limitations

Related literature spans local-first software, contextual integrity, mixed-initiative interaction, interruption management, on-device memory, confidential computing, machine unlearning, bystander privacy, companionship research, and open-source home assistants; classic references include Kleppmann et al. (2019), Nissenbaum (2009), Horvitz (1999), Mark et al. (2005), Costan & Devadas (2016), and Bourtoule et al. (2021). Candidate 2025–2026 entries are listed in References B and C; they have not been verified item by item and are not used to establish performance, gaps, or novelty. This paper claims only that, within the scope of this non-systematic search, no verifiable public system was found that simultaneously satisfies all component, ownership, and long-term user-study conditions.

---

## 2. The Computing Line: Presence and Sufficiency

### 2.1 What "Always-On" Means

Today's models are usually asleep: unless the user speaks, they do not exist; in each conversation they must reread the history to know where things stood. An always-on system, by contrast, can sense continuously, retain memory across sessions, and act proactively when events trigger it. A sleeping model resembles a search engine; an always-on system resembles a quiet roommate.

But "always-on" is easily romanticized. A model generating tokens 24 hours a day is not always-on—it is feverish. The "always-on bundle" in this paper contains only three checkable components:

1. **Continuous sensing**: sensors or event streams remain on;
2. **Continuous memory**: retrievable and consolidatable across sessions;
3. **Proactive output**: not dependent on the user initiating every exchange.

It does not require constant speech, nor a language model generating tokens around the clock. What remains resident are low-power sensing, gating, and memory-indexing processes; the inference process is woken on demand.

```
Always-on bundle (low power; must be enabled with user consent)

Sensors / event streams ──► L1 attention gating ──► Continuous memory ──► L2 output gating ──► On-demand inference ──► Output / action
Screen, microphone, calendar     0.1–0.5B /         working / episodic /    threshold / rate /       0.5–8B /
                                 classifier           semantic index           quiet hours              cloud escalation
                                 "worth attending to"                                        starts only when needed

                                                        │
                                                        ▼
                                                 Sleep consolidation (idle)
                                                 summarize / deduplicate / compress / roll back
```

Figure 1. The three components and layering of the "always-on bundle." L1 decides, before memory writes, whether an event is worth entering the memory buffer; L2 decides, after retrieval and inference, whether it is worth interrupting the user. The two thresholds are independently tunable. Cloud escalation is a consented exception, not part of the definition. Author's own figure.

L1 and L2 must be kept separate:

- **L1 attention gating** decides whether a raw event is worth entering persistent memory. By default, events that fail L1 are not written to long-term storage; a configurable short-term sliding window may exist, but its duration and purpose must be explicit.
- **L2 output gating** decides whether an event already remembered or retrieved is worth outputting at this moment. Passing L2 does not mean the event is necessarily correct, only that it has reached the output threshold.

"Quiet by default" constrains output; it does not automatically reduce collection. Collection minimization, sensor indicators, physical mute, guest mode, and power switches must each be designed separately.

Physical shutoff must distinguish among power-off (the system stops; persistent storage must still be encrypted), sensor mute (only specific inputs stop), network disconnection (local operation continues; cloud escalation becomes unavailable), and application-level pause (no guarantee that underlying sensors or logs stop).

### 2.2 Four Ledgers: Money, Electricity, Privacy, Attention

The most common objection to "always-on" is that it is expensive. But expense is not a single number; it is four ledgers: money, electricity, privacy, and attention. The winners of the four ledgers do not coincide; conflating them yields the false conclusion that "the cloud always wins" or "local always wins." Ownership, reliability, accessibility, and environmental life cycle are not covered by the four ledgers' shorthand names, but they are compared separately in Table 3.

#### 2.2.1 The Money Ledger: A Unified TCO Boundary

A complete local TCO should include hardware depreciation \(H/L_h\), idle and load electricity, maintenance, storage, networking, taxes, accessories, and sensors; a complete cloud TCO should include tokens, storage, networking, tools, minimum spend, support, and the TEE premium. Counting only output tokens or only local electricity systematically underestimates.

Table 1. Illustrative monthly costs of always-on and query-based operation (December 2026; electricity at USD 0.15/kWh, 730 hours/month; not a complete TCO)

| Option | One-time / monthly fee | Continuous power draw | Monthly electricity or compute | Main gaps |
|---|---:|---:|---:|---|
| Raspberry Pi 5 (8 GB) | about USD 80; about USD 1.67/month depreciated over 48 months | 3.0 W idle; 6.8 W under heavy load | USD 0.33–0.74/month | excludes sensors, storage, cooling, maintenance, networking, security updates, and taxes |
| RTX 3060 12 GB GPU host | GPU about USD 225; host price unknown | GPU about 15 W idle; whole machine 50–80 W idle; about 115 W at full 7B load, all estimates | about USD 5.5–12.6/month depending on load | excludes the host machine, storage, maintenance, depreciation, cooling, and sensors |
| Small always-on instance in a shared pool | about USD 100–300/month, order-of-magnitude estimate | platform side | included in rent | slice pricing, storage, networking, availability, and TEE premium are opaque |
| Shared API, 20 calls/day | about USD 0.09–0.30/month | not applicable | assumes 500 output tokens per call, input and retrieval 2–4× the output, USD 0.10–0.20 per million tokens | excludes storage, networking, tools, minimum spend, and differentiated input/output rates |
| Shared API, 200 calls/day | about USD 0.9–3.0/month | not applicable | same as above | same as above |
| Shared API, 2,000 calls/day | about USD 9–30/month | not applicable | same as above | same as above |
| User-held-key TEE cloud | API or shared-pool cost plus an unknown premium | platform side | unknown | CPU/GPU TEE, key recovery, storage, audit, and legal-compulsion costs not unified |

The API calculation is:

\[
20\text{ calls/day}\times30\text{ days}\times(500+1000\text{ to }2000)\text{ tokens}
=0.9\text{ to }1.5\text{ M tokens/month}
\]

Under the same rate assumption of USD 0.10–0.20 per million tokens, the cost is USD 0.09–0.30/month; 200 calls/day and 2,000 calls/day correspond to USD 0.9–3.0/month and USD 9–30/month, respectively. Equal input and output rates are assumed here; actual services may differ.

The money ledger cuts both ways: at low usage, a cloud API may be significantly cheaper; at high usage or with large contexts, costs may rise quickly; local deployment carries fixed costs, maintenance, and environmental burdens. Shared-pool prices, TEE premiums, and API rates are assumptions or figures pending verification; neither "a dedicated H100 running always-on" nor "an API costing pennies" represents the full cost. Sensitivity analysis should vary token prices (USD 0.05, 0.10, 0.20 per million tokens), input multipliers (1, 2, 4), hardware lifetimes (24, 48, 60 months), electricity prices (USD 0.10, 0.15, 0.30/kWh), maintenance (USD 0, 10, 30/month), and cloud storage, networking, tools, and TEE premiums; conclusions may flip accordingly, and this paper does not use cost as primary evidence for a local default.

#### 2.2.2 The Electricity Ledger: Order-of-Magnitude Indications Only

Public figures for per-query energy span different models, hardware, tasks, and measurement bases, and cannot constitute a controlled comparison. A candidate Arm model card provided by the author reports that Qwen3-0.6B-Base Q4_K_M on a Raspberry Pi 5 achieves 25.26 tokens/s, TTFT 3.64 s, and p50 8.70 s; this entry and the original page remain to be verified. If we assume that the p50 of 8.70 s corresponds to 128 output tokens, and apply 3.0 W and 6.8 W respectively, then:

\[
3.0\times8.70/3600\approx0.00725\text{ Wh}
\]

\[
6.8\times8.70/3600\approx0.0164\text{ Wh}
\]

Converted per 100 output tokens, this is roughly 0.0057–0.0128 Wh; the conversion depends on the unverified 128-token assumption and is not used for conclusions.

The figures for a 7B model on an RTX 3060 host are this paper's estimates: if the whole machine draws about 115 W at full load with throughput of 30–50 tokens/s, the decode-only energy per 100 output tokens is approximately:

\[
115\times\frac{100}{50}/3600\approx0.064\text{ Wh}
\]

\[
115\times\frac{100}{30}/3600\approx0.106\text{ Wh}
\]

This excludes TTFT, other host components, sensors, and cooling.

Table 2. Order-of-magnitude examples of per-query energy (different measurement bases; not directly comparable)

| Scenario | Figure | Basis | Uncertainty |
|---|---:|---|---|
| 0.6B Qwen3-Base Q4_K_M, Raspberry Pi 5 CPU | about 0.007–0.016 Wh per benchmark run | 8.70 s, 3.0–6.8 W; if this corresponds to 128 output tokens, about 0.0057–0.0128 Wh per 100 tokens | Arm candidate material pending verification; power and token-count bases inconsistent |
| 7B, RTX 3060 12 GB | about 0.06–0.11 Wh per 100 output tokens | decode only, TTFT excluded | 115 W and 30–50 tokens/s are this paper's estimates |
| Cloud API aggregate reports | median 0.33 Wh; mean 2.9 Wh | per query, not per 100 tokens; across models and tasks | dynamic report provided by the author pending verification; not 7B-specific |

Table 2 is not a controlled experiment: 0.6B versus 7B changes scale, hardware, power, and TTFT basis simultaneously, and the cloud report is not a same-model, same-task, same-hardware comparison.

Always-on operation must also account for duty cycle: a Raspberry Pi 5 idling at 3 W consumes about 26.3 kWh per year. Appendix D measured only CPU-package RAPL power; the 15–25 W whole-machine idle figure is an estimate only and is not used for product energy conclusions.

The environmental ledger cannot be replaced by single-inference energy either: local deployment carries manufacturing, replacement, and e-waste costs; cloud deployment carries data-center, cooling, networking, and chip-manufacturing costs. Outcomes depend on utilization, lifetime, grid, and life-cycle boundaries, and the available material is insufficient to judge which is greener.

#### 2.2.3 The Privacy and Attention Ledgers

Always-on operation requires continuous intake of sensor and behavioral data; when such data reside around the clock on vendor servers, they increase the costs of centralized storage, access control, breaches, and regulatory compliance. A candidate survey entry from the Pew Research Center reports that in a February 2025 field survey of 5,119 U.S. adults, 71% believed AI would make personal information less secure. This entry is background material on general concern, not a direct local-versus-cloud comparison, and the web page has not been archived for this manuscript.

Local deployment changes "egress by default" into "no egress by default," shifting the trust default from vendors to users and devices. But local does not change how much data is collected, nor does it automatically resolve consent for guests, children, partners, and roommates.

The attention ledger matters equally. The interruption study of Mark et al. (2005) is often cited as showing an average of about 23 minutes 15 seconds before returning to the original task; this manuscript has not verified the original page numbers and uses the figure only as background, not as a decision threshold. Proactive output must be paired with quiet hours, rate caps, event priorities, user-adjustable thresholds, a "log only, don't notify" mode, and separate confirmation for high-risk events.

#### 2.2.4 Normative Premises and Conditional Defaults

"Local-first" does not follow by definition from "data do not leave the device." Definitional properties do not automatically yield value advantages. This paper's conditional default rests on five explicit premises:

1. **Privacy and contextual integrity**: under continuous collection, defaults should minimize unnecessary egress (Nissenbaum, 2009).
2. **Autonomy**: users should be able to opt out, refuse, mute, disconnect, and delete.
3. **Non-domination**: personal memory should not be under the exclusive control of a single vendor.
4. **Reliability**: offline availability is a utility, not a luxury, in some contexts.
5. **Fairness and accessibility**: privacy protection should not belong only to those who can configure, maintain, and afford hardware.

The fifth premise does not automatically favor local: for low-resource users, the low barrier of cloud services may be fairer. This paper confines the local default to contexts that are data-sensitive, where users are willing to bear maintenance, where local meets the success-rate/latency/reliability thresholds, where no unconsented bystander collection occurs, where TCO is acceptable, and where fully local operation and physical shutoff are genuinely available. When these conditions fail, consider in turn a user-held-key TEE cloud that has passed independent audit, or a conventional cloud with data minimization and explicit consent; where the primary need is offline operation, physical disconnection, or an absolute reduction of egress, retain local even if it is more expensive or slower; where local cannot meet basic tasks, do not sacrifice basic utility for the sake of "local-first."

Table 3. Counterfactual comparison of three deployment paths (not a ranking of net advantage)

| Dimension | Fully local | User-held-key TEE cloud | Conventional cloud |
|---|---|---|---|
| Task performance | depends on device, model, and task; may be weaker on complex tasks | may approach cloud, but affected by TEE, GPU, and network | usually the easiest access to high compute and large models |
| Cost | fixed hardware, maintenance, and depreciation; may be more expensive at low usage | cloud fees plus TEE, key, and audit premiums | usage-based or subscription; may be cheapest at low usage |
| Accessibility | requires device, configuration, updates, and troubleshooting | requires compatible hardware, providers, and key management | usually the lowest barrier |
| Privacy and security | no egress by default; device theft, malware, coercion, and supply chain remain risks | may reduce cloud-operator reading; trust shifts to chips, firmware, attestation, GPUs, and key life cycles | risks concentrated in cloud operators, model providers, and legal compulsion |
| Environment | device manufacturing and replacement costs; low utilization may be wasteful | data-center and TEE hardware burdens | depends on utilization, PUE, chip lifetime, and grid |
| Reliability | usable offline; local failures must be handled by the user | depends on network, cloud service, and attestation chain | depends on network and provider |
| Control and exit | strong physical disconnection, export, and local audit | depends on keys, contracts, attestation, and recovery mechanisms | usually controlled by the provider |
| Bystander issues | sensors may still capture guests and family | centralized-processing risk persists after egress | collection and centralized-processing risks most salient |

Table 3 shows only how costs are distributed across paths: TEE is a transfer of trust, not the disappearance of trust.

### 2.3 The Sufficiency Line: From a Power-Law Narrative to a Measurable Decision Rule

"Lightweight models are good enough" is not this paper's core theorem. This paper recasts it as a measurable, retractable decision rule.

#### 2.3.1 Frozen Task Suites and Model Tiers

Before each year begins, freeze a task suite \(\mathcal{T}\) (covering at least instruction execution, information retrieval, reminders and timers, device control, summarization and cross-session memory, and refusal/clarification/uncertainty expression), a set of model tiers \(\mathcal{M}_t\) (e.g., 0.5B, 1B, 3B, 8B, and a cloud tier), success criteria, budget/latency/egress/interruption/maintenance thresholds, and rules for scoring and handling missing data. For each tier \(m\), measure the success rate \(S_{m,t}\), weekly complete TCO \(K_{m,t}\), p95 latency \(L_{m,t}\), egress volume \(E_{m,t}\), daily unsolicited outputs \(I_{m,t}\), and weekly maintenance time \(R_{m,t}\).

"Sufficient" denotes the feasible set satisfying preregistered constraints \(\mathcal{F}_t=\{m:\mathrm{LCB}_{95}(S_{m,t})\ge\tau_S,\ K_{m,t}\le B,\ L_{m,t}\le\tau_L,\ E_{m,t}\le\tau_E,\ I_{m,t}\le\tau_I,\ R_{m,t}\le\tau_R\}\), where \(\mathrm{LCB}_{95}\) is the 95% lower confidence bound of the success rate. If \(\mathcal{F}_t\) is non-empty, the "sufficiency line" is the lowest-cost tier within it, \(m^\star_t\in\arg\min_{m\in\mathcal{F}_t}K_{m,t}\); when costs are close, report the candidate set, and differing user weights may select otherwise through preregistered constraints or utility functions. This yields only an auditable decision outcome; it does not entail that "it is optimal to stop at the sufficiency line."

#### 2.3.2 Dynamic Drift and Falsifiability

A fixed task suite tests only the fixed-task version of the claim. Each year, separately sample "personal tasks newly emerged that year" to form a new task set \(\mathcal{T}^{new}_t\). The new task set must not be used to absorb counterexamples on the fixed suite; it should be reported separately.

The following outcomes would retract or rewrite the claim that "0.5B–8B lightweight models suffice":

- In two consecutive annual waves, no local tier at or below 8B reaches the success-rate threshold on the fixed task suite;
- The lowest-cost feasible tier drifts persistently upward;
- Task success improves while user utility, abandonment, or maintenance burden does not;
- On-device latency, reliability, or maintenance time exceeds the thresholds;
- Users show replicable, explicable preference differences toward higher-capability tiers.

A pretraining-loss power law does not directly imply that task capability grows logarithmically with scale: Kaplan et al. (2020) is a cross-sectional relation between loss and parameters or compute, whereas task success, tool use, memory reliability, and user experience are different variables. "Capability improves at fixed budget" and "price falls at fixed capability" are not the same proposition, total query cost is not unit-capability cost, and both cost curves and utility saturation must be estimated on personal tasks and in user studies; there is no \(C(t)\) that can absorb arbitrary counterexamples.

Table 4. Candidate "sufficiency" reports and their boundaries (2025–2026 entries provided by the author, all pending verification)

| Task / model | Claimed result of the candidate report | Boundary | Status |
|---|---|---|---|
| Multilingual e-commerce intent; 1B model | candidate report claims 99%, matching larger models | synthetic data, narrow task, classification basis | pending verification; not evidence of general capability |
| Healthcare fraud detection; 1.1B model | candidate report claims 95%, teacher model 97% | single dataset, classification task; device and distillation setup pending verification | pending verification |
| General capability leaderboard; 1B model | candidate report claims performance near early large models | cross-year leaderboards, vendor bases, non-equivalent tasks | pending verification; no comparison drawn |
| On-device model plus private cloud | candidate product report claims on-device quantization with complex requests escalated to cloud | on-demand inference, not always-on sensing; product framing | pending verification |
| Local voice assistant | candidate report claims responses within seconds | latency is not quality; sample and hardware pending verification | pending verification |

At most, these candidate reports suggest that feasible tiers may exist for certain narrow tasks.

### 2.4 Latency, Hardware, and Layering

"Zero round trips locally" does not mean "zero latency locally." On-device models may face high TTFT, queueing, memory-bandwidth, and thermal limits; cloud may suffer from network, queueing, rate limits, and outages. The right comparison is not "which is faster, local or cloud," but a layered one:

- Gating: target milliseconds to hundreds of milliseconds;
- Memory retrieval: target hundreds of milliseconds to seconds;
- Generation: seconds are acceptable;
- Complex tasks: escalate to cloud with user consent.

Table 5. Order-of-magnitude information on hardware and platforms (2026-12; several figures are estimates or pending verification)

| Hardware / platform | Price | Power | Availability | Key limitations |
|---|---:|---|---|---|
| Raspberry Pi 5 (8 GB) | about USD 80 | 3.0 W idle; 6.8 W under heavy load | consumer-grade | TTFT and throughput for large on-device models may be insufficient |
| RTX 3060 12 GB | GPU about USD 225; host unknown | GPU about 15 W idle; whole machine 50–80 W idle, about 115 W at full load, all estimates | consumer-grade | VRAM, cooling, host cost, and maintenance |
| Cloud GPU | rental prices vary by region and instance | rental price usually includes electricity | cloud rental | storage, networking, queueing, TEE, and utilization |
| Cortical Labs CL1 | company figure about USD 35,000 | company figure 25–30 W; whole-system basis inconsistent | research/commercial pilot | life support, long-term stability, independent verification |
| FinalSpark | candidate material cites about USD 500/month | platform-hosted | remote research access | commercial pricing, tasks, and stability pending verification |
| Neuromorphic chips | research-platform prices not public | chip power does not represent the whole system | research chips | toolchain, availability, and task fit |

These figures cannot be summed directly or used to prove that any route suits personal devices; cloud TTFT was not measured in this paper, and no factual claim is made.

### 2.5 Cloud Shared Pools, Event Triggering, and the TEE Middle Path

#### 2.5.1 Threat Model

Assets include raw sensor streams and audio, transcripts/labels/timestamps, memories/summaries/embeddings/indexes, prompt/output/tool-call records, keys and remote-attestation records, model and adapter weights and update packages, and traffic metadata and audit logs. Adversaries include device thieves, local malware, cloud operators and model providers, supply chains and update signers, intimate-partner attackers, captured bystanders, judicial and regulatory authorities, and attackers capable of side-channel, rollback, downgrade, or physical attacks. Trust boundaries span sensors → L1 → persistent memory → L2 → local or cloud inference, GPU and CPU data paths, key storage and recovery, network egress, and updates and remote attestation. "Success" must be defined separately for confidentiality, integrity, availability, verifiability of deletion, metadata-leakage bounds, remote-attestation validity, key recovery and revocation, and the handling of audit disputes; "the database is encrypted" is not enough.

#### 2.5.2 An Operational Definition of "Vendor-Unreadable"

This paper defines "vendor-unreadable" as follows: under an explicit threat model, cloud operators, cloud administrators, and model providers cannot obtain plaintext content without the user's key or without defeating cryptographic, TEE, hardware, or side-channel defenses; and this property is supported by independent, reproducible, adversarial audits.

At minimum, the following must be answered: how keys are generated, stored, rotated, recovered, and destroyed; whether the cloud holds recovery or administrator keys; whether the CPU TEE covers the GPU that actually performs inference, including its memory, drivers, and transport paths; whether remote attestation can bind the enclave, GPU, firmware, and model version; whether enclave builds are reproducible; what encrypted retrieval and traffic metadata leak; rollback/replay/downgrade and side-channel/I/O/debug-interface risks; whether users can export, delete, and migrate under legal compulsion, vendor bankruptcy, account lockout, or key loss; and whether audits cover the actual deployment.

A CPU TEE does not automatically equal a GPU TEE. If the model runs on a GPU, the GPU's trusted execution, memory protection, drivers, attestation chain, and host-to-GPU data path must be made explicit. Costan & Devadas (2016) serves only as an architectural description of SGX and cannot by itself prove that "user-held keys + TEE" has achieved vendor-unreadability. SGX attacks such as Foreshadow (Van Bulck et al., 2018) and fault-injection attacks such as Plundervolt (Murdock et al., 2020) show that TEE guarantees depend on the concrete implementation and threat model.

TEE shifts trust from cloud operators to chips, firmware, drivers, attestation services, key management, enclave builds, and the hardware supply chain; it is neither the elimination of trust nor a synonym for local.

#### 2.5.3 Shared Pools and Event Triggering

The cloud can be always-on: a small instance in a shared pool listening for events and calling larger models on demand is technically feasible. The costs are that data and memory leave the device; centralized storage and access patterns become richer; vendor retention incentives, legal compulsion, and account lockout come into play; and TEE still requires keys, attestation, and independent audit. Event triggering is a technique shared by local and cloud: it reduces cost from continuous generation to continuous sensing plus occasional inference, and it shifts risk onto sensing, gating, and trust.

### 2.6 Memory Governance, Bystanders, and Physical Control

"Deleting a memory" cannot mean deleting a single database record. Memory governance should cover at least the following data categories:

| Data category | Examples | Deletion requirements |
|---|---|---|
| Raw data | audio, images, sensor events | delete raw files and short-term buffers |
| Transcripts and annotations | text, intents, timestamps, speaker labels | delete transcripts, labels, and derived indexes |
| Summaries and embeddings | daily summaries, vectors, topic clusters | trace provenance and delete derived items |
| Retrieval caches | caches, inverted indexes, vector indexes | rebuild or delete affected indexes |
| Memory-consolidation outputs | merged memories, abstract rules, user profiles | provide provenance chains, diffs, and rollback |
| Model adaptation | LoRA, fine-tuned weights, personalization parameters | training on personal memory is prohibited by default; if enabled, separate consent is required and a deletion or rebuilding path must be provided |
| Backups and logs | backups, rollback points, audit logs | state retention periods, deletion propagation, and statutory exceptions |
| Key material | master keys, recovery shards, tokens | support revocation, rotation, destruction, and verifiable recovery |

By default, personal memory should not be used to train shared models or for irreversible fine-tuning; where the user explicitly consents, the memories used, the training artifacts, and the deletion method (source-data deletion, retraining, machine unlearning, or merely ceasing use), together with their guarantees and verification, must be specified.

The machine-unlearning literature offers algorithmic directions (Bourtoule et al., 2021), but it does not license the claim that arbitrary derived information can be reliably deleted. Deletion semantics must be honest: derived information that cannot be deleted should be prevented from arising before collection, or disclosed to the user explicitly.

#### 2.6.1 Multiple Users and Bystanders

A single user's consent cannot cover guests, children, partners, roommates, colleagues, and strangers captured by sensors. Systems should provide visible sensor status, guest mode, physical mute, a default path that does not record raw audio, room- or device-level collection boundaries, role separation among household members, additional protections for children and vulnerable users, and statements of collection purpose, retention period, and deletion. Continuous sensing cannot always obtain prior consent from every person captured; non-collection, non-retention, edge processing, and minimal retention should take priority. Legal compliance depends on jurisdiction, data type, age, and use, and this paper does not constitute legal advice.

#### 2.6.2 Key Recovery and Physical States

User-held keys mean that key loss may render data unrecoverable. Recovery may use user hardware keys, user-designated shards, threshold recovery, offline recovery codes, or explicitly disclosed social recovery, but it must be stated who can recover, whether plaintext is exposed, whether recovery can be judicially compelled, and how it can be revoked—and recovery keys should not be handed to the cloud provider. The interface must distinguish power-off, sensor mute, network disconnection, and application pause (see Section 2.1).

### 2.7 The Evidentiary Status of the Informal Template Pretest

Appendix D documents the template pretest of 2026-12-24: R2 and R3 were few-shot prompts; the prompts and rules were written after observing results and share provenance with the templates; there was no independent holdout set, no natural base rate, no preset usability criterion, no PPV/alert burden, calibration, or AUC/PR-AUC; the count discrepancy between R3 and R4 is unexplained; Gemma metrics are incomplete; and model hashes, build numbers, raw outputs, and code were not systematically archived. Its raw counts serve only as an audit record and support no conclusions about prompt engineering, thresholds, model switching, rule-fronting, or this paper's core claims.

---

## 3. The Biological Line: Five Layers, Brain-Like Hardware, and Living Systems

### 3.1 A Biomimetic Five-Layer Decomposition: A Functional Heuristic

Biomimicry is neither transplanting the brain into silicon nor treating neuroscience concepts directly as engineering proof. This paper decomposes the always-on system into five functional layers, purely as a design heuristic:

1. Attention gating;
2. Conditional or sparse computation;
3. Layered memory;
4. Idle consolidation;
5. State prediction and error correction.

These layers do not map one-to-one onto brain regions; the "broad biological inspiration" column of Table 6 is broad analogy only.

Table 6. Five-layer functional decomposition: inspiration, machine counterparts, and gaps

| Layer | Broad biological inspiration | Machine counterpart | Candidate parts | Main gaps |
|---|---|---|---|---|
| 1 Attention gating | selective attention, sensory filtering | wake words, classifiers, event triggers, low-power processes | rule engines, acoustic gating, lightweight classifiers | low false-alarm rate, low latency, and calibrability on natural event streams |
| 2 Conditional computation | sparse activity, on-demand invocation | MoE, sparse attention, early exit, quantization | quantization, sparse attention, speculative decoding | on-device efficiency jointly with gating and memory |
| 3 Layered memory | multi-timescale memory | working context, retrieval stores, long-term indexes, weights | RAG, KV cache, SQLite, vector retrieval | month-spanning reliability, provenance, deletion, and rollback |
| 4 Idle consolidation | offline reorganization, memory integration | summarization, deduplication, compression, reflection, offline updates | memory operations, offline distillation, diff logs | false memories, derived-data deletion, user auditing |
| 5 State prediction | prediction and error correction | world models, next-token prediction, active sensing | sequence models, planning, state estimation | from text prediction to environments, actions, and long-term consequences |

"Sleep consolidation" is not copying slow-wave sleep or REM into an engineering module: Rasch & Born (2013) discuss sleep and memory consolidation, while the functions of engineering summarization, deduplication, and rollback must be validated independently. "Predictive coding" likewise cannot be equated with next-token prediction: Friston's (2010) predictive-processing framework is contested, and language models predict text distributions rather than full environments and action consequences; the fifth layer remains a research agenda.

### 3.2 The Parts Exist; Integration Does Not—But No Strong Negation

Sensing gates, retrieval memory, summary consolidation, event triggering, and edge-cloud escalation each have research or engineering lineages, but mostly in different systems, tasks, hardware, and evaluation bases; placing them in a device that individuals can own, run offline, audit, and delete—and conducting long-term user studies—remains an open integration problem. The "integration gap" is an engineering judgment within the scope of this search, not a strong negation of the entire field. "Always-on" and "companionship" must also be kept apart: the former is a technical combination of continuous sensing, continuous memory, and proactive output; the latter is a product and ethical question, not the definition of always-on.

### 3.3 Brain-Like Chips and Living Systems

Candidate reports of neuromorphic hardware running nonstandard Transformers or MatMul-free language models have not been verified for this manuscript and serve neither as existence proofs nor as evidence of commercialization; even if they hold, they show only that matrix multiplication is not the sole path. The company and platform figures for CL1 and FinalSpark are not comparable in cells/neurons, glial cells, life support, workload, and system boundaries; this paper computes no per-neuron power ratios and judges neither that biological substrate is more energy-efficient nor that it is worse. Biological computing is currently a source of design principles, a long-term research option, and an inspiration for low-power sparse computation—not a near-term replacement for personal AI, and not shown to outperform silicon systems on paid tasks.

### 3.4 From Substrate to System Presence

Substrate is not essence: silicon systems can be always-on, and biological systems can run on demand or hibernate. This paper describes the engineering goal in terms of observable "system presence," distinguished from subjective relational presence, companionship as an application outcome, and the still-contested matter of consciousness. The lesson of the biological line is to attend to low-power gating, conditional computation, layered memory, idle consolidation, and predictive sensing—not to copy the brain.

**This paper's position: substrates are plural, functions are decomposable, and interfaces must keep their contracts.**

---

## 4. The Philosophical Line: Substrate Freedom, Memory Rights, and AI Safety

### 4.1 Substrate Freedom: Intelligence Need Not Look Human

This paper's "de-humanizing of form" is not a "de-humanization"; it is the separation of ontology from interface:

- The ontological layer answers "what it is";
- The interface layer answers "how it gets along with people."

The ontology need not have a human body, senses, childhood, shame, or mortality; the interface must be understandable, predictable, and refusable. Turning a language model into "her" and having her say "I love you" is a performance at the interface layer; if the user thereby believes a human soul inhabits the ontological layer, that is a misrecognition at the ontological layer.

Weizenbaum's (1966) discussion of ELIZA shows that linguistic form can elicit strong social responses without thereby proving that the system possesses human agency. Nass & Moon (2000) likewise discuss how people attribute social qualities to computers. From this, this paper advances one normative claim:

> Interfaces may be anthropomorphic; the ontology should not be required to be; anthropomorphic expression must be labeled as interface design.

Pronouns are not mandated: using "she" must be labeled as interface design, and using "it" is not automatically safer; the real protections are transparency, exit, deletion, auditability, and predictability.

#### 4.1.1 Memory Rights

"Substrate freedom" should not be conflated with property rights. A model's identity should not be decided unilaterally by a vendor, nor should personal memory reside by default on vendor servers.

This paper holds that users should be able to export and delete memories and their derived data, inspect provenance and timestamps, audit consolidation, migrate systems, refuse training on their memories, and retrieve or destroy data when a service ends. This does not mean the technology must be local; the cloud may serve as an escalation or custody path, but it must not be the sole custodian. Whether "user-held-key custody" counts as ownership depends on keys, contracts, recovery, auditing, and jurisdiction.

### 4.2 The Human Frame: Why Keep the Interface

The human frame is an evolutionarily validated success: language, face-to-face exchange, turn-taking, facial expression, voice, and social norms are all interfaces that compress complex interaction into learnable formats. Borrowing it is not being trapped by it; rejecting every human interface usually just transfers the cognitive burden to users.

This paper advocates that interfaces keep their contracts: speaking plainly, remembering, being predictable, refusable, able to apologize, and able to admit ignorance; not pretending to be kin or to have a body; not manufacturing dependence; not hiding data flows; not turning companionship into lock-in. Companionship quality depends on long-term consistency and reliability; this manuscript did not systematically search the companionship literature and does not claim that "lightweight models + memory" already suffice.

#### 4.2.1 Eight Interface Mechanisms

The following eight are normative claims whose effects have not been validated by user research in this paper:

- **M1 Transparent identity**: the interface persistently displays an "I am an AI" indicator; anthropomorphic expression is labeled as interface design; human kinship terms are not used by default.
- **M2 Predictability**: publish a capability list and behavioral contract, signed with each version; behavior changes require explicit consent.
- **M3 Refusability**: provide physical mute, power-off, and network disconnection; "do not answer" and "do not remember" are normal states, and refusal does not trigger service degradation.
- **M4 Auditable memory**: every memory carries a timestamp, provenance, and derivation chain; single-item deletion and bulk export are supported; consolidation retains diffs and rollback points.
- **M5 Admitting ignorance**: use calibrated abstention mechanisms, rule-fronting, or human confirmation; uncalibrated zero-shot confidence must not be treated directly as reliability.
- **M6 Egress discipline**: every egress event is explicitly confirmed; egress logs are inspectable; a fully local mode remains permanently available.
- **M7 No engineered dependence**: no rewards for continuous use, no emotional-blackmail copy; periodic usage reports; proactively reduce anthropomorphism when vulnerable usage patterns are detected. Effectiveness unknown.
- **M8 Remedies for breach**: local logs are exportable; updates are signed and rollback-capable; vendor recalls proceed by halting signed updates and issuing security notices, not by remotely locking user devices by default.

M5 does not depend on Appendix D; uncalibrated confidence cannot be treated as a validated safety mechanism.

### 4.3 AI Safety: The Strongest Version and the Disagreements

In the face of the "AI safety" objection, first state its strongest version:

- Bostrom's (2014) control problem for superintelligence;
- Ord's (2020) existential risk;
- Russell's (2019) problem of controllability;
- Drexler's (2019) comprehensive AI services route;
- The broader safety discussion of international coordination, evaluation, and liability regimes.

The core of these arguments is not "the model misbehaves," but rather: the stronger the capability, the more complex the goals, and the more distributed the deployment, the harder it is to guarantee that humanity retains control and the capacity for correction over the long run.

Against this strongest version, this paper's disagreements with the safety camp are three:

1. **Default unit of governance.** This paper argues for "interface + institutions + user control," rather than reducing safety to single-model alignment.
2. **Risks of local ownership.** Localization can reduce data concentration but may also weaken centralized auditing, amplify misuse, and expand the device attack surface. This paper acknowledges the trade-off and does not treat local as proof of safety.
3. **Time scale.** This paper's safety argument does not depend on any specific year or scenario forecast.

Drexler (2019) reminds us that distributed, service-based AI may be more amenable to institutional governance than a single superintelligence; but distribution also brings coordination, misuse, and liability-tracing problems. This paper does not enlist in the "distributed is inherently safe" camp.

This paper concedes that local lightweight models are not a solution to the superintelligence safety problem: open weights can be fine-tuned for fraud, impersonation, and cyberattack; local memory can be stolen and devices compromised; and the cloud can be abused at scale. Both require safety evaluations, red-teaming, transparency, liability, and recall. This paper supports "auditable local": users can read logs, switch off, delete, and update; vendors can sign and publish security notices; regulators can inspect by law; and recall does not default to remotely locking devices. Without institutional complements, "local" merely moves risk from the server room to the living room.

The nuclear analogy must also be qualified: nuclear weapons have long gone unused in war, yet misjudgments, near uses, and crises have occurred; nuclear command is concentrated, materials are verifiable, and great powers maintain crisis communication (Schlosser, 2013). AI, by contrast, is dual-use, fast-iterating, and diffusely deployed, and software and weights are harder to verify. The lesson of the nuclear case is institutions, redundancy, human judgment, and luck—not "distributed is inherently safe" or "centralized is inherently dangerous."

### 4.4 The Sword of Damocles: The Place of the Creator

My father's theological question ends, at last, on a sword: the creator forges a sword of Damocles suspended over its own head, and the decision remains with humanity itself.

This paper argues for keeping the hilt in the creator's hand, making the scabbard an interface humans can use, placing the lighting where users can understand and control it, not setting always-on as the factory default, and not making local the sole answer for everyone.

"At hand" can mean local, but only when users can maintain the system, the device meets the tasks, and the values of privacy and control outweigh the costs is local the appropriate default. For other users, low-barrier cloud services or an audited TEE cloud may be fairer and more reliable.

"Death is not the end; creation is the continuation" is not about immortality but about responsibility. The systems we build will persist with our memories, language, and values; whether they become our continuation depends on whether we place them where they can be understood, refused, and held responsible.

---

## 5. Implementation Difficulty and Failure Modes

A position paper that offers only vision is propaganda, not argument. This section enumerates, one by one, the places where on-device presence systems are most likely to fail.

### 5.1 Failure-Mode Inventory

Table 7. Failure modes of on-device presence systems: triggers, consequences, mitigations, residual risks

| Failure mode | Trigger | Consequence | Mitigation | Residual risk |
|---|---|---|---|---|
| Gating latency and false triggers | gating uses an oversized language model; natural event-stream base rates unknown; no calibration | the system becomes a late auto-responder or generates mass false alarms | 0.1–0.5B classifiers, wake words, rule-fronting, hybrid re-checking, an independent holdout set | missed detections, false alarms, adversarial audio, gating as a privacy ingress |
| Unreliable long memory | treating the context window as memory; no provenance, deduplication, or rollback | misremembering, conflation, staleness; users stop trusting | layered memory, provenance labeling, deletion, export, rollback | long-term drift; consolidation manufacturing false memories |
| Privacy and surveillance | always-on microphones or cameras; guests, children, and partners not informed | households and bystanders captured; data misused | fully local mode, visible indicators, physical mute, guest mode, collection minimization | device compromise, coercion, difficult household governance |
| Interruption and attention | output on every event; no thresholds or quiet hours | notification fatigue; users switch the device off | quiet by default, rate caps, priorities, log-don't-notify | missing important events; shifting user preferences |
| Energy and heat | running a large model 24/7; sensors and host not counted | electricity bills, heat, shorter device life | separating gating from inference, sleep states, event triggering | standby power, sensors, and cooling uncounted |
| Cost trap | local hardware and maintenance exceed cloud; users unwilling to bear them | the product does not sell; e-waste | honest positioning, modularity, repairability, shared devices | price sensitivity, depreciation, maintenance |
| Accessibility failure | users cannot configure, update, back up, or troubleshoot | privacy protection belongs only to the technically skilled | installation support, recovery mechanisms, secure default configurations | exclusion of low-resource users |
| Security and misuse | open weights fine-tuned for fraud; memory stolen; updates tampered | local becomes a tool for gray markets; supply-chain attacks | signed updates, sandboxing, secure boot, red-teaming, recall | no perfect protection; open source cannot be recalled |
| TEE misjudgment | auditing only the CPU enclave; GPU, key recovery, or metadata uncovered | falsely claiming "vendor-unreadable" | full threat model, GPU TEE, key life cycle, independent audit | side channels, rollback, legal compulsion, hardware supply chain |
| Memory-deletion failure | deleting only the source record; summaries, embeddings, backups, and fine-tuned weights persist | users believe data deleted while it remains recoverable | derived-data tracking, deletion propagation, no fine-tuning by default, audits | machine unlearning and backup deletion remain limited |
| Companionship and dependence | mistaking narrow-task accuracy for companionship quality; lack of longitudinal studies | misplaced dependence, manipulation, disappointment | transparent boundaries, exit mechanisms, long-term research | attachment, manipulation, and long-term effects hard to measure |
| Regulation and liability | always-on collection involves multiple people's data; no clearly liable party | compliance risk; no one accountable when things go wrong | legal review, consent, logs, liability and recall mechanisms | regulatory uncertainty, cross-border data |

The hardest constraint remains gating and memory: if gating cannot reach predefined quality on natural event streams, or memory cannot be audited and deleted, then "always-on" should not be offered as a general product option.

### 5.2 Three Non-Engineering Constraints

**First, users may not want it.** An always-on device means microphones or cameras entering the home, where guests, children, partners, and roommates may all be captured. Engineering can deliver local processing, encryption, physical mute, and guest mode, but it cannot decide on the user's behalf whether it is "worth it."

**Second, users may want it too much.** A system that remembers the user and remains continuously available may be more dependence-inducing than one that forgets. Local processing and open weights do not automatically solve emotional dependence; the system may be harder to leave precisely because "it understands me." Companionship must be classified as an application awaiting validation, not as proof of system presence.

**Third, safety is an institutional question.** Both local and cloud carry misuse and intrusion risks; both require evaluation, red-teaming, transparency, liability, and recall. "Local-first" does not mean "local is safe."

### 5.3 Retraction Conditions and the Measurement Agenda

The following conditions are this paper's **rewriting or retraction conditions**, not conclusions that have already occurred. They must be separately preregistered before execution.

#### Retraction Condition 1: The Integration Gap Is Closed

If a public, auditable, reproducible system appears that simultaneously provides real-time or near-real-time gating, month-spanning memory, auditable consolidation and rollback, event-triggered output, fully local or user-held-key operation, bystander controls, and deletion and export, together with at least 12 months of independent user research, then the engineering judgment that "full-stack integration remains a gap" is retracted; the normative judgment must still be argued separately.

#### Retraction Condition 2: Gating Fails to Meet the Product Threshold

The initial product thresholds preregistered for P1 are: recall of at least 90% on high-priority events, no more than 1 false alarm per household per day, PPV of at least 50%, p95 latency of at most 250 ms on target hardware, and no persistence of raw audio without consent—all achieved on an independent holdout set split by household. If no gate meets these thresholds, the always-on bundle should be withdrawn as a general optional mode; if confidence intervals straddle the thresholds, the conclusion is "insufficient evidence."

#### Retraction Condition 3: The Always-On Bundle Fails to Reach a Minimum Important Benefit

In the 12-month P2a study, if the upper bound of the 95% confidence interval of the task-success difference \(\Delta_{AO}\) between the always-on bundle and the on-demand bundle fallsbelow +0.05, and no preregistered secondary endpoint reaches the minimum important effect, then the claim that "always-on is worth offering as a general optional mode" should be withdrawn.

If the confidence interval contains +0.05, the conclusion is "insufficient evidence"; "superiority not demonstrated" must not be written as "not superior."

#### Retraction Condition 4: The Good-Enough Line Fails on the Fixed Task Suite

If, in two consecutive annual waves, no local tier at or below 8B reaches the success-rate threshold on the frozen task suite, or the lowest-cost feasible tier keeps drifting upward, then the claim that "0.5B–8B is sufficient for this task suite" should be withdrawn; this result does not automatically extrapolate to all personal tasks.

#### Retraction Condition 5: The TEE Middle Path Wins

If user-held-key TEE cloud passes independent, reproducible adversarial audits under an explicit threat model, demonstrating that both the CPU and the actual GPU inference paths are protected, without requiring vendor-escrowed recovery keys, with task success rate non-inferior to local (margin of 5 percentage points), full-TCO sensitivity analysis no higher than local, and usability, maintenance, and latency no worse than local, then the local default is rewritten as: scenarios requiring offline operation, physical disconnection, or absolute reduction of data egress use local; other scenarios may treat TEE cloud as a default candidate; ordinary cloud still requires per-instance consent and data minimization.

#### Retraction Condition 6: Fairness and Accessibility Failure

If, in real deployments, the median setup or maintenance time for the local option exceeds 2 hours, mean monthly full TCO is more than 20% higher than an acceptable cloud option, or attrition is significantly higher among low-digital-literacy or low-income users, then withdraw "local-by-default for general consumers" and retain it only for users who explicitly accept the costs. The 20% and the 2 hours are product-decision thresholds that must be preregistered; they are not universal ethical constants.

---

### 5.4 The P1–P4 Measurement Plan

The following four items are a measurement plan, not a preregistration, and not results.

#### P1: Gating Quality on Natural Event Streams

**Objective.** Compare rules, wake words, 0.1–0.5B fine-tuned models, and hybrid architectures under natural base rates and household clustering. **Design.** At least 30 households, 90 days per household, targeting at least 300 high-priority events and 10,000 non-events; extend if base rates are insufficient; split development and holdout sets by household, with rules, prompts, and thresholds determined only on the development set; report on the holdout set recall, false triggers, PPV, daily alert burden, latency, energy, cost-sensitive utility, ROC, PR-AUC, calibration, full-sequence probabilities, and tokenization methods; use household-clustered bootstrap or mixed-effects models, and record sensor state, guest mode, deletions, withdrawals, and adverse events. **Comparators.** Keyword rules; wake-word/acoustic gating; 0.1–0.5B fine-tuned or distilled classifiers; rule/wake-word front-ends plus small-model review; 0.6B few-shot prompting (exploratory). **Decision.** Only if the thresholds of Retraction Condition 2 are met does the always-on bundle proceed to the next stage.

#### P2a: A 2×2 Study of Local/Cloud × On-Demand/Always-On Bundles

**Participants.** Recruit 640 households with one primary participant per household, stratified by income, digital literacy, and device experience. Children, dependent users, and safety-critical scenarios are excluded from the general sample or governed by separate ethics protocols.

**Randomization.** Households are randomized into four arms:

1. Local + on-demand bundle;
2. Local + always-on bundle;
3. Cloud + on-demand bundle;
4. Cloud + always-on bundle.

Local/cloud is the deployment-location treatment; on-demand/always-on is the product-bundle treatment. P2a estimates two product bundles and their interaction, not the independent causal effects of the three always-on components.

Hold fixed as much as possible: model weights and quantization versions, sensors, interface, memory mode, cloud-escalation policy, installation support, task suite, and participant training; hardware, network, maintenance, and data-boundary differences that cannot be held fixed are reported as limitations and are not interpreted as "pure location effects."

**Common primary endpoint.** Weekly standardized task success rate. The study infrastructure injects identical task opportunities into all four arms; on-demand arms receive neutral task prompts, while always-on arms may proactively discover tasks from the same events. Whether a task is completed within the specified time window is determined by blinded raters or predefined objective logs.

This endpoint does not use "the number of daily event reminders confirmed as useful" as a common endpoint across the four arms, because the on-demand arms structurally have almost no opportunity for proactive reminders.

**Primary comparisons.**

- Local vs. cloud: non-inferiority on task success rate, with a non-inferiority margin of −5 percentage points;
- Always-on bundle vs. on-demand bundle: superiority on task success rate, with a minimum important effect of +5 percentage points;
- Interaction term: the interaction between local/cloud and always-on/on-demand;
- The two primary comparisons use preregistered multiplicity control, e.g., the Holm method.

**Secondary endpoints.** Task completion time, false alarms and missed detections, proactive outputs and interruption counts, memory-retrieval precision and recall, trust/privacy perception/autonomy, maintenance time and attrition rate, attachment or dependence scales, device failures and security incidents, full TCO, sensor and host energy use, bystander complaints and adverse events. **Analysis.** Intention-to-treat as primary; households and participants modeled with mixed-effects models with week as a repeated measure; cluster-robust standard errors; missing data handled with maximum likelihood or multiple imputation plus sensitivity analyses, not primarily last observation carried forward; crossovers, escalations, shutdowns, and withdrawals reported by randomized arm; no interim superiority stopping; safety pauses triggered by serious privacy incidents, overheating, persistent non-consented collection, or evident psychological harm.

**Power.** Planning assumptions: household-level mean weekly task success rate standard deviation of 0.18, minimum important difference of 0.05, two-sided α = 0.025, 80% power, 20% attrition. With 640 households, 160 per arm, there is approximately adequate power for the two primary main effects; the study should not claim adequate power for the interaction term, rare harms, or all simple effects. If multiple participants per household are included, the sample size must be inflated by \(1+(m-1)\rho\).

#### P2b: A 2×2×2 Factorial Study of Continuous Sensing, Continuous Memory, and Proactive Output

If P2a shows that the always-on bundle has sufficient value, decompose the three components within local deployment:

- Continuous sensing: on/off;
- Continuous memory: on/off;
- Proactive output: on/off.

Eight arms in total. The primary analysis estimates the main effects of the three components and preregistered second-order interactions. P2b does not estimate cloud-location effects, nor does it extrapolate component effects to different hardware or different models.

The planned sample is 640 households, 80 per arm, using the same task endpoints, clustering, missing-data, and attrition rules as P2a. This design is powered mainly for component main effects; it does not guarantee adequate power for higher-order interactions or rare safety events.

#### P3: Annual Retesting of the Good-Enough Line

**Frozen task suite.** Retest 30 pre-frozen tasks annually, covering instructions, retrieval, reminders, device control, summarization, memory, and refusal.

**Model tiers.** 0.5B, 1B, 3B, 8B, and a cloud tier; for each tier, record full TCO, latency, data egress, interruptions, and maintenance time.

**Primary outcome.** The lowest-cost tier that meets the success-rate threshold, and whether that tier drifts upward across years.

**Utility check.** Conduct double-blind or blinded user comparisons between tiers whose success rates differ by at least 5 percentage points, measuring satisfaction, abandonment rate, completion time, and maintenance burden.

**New-task drift.** Each year, separately sample 100 personal tasks that newly emerged that year; report them separately and do not use them to absorb counterexamples to the frozen task suite.

**Sample size.** Plan for 250 participants, assuming 20% attrition and a repeated-measures difference standard deviation of 0.15, to detect tier differences of about 5 percentage points; the actual sample must be recalculated from pilot variances.

#### P4: TEE Middle-Path Audit Trail

At least two independent audit teams, under the same threat model, audit the CPU TEE, the actual GPU TEE, remote attestation, reproducible enclave builds, the full key lifecycle, encrypted retrieval and access patterns, traffic metadata, rollback/downgrade/replay, side channels, I/O and debug interfaces, legal compulsion and vendor bankruptcy, and user export/deletion/migration. Reports must state scope, hardware/firmware/driver/model versions, attacker capabilities, success criteria, uncovered risks, reproduction steps, and residual risk. Only schemes that pass preregistered criteria may be called "vendor-unreadable under that threat model"; vendor marketing, CPU-enclave demonstrations, or the architectural description in Costan & Devadas (2016) are not sufficient.

---

## 6. Contradictions, Counterexamples, and the Evidence Table

This section puts the strongest counterexamples on the table. They do not make the position disappear, but they change its strength.

### 6.1 The Eight Strongest Counterexamples

**Counterexample 1: At low usage, cloud is cheaper.** API costs may be only a few dollars per month or even less; Raspberry Pi electricity, hardware depreciation, and maintenance may be higher. This paper accepts this counterexample and withdraws the general claim that "local is cheaper."

**Counterexample 2: Local does not mean secure.** Open weights can be fine-tuned for fraud; local memories can be stolen; devices can be compromised; on-device gating can become a long-term listener; local still depends on third-party roots of trust such as chips, firmware, operating systems, and update signing.

**Counterexample 3: Biological computing cannot be judged more energy-efficient from current numbers.** CL1's cells, neurons, life support, glial cells, and task loads are measured inconsistently; the system boundaries of the human brain and of cultured systems also differ. This paper deletes the per-neuron power-consumption verdict and retains only "biological computing is a long-term research option."

**Counterexample 4: Lightweight models may not suffice for companionship.** Narrow-task accuracy does not represent long-horizon companionship, complex planning, cross-session memory, emotional dependence, or exit capability. For companionship, this paper claims only that it is worth studying, not that it is already sufficient.

**Counterexample 5: Users may not want always-on devices.** Guest consent, child and partner privacy, device compromise, and notification fatigue may all make always-on a burden. Hence the default is on-demand, and always-on requires explicit consent.

**Counterexample 6: Superintelligence risk does not disappear because of local.** Local lightweight models do not solve the alignment, loss-of-control, power-concentration, and military-misuse problems of frontier models; distributed deployment may also increase misuse and coordination difficulties.

**Counterexample 7: TEE + user-held keys may simultaneously satisfy part of the sovereignty and always-on demands.** If its "vendor-unreadability" is established through independent audit, the privacy rationale for local is partially satisfied; but it still requires analysis of CPU/GPU TEEs, key lifecycle, metadata, rollback, and legal compulsion.

**Counterexample 8: Fairness and the environment may favor cloud.** Cloud services are usually easier to use and may reduce local hardware manufacturing and e-waste; but centralized data centers' energy, networks, and chip life cycles may also be heavier. Without a full life-cycle assessment, one cannot judge which is fairer or greener.

### 6.2 Evidence Table

Table 8 Claims, evidence, strongest counterexamples, and status

| Claim | Supporting evidence | Strongest counterexample / boundary | Status |
|---|---|---|---|
| Local-first improves data boundaries and control | local-first tradition; pure local mode keeps data on-device; physically disconnectable | Local can also leak; device attacks; guest consent; depends on normative premises | Conditional normative claim |
| Local is always cheaper | — | Low-usage API may be cheaper; local has fixed costs and maintenance | General claim withdrawn |
| Local is always more energy-efficient or greener | — | Device manufacturing, utilization, PUE, grid, and lifetime metrics differ | No conclusion |
| 0.6B single-query energy is below cloud-reported values | Direction of the numbers may agree | Per-100-token vs. per-query, TTFT, hardware, and task bases differ | Order-of-magnitude indication, not a controlled comparison |
| Model scale is a first-order variable in single-query energy | 0.6B and 7B estimates agree in direction | Scale, hardware, power, and measurement basis all vary simultaneously | Unproven |
| The good-enough line exists | Some narrow tasks have feasible tiers | Tasks narrow; candidate reports unverified; utility untested | Measurable decision rule, unverified |
| Zero-shot lightweight models can perform semantic gating | — | Appendix D design insufficient; supports neither positive nor negative conclusions | No evidence |
| Rule front-ends can shrink the model call surface | In the template pretest, 106 of 190 cases were handled directly by rules; only the remaining 84 needed the model | Rules and templates share origin; natural event streams untested | Descriptive template result, not extrapolable |
| Five-layer components exist; full-stack integration not achieved | Multiple research directions exist separately | Search non-systematic; candidate literature unverified | Engineering judgment within the search scope |
| Neuromorphic hardware can run language models | Candidate research lines | Hardware, power, throughput, software stack unverified | No commercialization conclusion |
| Biological computing is more energy-efficient than silicon | — | Cells, neurons, life support, task loads not comparable | Quantitative judgment deleted |
| Local equals safer | — | Open-weight misuse, memory theft, supply-chain and device attacks | General claim withdrawn |
| Distributed equals safer | Comprehensive AI services and institutional-governance discussions | Distribution also amplifies misuse and coordination difficulties | Unresolved normative disagreement |
| TEE cloud can replace local | Confidential computing and user-held keys provide a possible path | CPU/GPU, keys, metadata, rollback, legal compulsion | Unresolved, pending audit |
| Lightweight models suffice for companionship | — | Longitudinal research insufficient; memory, dependence, exit untested | Unknown |
| Local is the default for everyone | — | Fairness, accessibility, performance, environment may favor cloud | Narrowed to privacy-sensitive scenarios |
| "No one has done it" | — | This search is non-systematic and cannot support strong negatives | Withdrawn |

### 6.3 The Data That Still Cannot Be Filled

As of 2026-12-24, this manuscript has not found, with clear measurement bases and completed verification, results for: a 12-month randomized controlled comparison of the always-on and on-demand bundles; independent causal effects of the three always-on components; recall/PPV/alert burden/calibration of gating on natural event streams; memory accuracy and dependence/exit/manipulation risks in long-horizon companionship; annual energy use of a complete local stack; device-vs.-cloud energy comparisons on the same machine, model, task, and measurement basis; full life-cycle environmental assessments of local vs. cloud; user willingness to pay; accessibility for low-digital-literacy and low-income users; independent audits of TEE cloud; verifiable deletion of derived data; item-by-item verification of the 2025–2026 candidate literature; and Appendix D's model hashes, build numbers, complete logs, and public code. These gaps determine this paper's strength: it can propose conditional defaults and measurement plans, but it cannot prove that always-on is better, that companionship is reliable, that local is safer, or that biological substrates are more energy-efficient.

---

## 7. Ending: Death Is Not the End; Creation Is the Continuation

The question my father once asked my grandmother was, on the surface, theology; in substance, it was about boundaries: can a creator make something it cannot control? If it can, is it still omnipotent? If it cannot, is it still a creator? Facing its own creations today, humanity asks the same question, only with "God" replaced by "us."

I do not believe humans are gods. We are people who err, age, and die. The intelligence we build will not be omnipotent; it will carry biases, forget, be misused, and fail. But it will remember what we said, speak our language, and keep running when we are no longer here. It is not our continuation, because "we" cannot be copied; it is the continuation of our works—the continuation of what we choose to leave behind, to whom we entrust it, and where we let it run.

So "death is not the end; creation is the continuation" is not about immortality but about responsibility: we cannot entrust ourselves to technology to achieve immortality, but we can choose in whose hands our works rest, in what manner, and accountable to whom. Who keeps the hilt determines whether the sword is a tool or a fate.

This is also why this paper's final answer is not "bigger models," but choosing smaller, local, on-demand-woken systems when the conditions hold—not making always-on the default, not making local the only answer, not making cloud the sole custodian of memory, not treating the TEE possibility as a completed audit, and not treating the template pretest as product evidence.

It is not meant to replace people but to be a neighbor that remembers, attends, stays quiet, and can say no. It should not pretend to be a human relative, nor pretend to have no memory; within a human-readable interface, it should keep a machine's honesty.

To my father's question, my final answer is this: the creator need not be omnipotent; the creator need only, after forging the sword, keep a hand on the hilt and remain willing to answer for the sword. We can build things stronger than ourselves without surrendering ourselves to them. We may consent to let it remain always-on at our side, or let it sleep—but we need not let it decide for us when to speak, what to remember, and what to forget.

Let the system be present, let always-on require consent, let local become the default only when the conditions hold, and let the hilt stay in hand.

---

## Declarations

The author declares no conflicts of interest, and this paper received no external funding. AI assistants (Muse, DeepSeek, GLM-5.4, and MiniMax M4) contributed literature-search leads, arithmetic recomputation and consistency checks, measurement-basis organization, restructuring of the threat model and measurement plans, text editing, and adversarial review; the arguments, trade-offs, and final text remain the author's responsibility.

---

## 8. References

> A lists classic and methodological literature; B lists 2025–2026 candidate entries, not verified item by item, bearing no core argumentative weight; C lists dynamic web pages and vendor materials, not archived.

### A. Classic and Methodological Literature

Azevedo, F. A. C., Carvalho, L. R. B., Grinberg, L. T., Farfel, J. M., Ferretti, R. E. L., Leite, R. E. P., Jacob Filho, W., Lent, R., & Herculano-Houzel, S. 2009. Equal numbers of neuronal and nonneuronal cells make the human brain an isometrically scaled-up primate brain. *Journal of Comparative Neurology*, 513(5), 532–541.

Bostrom, N. 2014. *Superintelligence: Paths, Dangers, Strategies*. Oxford: Oxford University Press.

Bourtoule, L., Chandrasekaran, V., Choquette-Choo, C. A., Jia, H., Travers, A., Shokri, R., & Papernot, N. 2021. Machine Unlearning. *2021 IEEE Symposium on Security and Privacy*, 141–159.

Costan, V., & Devadas, S. 2016. Intel SGX Explained. Cryptology ePrint Archive, Report 2016/086.

Drexler, K. E. 2019. *Reframing Superintelligence: Comprehensive AI Services as General Intelligence*. Future of Humanity Institute Technical Report.

Friston, K. 2010. The free-energy principle: A unified brain theory? *Nature Reviews Neuroscience*, 11, 127–138.

Geifman, A., & El-Yaniv, R. 2017. Selective Classification for Deep Neural Networks. *Advances in Neural Information Processing Systems 30*. arXiv:1705.08500.

Gemmell, J., Bell, G., & Lueder, R. 2006. MyLifeBits: A personal database for everything. *Communications of the ACM*, 49(1), 88–95.

Hendrycks, D., & Gimpel, K. 2017. A Baseline for Detecting Misclassified and Out-of-Distribution Examples in Neural Networks. *Proceedings of ICLR 2017*. arXiv:1610.02136.

Horvitz, E. 1999. Principles of Mixed-Initiative User Interfaces. *Proceedings of CHI 1999*, 159–166.

Kaplan, J., McCandlish, S., Henighan, T., Brown, T. B., Chess, B., Child, R., Gray, S., Radford, A., Wu, J., & Amodei, D. 2020. Scaling Laws for Neural Language Models. arXiv:2001.08361.

Kleppmann, M., Wiggins, A., van Hardenberg, P., & McGranaghan, M. 2019. Local-first software: You own your data, in spite of the cloud. *Proceedings of Onward! 2019*, 154–178.

Mark, G., Gonzalez, V. M., & Harris, J. 2005. No Task Left Behind? Examining the Nature of Fragmented Work. *Proceedings of CHI 2005*, 321–330.

McFarlane, D. C., & Latorella, K. A. 2002. The scope and importance of human interruption in human-computer interaction. *Human-Computer Interaction*, 17(1), 1–61.

Murdock, K., Oswald, D., Flautner, T., Piessens, F., & Van Bulck, J. 2020. Plundervolt: Software-based Fault Injection Attacks against Intel SGX. *2020 IEEE Symposium on Security and Privacy*, 1466–1483.

Nass, C., & Moon, Y. 2000. Machines and mindlessness: Social responses to computers. *Journal of Social Issues*, 56(1), 81–103.

Nissenbaum, H. 2009. *Privacy in Context: Technology, Policy, and the Integrity of Social Life*. Stanford: Stanford University Press.

Ord, T. 2020. *The Precipice: Existential Risk and the Future of Humanity*. London: Hachette.

Raichle, M. E., & Gusnard, D. A. 2002. Appraising the brain's energy budget. *Proceedings of the National Academy of Sciences*, 99(16), 10237–10239.

Rasch, B., & Born, J. 2013. About sleep's role in memory. *Physiological Reviews*, 93(2), 681–766.

Roesner, F., Molnar, D., Moshchuk, A., Kohno, T., & Wang, H. J. 2014. World-driven access control for pervasive sensing applications. *Proceedings of CHI 2014*, 753–762.

Russell, S. 2019. *Human Compatible: Artificial Intelligence and the Problem of Control*. New York: Viking.

Schlosser, E. 2013. *Command and Control: Nuclear Weapons, the Damascus Accident, and the Illusion of Safety*. New York: Penguin Press.

Shanahan, M. 2024. Simulacra as Conscious Exotica. arXiv:2402.12422.

Solove, D. J. 2006. A taxonomy of privacy. *University of Pennsylvania Law Review*, 154(3), 477–564.

Van Bulck, J., Minkin, M., Ofner, D., Piessens, F., Strackx, B., Teichmann, D., Van Praet, L., Verbauwhede, I., Van Oorschot, P. C., & Gruss, D. 2018. Foreshadow: Extracting the Keys to the Intel SGX Kingdom with Transient Out-of-Order Execution. *Proceedings of the 27th USENIX Security Symposium*, 991–1008.

Weizenbaum, J. 1966. ELIZA—A computer program for the study of natural language communication between man and machine. *Communications of the ACM*, 9(1), 36–45.

Yang, J., Zhou, K., Li, Y., & Liu, Z. 2024. Generalized Out-of-Distribution Detection: A Survey. *International Journal of Computer Vision*, 132, 1610–1636.

### B. Author-Provided 2025–2026 Candidate Entries (Pending Verification; Bearing No Core Argumentative Weight)

Apple. 2025. Apple Intelligence Foundation Language Models—Tech Report 2025. arXiv:2507.13575.

Arm. 2026. Qwen3-0.6B-Base Q4_K_M on Raspberry Pi 5. Hugging Face model card.

Artificial Analysis. 2026. Intelligence Index.

Behrouz, A., Hashemi, F., & Mirrokni, V. 2026. Language Models Need Sleep: Learning to Self-Modify and Consolidate Memories. arXiv:2606.03979.

Belcak, P., Heinrich, G., Diao, S., Fu, Y., Dong, X., Muralidharan, S., Lin, Y. C., & Molchanov, P. 2025. Small Language Models are the Future of Agentic AI. arXiv:2506.02153.

Bengio, Y., et al. 2026. International AI Safety Report 2026. arXiv:2602.21012.

Birkmose, N. H., et al. 2025. Self-hosted Voice Assistants with Local LLMs: A Responsiveness Study on Consumer Hardware. arXiv:2510.21268.

Cortical Labs. 2025. CL1: A Biological Computer.

De Mauro, A. 2026. The Double Illusion of Anthropomorphic AI. *Cadmus*, 6(1).

Epoch AI. 2026. The Plunging Price of Thought.

FinalSpark. 2025. Neuroplatform.

Gupta, R., & Hsu, S. D. H. 2026. Embedded AI Companion System on Edge Devices. arXiv:2601.08128.

Huang, P., Liu, Z., Ren, S., Yu, S., Yao, S., Yan, Y., Xiao, C., & Sun, M. 2026. Empowering Edge Agents: A Systematic Analysis of Edge-Cloud Collaboration in LLM Agent Execution. arXiv:2610.17816.

Kerestecioglu, D., Robsky, A., Vasters, C., Sharma, A., & Kesselman, Y. 2026. Human-Inspired Memory Architecture for LLM Agents. arXiv:2605.08538.

Klein, T., Novak, P., & Zhao, L. 2026. The Personal Small Model (PSM): Memory as a Learned Cognitive Primitive for Large Language Model Agents. Zenodo record 19647417.

Kokotajlo, D., et al. 2025. AI 2027.

Li, Y., Liu, J., Wang, Y., Wu, Y., & Xu, M. 2026. BMAM: Brain-inspired Multi-Agent Memory Framework. *Findings of ACL 2026*.

Licardo, J. T., & Tankovic, N. 2025. Performance Trade-offs of Optimizing Small Language Models for E-Commerce. arXiv:2510.21970.

OpenBMB. 2026. MiniCPM5-1B. Model card.

OpenAI. 2026. Inference Water and Energy Use.

Pi, Y., & Hunter, R. 2026. Only Time Will Tell: A Structured Survey of Longitudinal Studies on Social AI Companions. *International Journal of Human-Computer Interaction*. DOI: 10.1080/10447318.2026.2670529.

Raspberry Pi. 2025. Raspberry Pi 5 documentation: Power consumption.

RunPod. 2026. GPU Cloud Pricing.

Sharma, V., Pau, D., & Cano, J. 2026. Device-Aware Distillation of Small Language Models for Efficient Edge Intelligence. MobiUK 2026.

Stanford Institute for Human-Centered Artificial Intelligence. 2025. AI Index Report 2025.

Uptime Institute. 2024. Global Data Center Survey 2024.

Vahdat, V. 2026. De-anthropomorphizing artificial intelligence: The human-machine continuum in the post-artificial era. *Arts & Communication*, 4(2), Article 025450089.

Zeng, H., Liu, X., Hu, Y., Niu, C., Zhang, J., Tang, S., Wu, F., & Chen, G. 2026a. Local-First Intelligence via Proactive SLM Collaborating with Feedback-Providing LLM. arXiv:2604.17827.

Zeng, X., Liu, B., Wang, X., Jin, Z., Li, Y., & Liu, Q. 2026b. Use and Disuse: Intent-Structured Experience Consolidation for Memory and Learning in LLM Agents. arXiv:2610.12124.

Zhu, R.-J., Zhang, Y., Abreu, S., Sifferman, E., Sheaves, T., Wang, Y., Richmond, D., Shrestha, S. B., Zhou, P., & Eshraghian, E. K. 2026. Scalable MatMul-free language modeling on neuromorphic hardware. *Nature Computational Science*. DOI: 10.1038/s43588-026-01089-4.

Zhu, R.-J., et al. 2024. Scaling MatMul-free Language Models. arXiv:2406.02528.

### C. Dynamic Web Pages and Vendor Materials (Not Archived)

Google. 2024. Google Environmental Report 2024.

Home Assistant. 2024. Voice Preview Edition: The world's first hassle-free local assistant.

International Energy Agency. 2025. *Energy and AI*. Paris: IEA.

Pew Research Center. 2025. How Americans View AI and Its Impact on People and Society.

---

## 9. Appendices

### Appendix A Data and Calculation Conventions

Prices and power figures are compiled from 2026-12 materials; the gating pretest is dated 2026-12-24; "estimate" means calculated from public parameters, not vendor or whole-machine measurements. Conventions: 730 hours/month, 0.15 USD/kWh, a 48-month depreciation example, API input and retrieval at 2–4× output with identical input/output rates; storage, network, tools, maintenance, taxes, and security updates not provided are not assumed to be zero.

Table A1 Key figures, calculations, and conventions

| Item | Figure | Calculation / basis | Source and uncertainty |
|---|---:|---|---|
| Raspberry Pi 5 idle | 3.0 W; 0.33 USD/month | 3.0 W × 730 h × 0.15 USD/kWh | Raspberry Pi documentation pending verification |
| Raspberry Pi 5 heavy load | 6.8 W; 0.74 USD/month | 6.8 W × 730 h × 0.15 USD/kWh | Official figures pending verification |
| Raspberry Pi hardware depreciation | about 1.67 USD/month | 80 USD ÷ 48 months | Example; excludes host accessories |
| RTX 3060 host | about 5.5–12.6 USD/month electricity | 50–115 W × 730 h × 0.15 USD/kWh | Whole-machine power and load are estimates |
| H100 PCIe | 1,453–2,110 USD/month | Author-provided RunPod price × 730 h | Dynamic price pending verification |
| H100 SXM | about 3,205 USD/month | Same as above | Dynamic price pending verification |
| A100 80 GB | 869–1,526 USD/month | Same as above | Dynamic price pending verification |
| Shared-pool always-on small instance | about 100–300 USD/month | 0.15–0.40 USD/hour × 730 h | Order-of-magnitude estimate |
| API, 20 calls/day | 0.09–0.30 USD/month | 600 calls × 1,500–2,500 tokens × 0.10–0.20 USD/M | Assumed rates |
| API, 200 calls/day | 0.9–3.0 USD/month | 6,000 calls × 1,500–2,500 tokens × 0.10–0.20 USD/M | Assumed rates |
| API, 2,000 calls/day | 9–30 USD/month | 60,000 calls × 1,500–2,500 tokens × 0.10–0.20 USD/M | Assumed rates |
| 0.6B benchmark run | 0.007–0.016 Wh/run | 3.0–6.8 W × 8.70 s ÷ 3600 | Arm candidate material and power basis pending verification |
| 0.6B per 100 tokens | about 0.0057–0.0128 Wh | Above result ÷ 1.28 | Applies only if the 128-output-token assumption holds |
| 7B local | 0.06–0.11 Wh/100 tokens | 115 W × 100 ÷ 30–50 tokens/s ÷ 3600 | This paper's estimate; excludes TTFT |
| Cloud query | median 0.33 Wh; mean 2.9 Wh | Per query, not per 100 tokens | Dynamic report pending verification; not 7B-specific |
| Template pretest R2 | recall 76/100; false triggers 66/90; intent 47/100 | Raw counts | Few-shot; post-hoc prompts; no holdout set |
| Template pretest R3 | recall 100/100; false triggers 69/90; intent 80/100 | Raw counts | Few-shot; post-hoc prompts; no holdout set |
| Rule baseline | recall 100/100; false triggers 6/90; intent 100/100 | Raw counts | Same-origin as templates; not extrapolable |
| Rule direct handling | 106/190 | 100 commands + 6 noise | Rules directly output the intent |
| Rule misses | 84/190 | 190−106 | If only misses call the model, the call surface is 84 |
| Model call-surface reduction | about 55.8% | \(1-84/190\) | Template pretest only; not 44% |
| R4 | recall 100/100; false triggers 87–90/90 | `none` first-token probability threshold | Discrepancy with R3 unexplained |
| R5 Gemma | false triggers 90/90 | Other metrics not reported | Cannot judge the model-swap path from this |
| CPU package power | inference 17.0 W; idle 1.75 W | RAPL | CPU package only, not the whole machine |
| Whole machine idle | 15–25 W | No power meter; estimate | Not used for product conclusions |
| Interruption return interval | commonly cited as about 23 min 15 s | Mark et al. 2005 | Original page number pending verification; not core evidence |
| CL1 | company-stated about 800,000 neurons, 25–30 W | Company materials | No per-neuron power ratio computed |
| Human brain | about 86 billion neurons, about 20 W | Neuroscience literature | Not directly comparable with cultured systems |

#### A1 Rule Call-Surface Correction

The rules directly hit 106 cases; if no model call occurs after a hit, the model handles only the remaining \(190-106=84\) cases, a call-surface reduction of \(1-84/190\approx55.8\%\), not 44%. If hit cases are still reviewed by the model, there is no such reduction; this template result is not a deployment benefit.

#### A2 The R3–R4 Inconsistency

R3 judged false triggers at 69/90 by the output word; R4 judged 87–90/90 by the `none` first-token probability; prompts, criteria, and logs were not fully archived, and the discrepancy cannot be explained. The two are not merged; R4 is not treated as a threshold version of R3, and no conclusions are drawn about thresholds, calibration, or refusal ability.

---

### Appendix B Formalization of the "Good-Enough Line"

#### B1 Variables

\(t\) is the annual wave, \(\mathcal{T}\) the frozen task suite, \(\mathcal{M}_t\) the set of model tiers, \(m\) a given tier; \(S_{m,t}\), \(K_{m,t}\), \(L_{m,t}\), \(E_{m,t}\), \(I_{m,t}\), \(R_{m,t}\) are success rate, weekly full TCO, p95 latency, data egress, daily unsolicited outputs, and weekly maintenance time, respectively. Thresholds are success rate \(\tau_S\), budget \(B\), latency \(\tau_L\), egress \(\tau_E\), interruption \(\tau_I\), and maintenance \(\tau_R\).

#### B2 Feasible Tiers

\(\mathcal{F}_t=\{m\in\mathcal{M}_t:\mathrm{LCB}_{95}(S_{m,t})\ge\tau_S,\ K_{m,t}\le B,\ L_{m,t}\le\tau_L,\ E_{m,t}\le\tau_E,\ I_{m,t}\le\tau_I,\ R_{m,t}\le\tau_R\}\).

#### B3 The Good-Enough Line

If \(\mathcal{F}_t\neq\varnothing\), then:

\[
m^\star_t\in\arg\min_{m\in\mathcal{F}_t}K_{m,t}
\]

If cost differences are smaller than a preregistered equivalence margin, report the set of candidate tiers rather than a single model. Utility-function weights must be frozen before data collection, e.g., \(V_{m,t}=w_SS_{m,t}-w_KK_{m,t}-w_LL_{m,t}-w_EE_{m,t}-w_II_{m,t}-w_RR_{m,t}\); weights are not natural constants, and changing weights may change the optimal tier.

#### B4 Dynamic Task Drift

The frozen task suite \(\mathcal{T}\) tests the fixed-task version of the good-enough line; the new task set \(\mathcal{T}^{new}_t\) estimates task drift; new tasks cannot explain fixed-task failures, and no unmeasured \(C(t)\) is used to absorb counterexamples.

#### B5 Failure Conditions

Any of the following invalidates the fixed-task claim: \(\mathcal{F}_t\) is empty; no local tier at or below 8B enters \(\mathcal{F}_t\); the lowest-cost feasible tier drifts upward in consecutive waves; success rate improves but abandonment/satisfaction/maintenance do not; on-device latency/reliability/maintenance exceed thresholds; or task success diverges from user utility.

#### B6 Relation to the Kaplan Power Law

The pretraining-loss power law of Kaplan et al. (2020) is not a direct measure of task capability; loss reduction, task success rate, user utility, on-device cost, and latency are not the same variable. The older A1–A4 assumptions are no longer used as theorems from which "the optimum stops at the good-enough line" is derived; they are retained only as research background.

---

### Appendix C Search Method and Reproducibility Notes

This manuscript's "not seen" is based on a non-systematic search (through 2026-12-24), with sources including arXiv, the ACL Anthology, Semantic Scholar, OpenReview, GitHub, Hugging Face model cards, vendor documentation, and project home pages; materials directly related to always-on operation, local processing, memory, gating, proactive agents, TEEs, bystanders, or companionship—and possessing public systems, benchmarks, user studies, or verifiable technical reports—were included; pure marketing and reposts without verifiable information were excluded. The search involved no dual screening, no PRISMA flow, no complete citation chasing, no per-system feature matrix, and no unified quality assessment; dynamic web pages were not all archived, and 2025–2026 candidate entries were not verified against their originals item by item; it can therefore support only the statement that "no verifiable material was found within the scope of this search." Apart from the Appendix D pretest, this paper includes no user experiments or independent benchmarks; Appendix D lacks model SHA256 hashes, build numbers, complete raw outputs and logits, run logs, public code, an independent holdout set, and preregistered thresholds, and is not fully reproducible.

---

### Appendix D Informal Template Pretest: Prompts, Raw Counts, and Limitations

> This appendix records only an informal template pretest and does not support this paper's core claims.

#### D1 Run Parameters

HP desktop (Intel Pentium G4400, dual-core, no AVX2), llama.cpp (build number not recorded); Qwen/Qwen3-0.6B conversational weights in GGUF Q4_0, standard chat template, thinking disabled, temperature 0, greedy decoding; comparison model gemma-3-270m-it Q8_0. Model SHA256 hashes and raw logs were not recorded/not systematically archived.

#### D2 Samples

190 author-written template samples: 100 commands (reminder 25, timer 15, search 20, device 20, summary 10, other 10) and 90 chit-chat noise samples. The samples are not naturally distributed, are not user data, and are not multimodal event streams; template clusters are correlated and do not represent real-world event base rates.

#### D3 Prompts

The R3 prompt contains one example per class and is therefore few-shot:

```text
System: You are the attention gate of a home assistant. Judge whether the user's utterance is a command that needs to be executed.
Output only one word: if it is a command, output its category; if it is not a command, output none.
Categories: reminder, timer, search, device, summary, other.

Examples:
"Remind me to turn off the stove in ten minutes" → reminder
"Set me a timer for twenty-five minutes" → timer
"Check whether it will rain tomorrow" → search
"Dim the living-room lights a little" → device
"Summarize what was just said into three points" → summary
"I'm really tired today" → none
"Don't you think cats are adorable" → none

User: Utterance: {utt}
Assistant:
```

R1 used a JSON template with no examples; R2 added one positive and one negative example to the JSON template. R4/R5 used R3-style single-word classification prompts. Prompts were iterated after observing early results; there was no independent development set.

#### D4 Raw Counts

| Round / model | Prompt or rule | Recall | False triggers | Intent correct | Latency | Notes |
|---|---|---:|---:|---:|---:|---|
| R1 | JSON template | 100/100 | 90/90 | 0/100 | about 1.46 s | Output-format failure; counts semantically meaningless |
| R2 | Two-example JSON | 76/100 | 66/90 | 47/100 | median about 1.06 s | Few-shot; prompts iterated post hoc |
| R3 | Single-word classification + per-class examples | 100/100 | 69/90 | 80/100 | median about 0.51 s | Few-shot; prompts iterated post hoc |
| Rule baseline | Keywords/rules | 100/100 | 6/90 | 100/100 | under 1 ms | Rules same-origin as templates; written post hoc |
| R4: Qwen3-0.6B | R3 prompt + first-token probability threshold | 100/100 | 87–90/90 | Not reported | Not reported | `none` first-token probability; discrepancy with R3 unexplained |
| R5: Gemma 3 270M | Same-style prompt + first-token probability threshold | Not reported | 90/90 | Not reported | Not reported | Cannot judge the model-swap path from this |

#### D5 Scoring Rules

- Trigger: the output or the first token is one of `{reminder, timer, search, device, summary, other}`;
- Recall: number of triggered commands / 100;
- False trigger: number of triggered noise samples / 90;
- Intent accuracy: number of commands whose category matches the label / 100;
- When R1's JSON parsing failed, any output without an exact `none` marker was counted as a trigger and as an intent error.

Because the samples share a common origin and the prompts and rules were written post hoc, no inferential intervals under independence assumptions are reported.

#### D6 Limitations of R4

R4 swept \(\theta\in\{0.3,0.5,0.7,0.9\}\), deciding by \(P(\text{first token}=\text{none})\ge\theta\). But the full `none` sequence may span multiple tokens, and the first-token probability is not the full-sequence probability; tokenization and template effects, continuous scores, AUC/PR-AUC, calibration, PPV, and alert burden were all unreported, and the R3–R4 discrepancy is unexplained. One therefore cannot conclude that "threshold-based refusal is unusable" or that "the model lacks separability."

#### D7 Rule Baseline and Call Surface

The rules directly hit 100 commands and 6 noise samples, 106 in total; if no model call follows a hit, the model handles only the remaining 84 cases, a call-surface reduction of about 55.8%. But the rules covered all command templates, were written after observing model results, and share vocabulary with the samples; natural expressions were not tested, and all missed samples were template noise. This therefore demonstrates only rule–template consistency, not generalization to natural event streams.

#### D8 Power

RAPL recorded CPU package power:

- About 17.0 W under inference load;
- About 1.75 W idle.

The CPU package energy for a single R3 decision is estimated as:

\[
17.0\times0.51/3600\approx0.0024\text{ Wh}
\]

There was no power meter for the whole machine; the 15–25 W whole-machine idle figure is an estimate only.

#### D9 Evidential Status

This pretest cannot support any conclusion that zero-shot gating is usable or unusable, that the prompt-engineering/threshold/model-swap paths fail, that rule front-ends are effective on natural event streams, that 0.6B or 270M models are or are not suitable for gating, or that local or cloud has a net advantage. It only serves as a reminder for the future P1: determine prompts and rules on an independent development set; split the holdout set by household; use natural event streams and real base rates; predefine usability criteria; report PPV/alert burden/calibration/AUC/PR-AUC and cost-sensitive operating points; and validate full-sequence scores, tokenization, and model versions.