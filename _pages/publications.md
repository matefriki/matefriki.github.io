---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---


## Conference and Journal Papers ##

Years: [2027](#2027)・[2026](#2026)・[2025](#2025)・[2024](#2024)・[2023](#2023)・[2022](#2022)


### 2027 ###
---

<!-- <details>
<summary> 
<strong style="color:#52adc8">Neural Certificate Distillation</strong> <br>
 William Bailkoski, Filip Cano, Mirco Giacobbe, Thomas A. Henzinger, Konstantin Kueffner.
<br>
 AAAI Conference on Artificial Intelligence (<strong>AAAI</strong>) 2027.
<a href="https://arxiv.org/pdf/2608.03662"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>

<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{cano2026shielding,
  title={Shielding for Higher-Order Safety},
  author={Filip Cano and Thomas A. Henzinger and Konstantin Kueffner},
  booktitle = {International Conference on Runtime Verification {RV} 2026},
  year={2026}
}

</pre>
</details>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">Expert-Modulated Safety Shields</strong> <br>
 Filip Cano, Thomas A. Henzinger, Konstantin Kueffner.
<br>
 AAAI Conference on Artificial Intelligence (<strong>AAAI</strong>) 2027.
<a href="https://arxiv.org/pdf/2608.03662"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Safety shields are runtime enforcement mechanisms that restrict the actions of a controller to guarantee safety. Classical shields are usually synthesized for state predicates: the current physical state is either safe or unsafe, and the shield disables precisely those actions that can force the system into an unsafe state in the future. In many cyber-physical applications this view is too coarse. A vehicle approaching an obstacle should not only avoid collision, but also respect speed regulations, force limits induced by acceleration, and jerk limits to prevent injuries. From a physical perspective, these requirements are predicated over the derivatives of the state. This paper develops a finite-state safety-game construction for such high-order smoothness constraints. We define differential safety properties using finite differences over a discretized state space, characterise their expressiveness, and reduce shield synthesis to an ordinary safety game over a history state space. We give a synthesis algorithm whose shields store exactly k past states for properties of order k and prove that this memory is necessary. We describe an iterative synthesis procedure for a maximally permissive shield that operates over hierarchies of derivative constraints. The algorithm solves constraints iteratively in increasing order and uses the solution at each iteration to prune the state space for the next constraint. This makes shield synthesis more efficient in practice, as the algorithm refrains from exploring large regions of the state space that are known to be unsafe. 
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{cano2026shielding,
  title={Shielding for Higher-Order Safety},
  author={Filip Cano and Thomas A. Henzinger and Konstantin Kueffner},
  booktitle = {International Conference on Runtime Verification {RV} 2026},
  year={2026}
}

</pre>
</details>
</div>
</details>


--- -->

<details>
<summary> 
<strong style="color:#52adc8">Understanding Sparse Autoencoder Dictionary Size for Unlearning and Mechanistic Interpretability in LLMs
</strong> <br>
 Amartya Hatua, Filip Cano, Badri Narayan Subudhi.
<br>
Findings of the European Chapter of the Association of Computational Linguistics (<strong>EACL</strong>) 2027 (accepted/to appear).
<a href="https://arxiv.org/abs/2611.35253"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Machine unlearning aims to remove targeted knowledge from language models while preserving retained capabilities. This paper studies how sparse autoencoder (SAE) design choices of dictionary size and layer placement affect SAE-guided unlearning and mechanistic interpretability. With ''task of ficticious unlearning for LLMs'' (TOFU) as our benchmark, we train SAEs across layers and dictionary sizes from 4K to 64K for GPT-2 Small, Medium, Large, and Llama 3.2 1B, then suppress features most specific to forget examples during inference. Results show that dictionary size has a scale-dependent effect: larger dictionaries substantially improve forget–retain selectivity in larger models, but provide little or no benefit for smaller models. This pattern aligns with interpretability measurements, where larger dictionaries reduce feature overlap in large models. Layer choice also affects unlearning, but no consistent cross-model pattern arises.
<br>
<br>
</div>
</details>

### 2026 ###
---

<details>
<summary> 
<strong style="color:#52adc8">Shielded reinforcement learning for industrial applications: A systematic literature survey</strong> <br>
 Haritz Odriozola-Olalde, Filip Cano, Bettina Könighofer, Nestor Arana-Arexolaleiba, Maider Zamalloa, Jon Perez-Cerrolaza.
<br>
Intelligent Systems with Applications (<strong>ISWA</strong>).
<a href="https://doi.org/10.1016/j.iswa.2026.200729"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
The safety of Reinforcement Learning (RL)-based controllers has become a prominent research area in recent years, with various approaches being proposed to address this critical issue. Runtime Safety Assurance (RSA) methods for RL, such as Shielded RL, provide formal safety guarantees by preventing agents from taking unsafe actions and suggesting safe alternatives when necessary. However, previous surveys and reviews on RSA for RL have not thoroughly analysed the challenges and applications within the industrial sector. This study builds on existing state-of-the-art research on Shielded RL methods, emphasising its contributions to industrial applications and offering a domain-specific categorisation. This categorisation highlights the primary industrial domains utilising Shielded RL, detailing the optimised functions achieved by RL and the safety functions ensured by the shield. Additionally, the study presents a categorisation based on environmental features, enabling readers to assess the complexity of the problems addressed by the techniques studied. The shield’s attributes are analysed for each work, identifying key trends in their application, including their adaptability to new scenarios. Finally, a basic categorisation model for Shielded RL approaches, grounded in industrial safety standards, is introduced. This model serves as a baseline for future studies aiming to evaluate the maturity level of the works reviewed.
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@article{ODRIOZOLAOLALDE2026200729,
title = {Shielded reinforcement learning for industrial applications: A systematic literature survey},
journal = {Intelligent Systems with Applications},
pages = {200729},
year = {2026},
issn = {2667-3053},
doi = {https://doi.org/10.1016/j.iswa.2026.200729},
author = {Haritz Odriozola-Olalde and Filip Cano and Bettina Könighofer and Nestor Arana-Arexolaleiba and Maider Zamalloa and Jon Perez-Cerrolaza}
}
</pre>
</details>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">Multi-Environment POMDPs with Finite-Horizon Objectives
</strong> <br>
 Léonard Brice, Filip Cano, Krishnendu Chatterjee, Thomas A. Henzinger, Stefanie Muroya.
<br>
Advances in Neural Information Processing Systems (<strong>NeurIPS</strong>) 2026.
<a href="https://arxiv.org/abs/2605.07537"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Partially Observable Markov Decision Processes (POMDPs) are systems in which one agent interacts with a stochastic environment, and receives only partial information about the current state. In a multi-environment POMDP (MEPOMDP), the initial state is unknown, and assumed to be adversarially chosen. In this work we focus on computing the optimal value and policy in MEPOMDPs with finite-horizon objectives. That problem is known to be PSPACE-complete in POMDPs. Our main results are as follows: (1) we establish that it is also PSPACE-complete in the more general setting of MEPOMDPs; (2) we present a practical algorithm and evaluate it on classical benchmarks, significantly outperforming the only previously known algorithm.
<br>
<br>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">Shielding for Higher-Order Safety</strong> <br>
 Filip Cano, Thomas A. Henzinger, Konstantin Kueffner.
<br>
International Conference on Runtime Verification (<strong>RV</strong>) 2026.
<a href="https://arxiv.org/pdf/2608.03662"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Safety shields are runtime enforcement mechanisms that restrict the actions of a controller to guarantee safety. Classical shields are usually synthesized for state predicates: the current physical state is either safe or unsafe, and the shield disables precisely those actions that can force the system into an unsafe state in the future. In many cyber-physical applications this view is too coarse. A vehicle approaching an obstacle should not only avoid collision, but also respect speed regulations, force limits induced by acceleration, and jerk limits to prevent injuries. From a physical perspective, these requirements are predicated over the derivatives of the state. This paper develops a finite-state safety-game construction for such high-order smoothness constraints. We define differential safety properties using finite differences over a discretized state space, characterise their expressiveness, and reduce shield synthesis to an ordinary safety game over a history state space. We give a synthesis algorithm whose shields store exactly k past states for properties of order k and prove that this memory is necessary. We describe an iterative synthesis procedure for a maximally permissive shield that operates over hierarchies of derivative constraints. The algorithm solves constraints iteratively in increasing order and uses the solution at each iteration to prune the state space for the next constraint. This makes shield synthesis more efficient in practice, as the algorithm refrains from exploring large regions of the state space that are known to be unsafe. 
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{cano2026shielding,
  title={Shielding for Higher-Order Safety},
  author={Filip Cano and Thomas A. Henzinger and Konstantin Kueffner},
  booktitle = {International Conference on Runtime Verification {RV} 2026},
  year={2026}
}

</pre>
</details>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">Monitoring Discounted Sum Properties</strong> <br>
 Filip Cano, Thomas A. Henzinger, Konstantin Kueffner. N. Ege Saraç.
<br>
International Conference on Concurrency Theory (<strong>CONCUR</strong>) 2026.
<a href="https://arxiv.org/abs/2606.25979"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Runtime monitoring of quantitative signals faces a fundamental trade-off between volatility and over-aggregation: instantaneous observations are noisy, while long-run averages obscure local structure. Localisation measures such as discounted averages offer a principled middle ground, yet remain poorly understood in runtime verification. This paper studies discounted sums from a monitoring perspective, in both deterministic and stochastic settings. We formalize the discounted monitoring problem and show that exact, sound monitoring of discounted sums cannot be achieved with finite memory. To overcome this impossibility, we introduce ε-approximately sound monitoring, deriving explicit bounds on memory and observation requirements. We then extend the framework to stochastic processes via expected discounted sums, defining pointwise and uniform (ε,δ)-soundness notions, establishing statistical optimality, and proving impossibility beyond a precision threshold. We also formalize the resource complexity of deterministic discounted monitoring via affine register machines and prove a tight worst-case lower bound. Finally, we present a specification language for arithmetic expressions over multiple discounted sums with synchronous and asynchronous semantics, and evaluate our approach on practical scenarios including algorithmic fairness.
<br>
<br>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">Energy Shields for Fairness</strong> <br>
 Filip Cano, Thomas A. Henzinger, Konstantin Kueffner.
<br>
ACM Conference on Fairness, Accountability, and Transparency (<strong>FAccT</strong>) 2026.
<a href="https://dl.acm.org/doi/10.1145/3805689.3806807"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Runtime fairness is not a one-time constraint but a dynamic property evaluated over a sequence of decisions. To ensure fairness at runtime it is necessary to account for past decisions, information neglected by conventional, static classifiers. Traditional fairness shields enforce runtime fairness abruptly, by intervening deterministically whenever a sequence of decisions violates the target for a running fairness measure. This motivates our main conceptual contribution: energy shields. An energy shield is a novel, lightweight, adaptive controller that monitors a sequence of decisions and intervenes probabilistically to ensure runtime fairness smoothly, by utilizing physics-inspired energy functions to nudge the sequence towards fairness: the more unfair the decisions, the stronger the nudging force becomes. This makes energy shields the first fairness shields to provide both short-term safety and long-term liveness guarantees. Safety ensures that the running fairness measure stays within a running target interval with high probability, and liveness ensures that the limit of the fairness measure lies within the limit target interval. Intuitively, the short-term specifies the tolerated fairness values and the long-term specifies the desired fairness values. We also provide a synthesis procedure for constructing the least intrusive energy shield for a given target specification, and demonstrate its efficiency experimentally. As a sanity check for the theoretical contributions, we evaluate our energy shields against existing fairness shields through the lens of short- and long-term fairness.
<br>
<br>
</div>
</details>

---


<details>
<summary> 
<strong style="color:#52adc8"> Explaining Decisions One Conversation at a Time: Opportunities and Risks of LLMs as Explainability Assistants</strong> <br>
 Filip Cano
<br>
International Conference on Agents and Artificial Intelligence (<strong>ICAART</strong>) 2026.
<a href="./../files/icaart26llm.pdf"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
<a href="./../files/ICAART26_LLMs.pdf" style="text-decoration: none;">
<img src="./../images/slides-icon.svg" width=16em title="Slides"/>
</a>
<a href="./../files/ICAART26_LLMs.pptx" style="text-decoration: none;">
<img src="./../images/slides-icon.svg" width=16em title="Slides"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Modern AI systems increasingly rely on opaque, highly complex models whose inner workings remain inaccessible even to experts. This opacity creates challenges for trust, accountability, and compliance with emerging regulatory expectations such as the “right to an explanation.” While traditional explainability methods—feature attributions, counterfactuals, surrogate models—and interpretable model classes provide valuable insights for engineers, they often fall short of delivering the contextual, conversational explanations that real users expect. Large Language Models (LLMs) offer a promising new avenue for explanation due to their ability to engage interactively, adapt to user needs, and translate technical outputs into more accessible reasoning. However, their tendencies toward hallucination, conflict avoidance, and oversimplification introduce serious risks when used as explanatory agents. This paper analyzes these opportunities and limitations, examines verification strategies for ensuring explanation fidelity, and situates LLM-generated explanations within broader concerns about public trust. We conclude by outlining best practices and future research directions for building robust, verifiable, and human-aligned explanation systems.
<br>
<br>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">Machine Unlearning using Forgetting Neural Networks</strong> <br>
 Amartya Hatua, Trung T. Nguyen, Filip Cano, Andrew H. Sung
<br>
International Conference on Agents and Artificial Intelligence (<strong>ICAART</strong>) 2026.
<a href="https://arxiv.org/pdf/2410.22374"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
<a href="./../files/ICAART26_machineUnlearning.pdf" style="text-decoration: none;">
<img src="./../images/slides-icon.svg" width=16em title="Slides"/>
</a>
<a href="./../files/ICAART26_MachineUnlearning.pptx" style="text-decoration: none;">
<img src="./../images/slides-icon.svg" width=16em title="Slides"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Modern computer systems store vast amounts of personal data, enabling advances in AI and ML but risking user privacy and trust. For privacy reasons, it is desired sometimes for an ML model to forget part of the data it was trained on. This paper presents a new approach to machine unlearning using forgetting neural networks (FNN). FNNs are neural networks with specific forgetting layers, that take inspiration from the processes involved when a human brain forgets. While FNNs had been proposed as a theoretical construct, they have not been previously used as a machine unlearning method. We describe four different types of forgetting layers and study their properties. In our experimental evaluation, we report our results on the MNIST handwritten digit recognition and fashion datasets. The effectiveness of the unlearned models was tested using Membership Inference Attacks (MIA). Successful experimental results demonstrate the great potential of our proposed method for dealing with the machine unlearning problem.
<br>
<br>
</div>
</details>

### 2025 ###

---

<details>
<summary> 
<strong style="color:#52adc8">Algorithmic Fairness: A Runtime Perspective</strong> <br>
 Filip Cano, Thomas A. Henzinger, Konstantin Kueffner.
<br>
International Conference on Runtime Verification (<strong>RV</strong>) 2025.
<a href="https://arxiv.org/pdf/2507.20711"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Fairness in AI is traditionally studied as a static property evaluated once, over a fixed dataset. However, real-world AI systems operate sequentially, with outcomes and environments evolving over time. This paper proposes a framework for analysing fairness as a runtime property. Using a minimal yet expressive model based on sequences of coin tosses with possibly evolving biases, we study the problems of monitoring and enforcing fairness expressed in either toss outcomes or coin biases. Since there is no one-size-fits-all solution for either problem, we provide a summary of monitoring and enforcement strategies, parametrised by environment dynamics, prediction horizon, and confidence thresholds. For both problems, we present general results under simple or minimal assumptions. We survey existing solutions for the monitoring problem for Markovian and additive dynamics, and existing solutions for the enforcement problem in static settings with known dynamics.
<br>
<br>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">Fairness Shields: Safeguarding against Biased Decision Makers</strong> <br>
 Filip Cano, Thomas A. Henzinger, Bettina Könighofer, Konstantin Kueffner, Kaushik Mallik.
<br>
AAAI Conference on Artificial Intelligence (<strong>AAAI</strong>) 2025.
<a href="https://ojs.aaai.org/index.php/AAAI/article/view/33719/35874"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
<a href="./../files/aaai25-poster.pdf" style="text-decoration: none;">
<img src="./../images/poster-icon.svg" width=16em title="Poster"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
As AI-based decision-makers increasingly influence decisions that affect humans, it is crucial to ensure their decisions are fair and unbiased. Most algorithms for fair decision-making provide probabilistic guarantees of fairness over the long run, not providing any guarantees at specific intervals, such as yearly or quarterly. In this paper, we introduce a novel neurosymbolic approach to guarantee fairness in every finite run through the use of a symbolic runtime enforcer called a *fairness shield*. The fairness shield monitors and minimally intervenes in the decision-maker’s decisions to ensure that fairness criteria are met either within a bounded horizon or periodically, while also minimizing the costs associated with such interventions as specified by a given cost function. Given a distribution over future decisions and their costs, we present algorithms to compute fairness shields by solving a bounded-horizon optimal control problem. We present synthesis algorithms for four types of fairness shields, each tailored to different operational settings. Our empirical evaluation demonstrates the effectiveness of these shields in ensuring fairness while maintaining cost efficiency across various scenarios.
<br>
<br>
</div>
</details>

<!-- ---




<details>
<summary> 
<strong style="color:#52adc8">Machine Unlearning using Forgetting Neural Networks</strong> <br>
 Amartya Hatua, Trung T. Nguyen, Filip Cano, Andrew H. Sung
<br>
International Conference on Agents and Artificial Intelligence (<strong>ICAART</strong>) 2025.
<a href="https://arxiv.org/pdf/2410.22374"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Modern computer systems store vast amounts of personal data, enabling advances in AI and ML but risking user privacy and trust. For privacy reasons, it is desired sometimes for an ML model to forget part of the data it was trained on. This paper presents a new approach to machine unlearning using forgetting neural networks (FNN). FNNs are neural networks with specific forgetting layers, that take inspiration from the processes involved when a human brain forgets. While FNNs had been proposed as a theoretical construct, they have not been previously used as a machine unlearning method. We describe four different types of forgetting layers and study their properties. In our experimental evaluation, we report our results on the MNIST handwritten digit recognition and fashion datasets. The effectiveness of the unlearned models was tested using Membership Inference Attacks (MIA). Successful experimental results demonstrate the great potential of our proposed method for dealing with the machine unlearning problem.
<br>
<br>
</div>
</details> -->





### 2024 ###

---



<details>
<summary> 
<strong style="color:#52adc8">Abstraction-Based Decision Making for Statistical Properties</strong> <br>
 Filip Cano, Thomas A. Henzinger, Bettina Könighofer, Konstantin Kueffner, Kaushik Mallik.
<br>
International Conference on Formal Structures for Computation and Deduction (<strong>FSCD</strong>) 2024.
<a href="./../files/fscd24-paper.pdf"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Sequential decision-making in probabilistic environments is a fundamental problem with many applications in AI and economics. In this paper, we present an algorithm for synthesizing sequential decision-making agents that optimize statistical properties such as maximum and average response times. In the general setting of sequential decision-making, the environment is modeled as a random process that generates inputs. The agent responds to each input, aiming to maximize rewards and minimize costs within a specified time horizon. The corresponding synthesis problem is known to be PSPACE-hard. We consider the special case where the input distribution, reward, and cost depend on input-output statistics specified by counter automata. For such problems, this paper presents the first PTIME synthesis algorithms. We introduce the notion of statistical abstraction, which clusters statistically indistinguishable input-output sequences into equivalence classes. This abstraction allows for a dynamic programming algorithm whose complexity grows polynomially with the considered horizon, making the statistical case exponentially more efficient than the general case. We evaluate our algorithm on three different application scenarios of a client-server protocol, where multiple clients compete via bidding to gain access to the service offered by the server. The synthesized policies optimize profit while guaranteeing that none of the server’s clients is disproportionately starved of the service.
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{cano2024abstraction,
  author =	{Cano, Filip and Henzinger, Thomas A. and K\"{o}nighofer, Bettina and Kueffner, Konstantin and Mallik, Kaushik},
  title =	{Abstraction-Based Decision Making for Statistical Properties},
  booktitle =	{9th International Conference on Formal Structures for Computation and Deduction (FSCD 2024)},
  pages =	{2:1--2:17},
  series =	{Leibniz International Proceedings in Informatics (LIPIcs)},
  year =	{2024},
  volume =	{299},
  publisher =	{Schloss Dagstuhl -- Leibniz-Zentrum f{\"u}r Informatik},
  address =	{Dagstuhl, Germany}
}

</pre>
</details>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">soid: a Tool for Legal Accountability for Automated Decision Making </strong> <br>
Samuel Judson, Matthew Elacqua, Filip Cano, Timos Antonopoulos, Bettina Könighofer, Scott J. Shapiro, Ruzica Piskac.
<br>
International Conference of Computer Aided Verification (<strong>CAV</strong>) 2024.
<a href="./../files/cav24-paper.pdf"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
We present soid, a tool for interrogating the decision making of autonomous agents using SMT-based automated reasoning. Relying on the Z3 SMT solver and KLEE symbolic execution engine, soid allows investigators to receive rigorously proven answers to factual and counterfactual queries about agent behavior, enabling effective legal and engineering accountability for harmful or otherwise incorrect decisions. We evaluate soid qualitatively and quantitatively on a pair of examples, i) a buggy implementation of a classic decision tree inference benchmark from the explainable AI (XAI) literature; and ii) a car crash in a simulated physics environment. For the latter, we also contribute the soid-gui, a domain-specific, web-based example interface for legal and other practitioners to specify factual and counterfactual queries without requiring sophisticated programming or formal methods expertise.
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{judson2024soid,
  title={soid: {A} Tool for Legal Accountability for Automated Decision Making},
  author={Judson, Samuel and Elacqua, Matthee and Cano, Filip and Antonopoulos, Timos and K{\"o}nighofer, Bettina and Shapiro, Scott J. and Piskac, Ruzica},
  booktitle = {Computer Aided Verification - 36th International Conference, {CAV}},
  series       = {Lecture Notes in Computer Science},
  volume       = {14682},
  pages        = {233--246},
  publisher    = {Springer},
  year         = {2024}
}


</pre>
</details>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">'Put the Car on the Stand': SMT-based Oracles for Investigating Decisions</strong> <br>
Samuel Judson, Matthew Elacqua, Filip Cano, Timos Antonopoulos, Bettina Könighofer, Scott J. Shapiro, Ruzica Piskac.
<br>
ACM Symposium on Computer Science and Law (<strong>CSLAW</strong>) 2024.
<a href="./../files/cslaw24-paper.pdf"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Principled accountability in the aftermath of harms is essential to
the trustworthy design and governance of algorithmic decision
making. Legal theory offers a paramount method for assessing culpability: putting the agent ‘on the stand’ to subject their actions
and intentions to cross-examination. We show that under minimal
assumptions automated reasoning can rigorously interrogate algorithmic behaviors as in the adversarial process of legal fact finding.
We use the formal methods of symbolic execution and satisfiability
modulo theories (SMT) solving to discharge queries about agent
behavior in factual and counterfactual scenarios, as adaptively formulated by a human investigator. We implement our framework
and demonstrate its utility on an illustrative car crash scenario.
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{judson2024put,
  title={'Put the Car on the Stand': {SMT}-based Oracles for Investigating Decisions},
  author={Judson, Samuel and Elacqua, Matthee and Cano, Filip and Antonopoulos, Timos and K{\"o}nighofer, Bettina and Shapiro, Scott J. and Piskac, Ruzica},
  booktitle    = {Proceedings of the Symposium on Computer Science and Law, {CSLAW}
                  2024, Boston, MA, USA, March 12-13, 2024},
  pages        = {73--85},
  publisher    = {ACM},
  year         = {2024}
}


</pre>
</details>
</div>
</details>

---


### 2023 ###

---

<details>
<summary> 
<strong style="color:#52adc8">Analyzing Intentional Behavior in Autonomous Agents under Uncertainty</strong> <br>
Filip Cano Córdoba, Samuel Judson, Timos Antonopoulos, Katrine Bjørner, Nick Shoemaker, Scott J. Shapiro, Ruzica Piskac, Bettina Könighofer.
<br>
International Joint Conference of Artificial Intelligence (<strong>IJCAI</strong>) 2023.
<a href="https://www.ijcai.org/proceedings/2023/0042.pdf"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
<a href="https://github.com/filipcano/intentional-autonomous-agents" style="text-decoration: none;">
<img src="./../images/github-icon.svg" width=16em title="Repository"/>
</a>
<a href="./../files/ijcai23-poster.pdf" style="text-decoration: none;">
<img src="./../images/poster-icon.svg" width=16em title="Poster"/>
</a>
<a href="./../files/ijcai23-slides.pptx" style="text-decoration: none;">
<img src="./../images/slides-icon.svg" width=16em title="Slides"/>
</a>
<a href="https://recorder-v3.slideslive.com/?share=84865&s=0c054fdc-adfd-4ef6-8302-5a3f3710089b" style="text-decoration: none;">
<img src="./../images/video-icon.svg" width=16em title="Talk recording"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Principled accountability for autonomous decision-making in uncertain environments requires distinguishing intentional outcomes from negligent designs from actual accidents. We propose analyzing the behavior of autonomous agents through a quantitative measure of the evidence of intentional behavior. We model an uncertain environment as a Markov Decision Process (MDP). For a given scenario, we rely on probabilistic model checking to compute the ability of the agent to influence reaching a certain event. We call this the scope of agency. We say that there is evidence of intentional behavior if the scope of agency is high and the decisions of the agent are close to being optimal for reaching the event. Our method applies counterfactual reasoning to automatically generate relevant scenarios that can be analyzed to increase the confidence of our assessment. In a case study, we show how our method can distinguish between 'intentional' and 'accidental' traffic collisions.
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{canocordoba2023analyzing,
  title={Analyzing Intentional Behavior in Autonomous Agents under Uncertainty},
  author={Cano C{\'o}rdoba, Filip and Judson, Samuel and Antonopoulos, Timos and Bj{\o}rner, Katrine and Shoemaker, Nicholas and Shapiro, Scott J and Piskac, Ruzica and K{\"o}nighofer, Bettina},
  booktitle = {Proceedings of the Thirty-Second International Joint Conference on Artificial Intelligence, {IJCAI} 2023},
  year={2023}
}

</pre>
</details>
</div>
</details>

---

<details>
<summary> 
<strong style="color:#52adc8">Safety Shielding under Delayed Observation</strong> <br>
Filip Cano Córdoba, Alexander Palmisano, Martin Fränzle, Roderick Bloem, Bettina Könighofer. 
<br>
International Conference on Automated Planning and Scheduling (<strong>ICAPS</strong>) 2023.
<a href="https://ojs.aaai.org/index.php/ICAPS/article/view/27181/26954" style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
<a href="https://github.com/filipcano/safety-shields-delayed" style="text-decoration: none;">
<img src="./../images/github-icon.svg" width=16em title="Repository"/>
</a>
<a href="./../files/icaps23-poster.pdf" style="text-decoration: none;">
<img src="./../images/poster-icon.svg" width=16em title="Poster"/>
</a>
<a href="./../files/icaps23-slides.pptx" style="text-decoration: none;">
<img src="./../images/slides-icon.svg" width=16em title="Slides"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Agents operating in physical environments need to be able to handle delays in the input and output signals since neither data transmission nor sensing or actuating the environment are instantaneous. Shields are correct-by-construction runtime enforcers that guarantee safe execution by correcting any action that may cause a violation of a formal safety specification. Besides providing safety guarantees, shields should interfere minimally with the agent. Therefore, shields should pick the safe corrective actions in such a way that future interferences are most likely minimized. Current shielding approaches do not consider possible delays in the input signals in their safety analyses. In this paper, we address this issue. We propose synthesis algorithms to compute delay-resilient shields that guarantee safety under worst-case assumptions on the delays of the input signals. We also introduce novel heuristics for deciding between multiple corrective actions, designed to minimize future shield interferences caused by delays. As a further contribution, we present the first integration of shields in a realistic driving simulator. We implemented our delayed shields in the driving simulator Carla. We shield potentially unsafe autonomous driving agents in different safety-critical scenarios and show the effect of delays on the safety analysis.
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@article{Cano2023, 
  title={Safety Shielding under Delayed Observation}, 
  author={Cano Córdoba, Filip and Palmisano, Alexander and Fränzle, Martin and Bloem, Roderick and Könighofer, Bettina}, 
  journal={Proceedings of the International Conference on Automated Planning and Scheduling}, 
  volume={33},  
  number={1}, 
  pages={80-85},
  year={2023}
}

</pre>
</details>
</div>
</details>

---


<details>
<summary> 
<strong style="color:#52adc8">Formal XAI via Syntax-Guided Synthesis</strong> <br>
Katrine Bjørner, Samuel Judson, Filip Cano, Drew Goldman, Nick Shoemaker, Ruzica Piskac, Bettina Könighofer.
<br>
Bridging the Gap Between AI and Reality (<strong>AISoLA</strong>) 2023.
<a href="../files/isola23-paper.pdf"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
<a href="https://github.com/kbjorner/synthesis" style="text-decoration: none;">
<img src="./../images/github-icon.svg" width=16em title="Repository"/>
</a>
<a href="./../files/aisola2023-slides.pptx" style="text-decoration: none;">
<img src="./../images/slides-icon.svg" width=16em title="Slides"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
In this paper, we propose a novel application of syntax-guided synthesis to find symbolic representations of a model’s decision-making process, designed for easy comprehension and validation by humans. Our approach takes input-output samples from complex machine learning models, such as deep neural networks, and automatically derives interpretable mimic programs. A mimic program precisely imitates the behavior of an opaque model over the provided data. We discuss various types of grammars that are well-suited for computing mimic programs for tabular and image input data. Our experiments demonstrate the potential of the proposed method: wesuccessfully synthesized mimic programs for neural networks trained on the MNIST and the Pima Indians diabetes data sets. All experiments were performed using the SMT-based cvc5 synthesis tool.
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{DBLP:conf/vecos/BjornerJCGSPK23,
  author       = {Katrine Bj{\o}rner and
                  Samuel Judson and
                  Filip Cano and
                  Drew Goldman and
                  Nicholas Shoemaker and
                  Ruzica Piskac and
                  Bettina K{\"{o}}nighofer},
  title        = {Formal {XAI} via Syntax-Guided Synthesis},
  booktitle    = {AISoLA},
  series       = {Lecture Notes in Computer Science},
  volume       = {14380},
  pages        = {119--137},
  publisher    = {Springer},
  year         = {2023}
}

</pre>
</details>
</div>
</details>


---


<details>
<summary> 
<strong style="color:#52adc8">Continuous Engineering for Trustworthy Learning-Enabled Autonomous Systems</strong> <br>
Saddek Bensalem, Panagiotis Katsaros, Dejan Ničković, Brian Hsuan-Cheng Liao, Ricardo Ruiz Nolasco, Mohamed Abd El Salam Ahmed, Tewodros A. Beyene, Filip Cano, Antoine Delacourt, Hasan Esen, Alexandru Forrai, Weicheng He, Xiaowei Huang, Nikolaos Kekatos, Bettina Könighofer, Michael Paulitsch, Doron Peled, Matthieu Ponchant, Lev Sorokin, Son Tong, Changshun Wu 
<br>
Bridging the Gap Between AI and Reality (<strong>AISoLA</strong>) 2023.
<a href="https://link.springer.com/content/pdf/10.1007/978-3-031-46002-9_15.pdf"
style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Learning-enabled autonomous systems (LEAS) use machine learning (ML) components for essential functions of autonomous operation, such as perception and control. LEAS are often safety-critical. The development and integration of trustworthy ML components present new challenges that extend beyond the boundaries of system’s design to the system’s operation in its real environment. This paper introduces the methodology and tools developed within the frame of the FOCETA European project towards the continuous engineering of trustworthy LEAS. Continuous engineering includes iterations between two alternating phases, namely: (i) design and virtual testing, and (ii) deployment and operation. Phase (i) encompasses the design of trustworthy ML components and the system’s validation with respect to formal specifications of its requirements via modeling and simulation. An integral part of both the simulation-based testing and the operation of LEAS is the monitoring and enforcement of safety, security and performance properties and the acquisition of information for the system’s operation in its environment. Finally, we show how the FOCETA approach has been applied to realistic continuous engineering workflowsfor three different LEAS from automotive and medical application domains.
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{DBLP:conf/vecos/BensalemKNLNABCDEFHHKKPPPSTW23,
  author       = {Saddek Bensalem and
                  Panagiotis Katsaros and
                  Dejan Nickovic and
                  Brian Hsuan{-}Cheng Liao and
                  Ricardo Ruiz Nolasco and
                  Mohamed Abd El Salam Ahmed and
                  Tewodros A. Beyene and
                  Filip Cano and
                  Antoine Delacourt and
                  Hasan Esen and
                  Alexandru Forrai and
                  Weicheng He and
                  Xiaowei Huang and
                  Nikolaos Kekatos and
                  Bettina K{\"{o}}nighofer and
                  Michael Paulitsch and
                  Doron Peled and
                  Matthieu Ponchant and
                  Lev Sorokin and
                  Son Tong and
                  Changshun Wu},
  title        = {Continuous Engineering for Trustworthy Learning-Enabled Autonomous
                  Systems},
  booktitle    = {AISoLA},
  series       = {Lecture Notes in Computer Science},
  volume       = {14380},
  pages        = {256--278},
  publisher    = {Springer},
  year         = {2023}
}

</pre>
</details>
</div>
</details>


### 2022 ###

---

<details>
<summary> 
<strong style="color:#52adc8">Search-Based Testing of Reinforcement Learning</strong> <br>
Martin Tappler, Filip Cano Córdoba, Bernhard K. Aichernig, Bettina Könighofer. 
<br>
International Joint Conference of Artificial Intelligence (<strong>IJCAI</strong>) 2022.
<a href="https://www.ijcai.org/proceedings/2022/0072.pdf" style="text-decoration: none;">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
<a href="https://slideslive.com/38985048/searchbased-testing-of-reinforcement-learning" style="text-decoration: none;">
<img src="./../images/video-icon.svg" width=16em title="Talk recording"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Evaluation of deep reinforcement learning (RL) is inherently challenging. Especially the opaqueness of learned policies and the stochastic nature of both agents and environments make testing the behavior of deep RL agents difficult. We present a search-based testing framework that enables a wide range of novel analysis capabilities for evaluating the safety and performance of deep RL agents. For safety testing, our framework utilizes a search algorithm that searches for a reference trace that solves the RL task. The backtracking states of the search, called boundary states, pose safety-critical situations. We create safety test-suites that evaluate how well the RL agent escapes safety-critical situations near these boundary states. For robust performance testing, we create a diverse set of traces via fuzz testing. These fuzz traces are used to bring the agent into a wide variety of potentially unknown states from which the average performance of the agent is compared to the average performance of the fuzz traces. We apply our search-based testing approach on RL for Nintendo's Super Mario Bros.

<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@inproceedings{ijcai2022p0072,
  title     = {Search-Based Testing of Reinforcement Learning},
  author    = {Tappler, Martin and Cano Córdoba, Filip and Aichernig, Bernhard K. and Könighofer, Bettina},
  booktitle = {Proceedings of the Thirty-First International Joint Conference on
               Artificial Intelligence, {IJCAI-22}},
  publisher = {International Joint Conferences on Artificial Intelligence Organization},
  editor    = {Lud De Raedt},
  pages     = {503--510},
  year      = {2022},
  month     = {7},
  note      = {Main Track},
  doi       = {10.24963/ijcai.2022/72},
  url       = {https://doi.org/10.24963/ijcai.2022/72},
}

</pre>
</details>
</div>
</details>

---

## Theses ##

<!-- ## 2019 ## -->


---

<details>
<summary> 
<strong style="color:#52adc8">Towards Responsible AI: Advances in Safety, Fairness, and Accountability of Autonomous Systems</strong> <br>
Filip Cano Córdoba
<strong>PhD Thesis</strong>, 2025.
<!-- <a href="https://graz.elsevierpure.com/files/92669538/PhD_Thesis_Filip_Cano.pdf"> -->
<a href="./../files/PhD_Thesis_Filip_Cano.pdf">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
Ensuring responsible use of artificial intelligence (AI) has become imperative as autonomous systems increasingly influence critical societal domains. However, the concept of trustworthy AI remains broad and multi-faceted. This thesis advances knowledge in the safety, fairness, transparency, and accountability of AI systems.

In safety, we extend classical deterministic shielding techniques to become resilient against delayed observations, enabling practical deployment in real-world conditions. 
We also implement both deterministic and probabilistic safety shields into simulated autonomous vehicles to prevent collisions with road users, validating the use of these techniques in realistic driving simulators.

We introduce fairness shields, a novel post-processing approach to enforce group fairness in sequential decision-making settings over finite and periodic time horizons. By optimizing intervention costs while strictly ensuring fairness constraints, this method efficiently balances fairness with minimal interference.

For transparency and accountability, we propose a formal framework for assessing intentional behaviour in probabilistic decision-making agents, introducing quantitative metrics of agency and intention quotient. We use these metrics to propose a retrospective analysis of intention, useful for determining responsibility when autonomous systems cause unintended harm.

Finally, we unify these contributions through the reactive decision-making framework, providing a general formalization that consolidates previous approaches. Collectively, the advancements presented contribute practically to the realization of safer, fairer, and more accountable AI systems, laying the foundations for future research in trustworthy AI.
<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@phdthesis{cano2025towards,
  title = "Towards Responsible AI: Advances in Safety, Fairness, and Accountability of Autonomous Systems",
  author = "{Cano C\'ordoba}, Filip",
  year = "2025",
  school = "Graz University of Technology (90000)",
}
</pre>
</details>
</div>
</details>

---


<details>
<summary> 
<strong style="color:#52adc8">An Introduction to Polytope Theory through Ehrhart's Theorem</strong> <br>
Filip Cano Córdoba
<strong>Master Thesis</strong>, 2019.
<a href="https://upcommons.upc.edu/handle/2117/171328">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
A classic introduction to polytope theory is presented, serving as the foundation to develop more advanced theoretical tools, namely the algebra of polyhedra and the use of valuations. The main theoretical objective is the construction of the so called Berline-Vergne valuation. Most of the theoretical development is aimed towards this goal. A little survey on Ehrhart positivity is presented, as well as some calculations that lead to conjecture that generalized permutohedra have positive coefficients in their Ehrhart polynomials. Throughout the thesis three different proofs of Ehrhart's theorem are presented, as an application of the new techniques developed.

<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@mastersthesis{cano2019introduction,
  title={An Introduction to Polytope Theory through Ehrhart's Theorem},
  author={Cano C{\'o}rdoba, Filip},
  type={M.S. thesis},
  year={2019},
  school={Universitat Polit{\`e}cnica de Catalunya}
}
</pre>
</details>
</div>
</details>

---

<!-- ## 2018 ## -->


<details>
<summary> 
<strong style="color:#52adc8">Theoretical study of artificial neural networks</strong> <br>
Filip Cano Córdoba, <strong>Bachelor Thesis</strong>, 2018.
<a href="https://upcommons.upc.edu/bitstream/handle/2117/121051/memoria.pdf">
<img src="./../images/pdf-svg.svg" width=16em title="pdf"/>
</a>
</summary>
<br>
<div style="margin-left: 2em">
<strong> Abstract: </strong>
The basic structure and definitions of artificial neural networks are exposed, as an introduction to Machine Learning algorithms. The theoretical description is emphasized and representation power of both shallow and deep networks is studied, proving the so called \textit{Universality Theorem}. Then the properties and limitations of learning algorithms are studied. More specifically, the \textit{No Free Lunch Theorem} is presented and proven, and then some recent approaches to the open problem of convergence of Stochastic Gradient Descent applied to neural networks are presented. Finally, a concept of forgetting in neural networks is introduced and some results on this model are given throughout the thesis.

<br>
<br>
<details><summary>BibTex:</summary>
<pre>
@mastersthesis{cano2018theoretical,
  title={Theoretical study of artificial neural networks},
  author={Cano C{\'o}rdoba, Felipe},
  type={B.S. thesis},
  year={2018},
  school={Universitat Polit{\`e}cnica de Catalunya}
}
</pre>
</details>
</div>
</details>


<!-- ## Preprints

--- -->



