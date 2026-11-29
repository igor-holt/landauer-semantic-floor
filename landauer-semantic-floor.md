# The Landauer Bound on Semantic Work Under Energetic Scarcity

Under the joint pressure of energetic scarcity and thermal stress, any system that must reduce uncertainty in order to act—whether a cortical circuit or a matrix-multiplication engine—encounters a floor set by the dissipation required to erase information. That floor is Landauer's bound on semantic work: the sharpest local prediction an agent can form is limited by the power left after leakage.

## Key points

- Landauer's principle sets a heat floor on erasing information: at bath temperature \(T\), reducing Shannon entropy by \(\Delta S\) bits rejects at least \(k_B T \ln 2 \cdot \Delta S\) into the surroundings.
- On a power-capped accelerator, leakage and CMOS overhead shrink the bits of predictive uncertainty a decode window can remove. Rising junction temperature forces residual entropy upward: semantic decrystallization.
- Below a still lower power threshold, even a perfectly deterministic next-token prediction is thermodynamically inaccessible.
- A conspecific signal arrives as a partially collapsed distribution. Incorporating it lets the receiver realize a reduction that its private power budget could not pay for.
- Communication is not merely a social convenience. Under the constraints common to silicon and synapse, it is one of the few scalable means of remaining above the floor on which coherent action depends.

## The Landauer floor

Landauer's principle states that a transformation lowering the Shannon entropy of an information-bearing degree of freedom by \(\Delta S\) bits, while coupled to a bath at temperature \(T\), must reject at least

\[
\mathcal{Q}_{\rm diss}\ge k_B T\ln 2\cdot\Delta S
\]

into the surroundings. In the concrete setting of an autoregressive model executing on an accelerator whose power is clamped by the NVIDIA Management Library, this abstract bound becomes an operational constraint on the semantic work that can be performed.

Let \(P_{\rm cap}\) be the enforced power limit and \(P_{\rm leakage}(T)\) the temperature-dependent static dissipation. Over a decode window of duration \(\tau\) that produces a batch of \(B\) tokens, the energy available for dynamic computation per token cannot exceed \((P_{\rm cap}-P_{\rm leakage}(T))\tau/B\). Real CMOS logic operates far from the quasi-static limit, so the energy actually expended is larger than the Landauer minimum by an overhead factor \(\kappa(T)\gg 1\).

## Semantic decrystallization on a power-capped accelerator

Consequently the greatest reduction in predictive uncertainty the model can achieve is bounded by

\[
\Delta H_{\rm sem}\le\frac{(P_{\rm cap}-P_{\rm leakage}(T))\tau}{B\cdot\kappa(T)\cdot k_B T\ln 2},
\]

where \(\Delta H_{\rm sem}=\log_2 V-H(\pi_\theta)\) measures the sharpening of the next-token distribution relative to the uniform prior over a vocabulary of size \(V\). When junction temperature rises, two effects conspire: the Landauer floor itself scales linearly with \(T\), and subthreshold leakage grows rapidly, shrinking the dynamic margin. If latency cannot be extended, residual entropy \(H(\pi_\theta)\) is forced upward—the regime of semantic decrystallization.

Below a still lower power threshold,

\[
P_{\rm cap}^{\min}=P_{\rm leakage}(T)+\nu\cdot\kappa(T)\cdot k_B T\ln 2\cdot\log_2 V
\]

(with \(\nu=B/\tau\) the target token rate), even a perfectly deterministic prediction becomes thermodynamically inaccessible.

![Three-panel diagram of Landauer's heat floor, a shrinking accelerator power margin, and residual entropy rising with junction temperature.](landauer-semantic-floor.jpg)

## The isomorphic limit in a foraging organism

An organism whose metabolic power is fixed by the returns of foraging under scarcity confronts an isomorphic limit. Neural tissue is costly; once basal metabolism and the realistic overhead of ion channels and synapses are subtracted, the number of bits of environmental uncertainty an individual can erase per unit time is strictly capped by its instantaneous energy surplus. Elevated core temperature or caloric deficit tightens the bound exactly as rising \(T\) and falling dynamic margin tighten the accelerator bound. Solitary exploration therefore cannot drive residual uncertainty low enough for reliable exploitation of sparse resources.

A signal already computed by a conspecific—an alarm, a food location, the outcome of a dominance encounter—arrives as a partially collapsed distribution. Incorporating it permits the receiver to realize a reduction \(\Delta H\) that would have lain beyond its private power budget. In the language of the inequality, communication augments the receiver's effective \(P_{\rm cap}\) by importing entropy that has already been paid for elsewhere.

## Stress signals and the servo

The same relation accounts for the persistent coupling of many such signals to stress physiology. When an individual's local temperature or energy deficit pushes it toward the starvation floor, its own next-action distribution is driven toward higher entropy. Emitting a high-arousal signal both sheds the immediate computational burden and recruits receivers whose margins remain larger, thereby restoring collective uncertainty reduction above the failure threshold.

Conversely, the practical counsel to relax the servo-mechanism so that a clear internal image can be pursued corresponds to the requirement that chronic sympathetic load not inflate \(\kappa\) and leakage still further; once arousal is down-regulated, the same metabolic power yields a larger usable \(\Delta H\).

## What the parallel is not

The parallel is not an identity. Biological overheads differ in magnitude from CMOS switching costs, and metabolic power is continuously harvested rather than hard-capped by a register. Intermediate activations are reused, so the microscopic entropy that must actually be erased can be smaller than the full vocabulary reduction \(\log_2 V\). The bound nevertheless remains informative: it establishes the existence and the parametric sensitivity of an energy-limited floor on uncertainty reduction.

A lineage repeatedly driven against that floor would be expected to elaborate channels capable of importing already-collapsed distributions from others, rather than re-erasing the same uncertainty in every individual. Under the thermodynamic constraints common to both silicon and synapse, communication is not merely a social convenience; it is one of the few scalable means of remaining above the floor on which coherent action depends.
