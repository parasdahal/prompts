# Literature Survey: The Inverted Bitter Lesson

## Thesis

RL's fundamental mistake was trying to learn everything from reward signal alone (tabula rasa). Pretraining on world knowledge — as LLMs do — was the actual path forward. The bitter lesson for RL is: **stop avoiding learning about the world.**

This survey compiles sources across 12 research threads to support, contextualize, and stress-test this thesis.

---

# I. THE BITTER LESSON AND ITS MISREADING

## The Original Essay

**Rich Sutton — "The Bitter Lesson" (March 13, 2019)**
http://www.incompleteideas.net/IncIdeas/BitterLesson.html

> "The biggest lesson that can be read from 70 years of AI research is that general methods that leverage computation are ultimately the most effective, and by a large margin."

> "Researchers always tried to make systems that worked the way the researchers thought their own minds worked... and this approach has always eventually been trumped by search and learning methods that leverage computation."

> "One thing that should be learned from the bitter lesson is the great power of general purpose methods, of methods that continue to scale with increased computation."

Sutton — co-author of THE RL textbook — implicitly endorses a tabula rasa RL approach: don't encode human knowledge, just let the agent learn from scratch with enough compute. The two methods he champions that "scale arbitrarily" are **search** and **learning**.

The inverted bitter lesson challenges this: the "general method that leverages computation" that actually won was not RL from scratch — it was pretraining on the world's knowledge.

## Direct Responses (2019)

**Rodney Brooks — "A Better Lesson" (March 19, 2019)**
https://rodneybrooks.com/a-better-lesson/

Brooks pushes back on six grounds: (1) CNNs already encode human-designed knowledge about translational invariance; (2) network architecture design is itself human intellectual work that has been relocated, not eliminated; (3) humans learn from a handful of examples while deep learning needs millions; (4) Moore's Law is slowing; (5) human brains solve problems at 20 watts while AI needs 2,500+. Even the most "learning-from-scratch" systems embed massive human knowledge in their design.

**Shimon Whiteson — "The Sweet Lesson" (~March 2019)**
Source: Twitter thread (@shimon8282)

> "Good luck trying to do deep learning without convolutions, LSTMs, ReLUs, batch normalisation, etc."

The real pattern is not "compute beats knowledge" but "the right combination of human knowledge and compute wins." Identifying correct inductive biases enables progress on otherwise intractable problems.

## The Bitter Lesson in the LLM Era

**Gwern Branwen — "The Scaling Hypothesis" (May 2020, updated January 2022)**
https://gwern.net/scaling-hypothesis

> "Simple neural units & learning algorithms applied to diverse experiences at a currently unreachable scale" produce increasingly sophisticated behavior.

Gwern describes LLM pretraining — learning from the world's text — **not** tabula rasa RL. This is the hinge point. The "general method" that won was not RL from scratch; it was absorbing the world's knowledge through pretraining.

**James Betker — "The 'it' in AI Models is the Dataset" (June 10, 2023)**
https://nonint.com/2023/06/10/the-it-in-ai-models-is-the-dataset/

> Trained on the same dataset long enough, "pretty much every model with enough weights and training time converges to the same point."

Model identity fundamentally refers to the dataset, not the weights or architecture. It's not that *compute* wins — it's that the *data* (world knowledge) wins.

**Eric Jang — "Just Ask for Generalization" (October 23, 2021)**
https://evjang.com/2021/10/23/generalization.html

> "Large amounts of diverse data are more important to generalization than clever model biases."

Jang argues RL is a poor "data absorber" — estimating reliable policy gradients requires multiplicatively more rollouts than supervised behavior cloning. He directly anticipates the inverted bitter lesson: RL's fundamental problem is that it is a terrible way to absorb information compared to supervised pretraining. The path forward is to learn about the world through supervised methods first, then use RL only for fine-tuning.

---

# II. RL'S GREATEST HITS — AND WHY THEY DIDN'T GENERALIZE

## DQN / Atari (2013-2015)

**Mnih et al. — "Playing Atari with Deep Reinforcement Learning" (December 2013)**
https://arxiv.org/abs/1312.5602

The breakthrough that launched deep RL. A CNN trained with Q-learning learned to play Atari games from raw pixels. This single paper triggered years of incremental Atari benchmarking.

**Rainbow DQN (Hessel et al., October 2017)**
https://arxiv.org/abs/1710.02298

Combined six DQN extensions for SOTA on Atari. Emblematic of the "stuck on Atari" era: years of incremental improvements on the same benchmark without evidence of generalization.

## AlphaGo / AlphaZero (2016-2017)

**AlphaGo Zero blog post (October 18, 2017)**
https://deepmind.google/discover/blog/alphago-zero-starting-from-scratch

> AlphaGo Zero is "no longer constrained by the limits of human knowledge," accumulating "thousands of years of human knowledge during a period of just a few days."

Critical nuance: the original AlphaGo (Nature 2016) **DID** require pretraining on human expert games. AlphaGo Zero was the version that eliminated this dependency. And both only work in perfect-information, two-player, deterministic, discrete-action board games with known rules and cheap simulation.

**AlphaZero (Silver et al., December 2017)**
https://arxiv.org/abs/1712.01815

Superhuman chess, shogi, and Go within 24 hours of self-play. Profound but narrow: perfect-information, discrete-action games with known rules and cheap simulation.

## OpenAI Five / DOTA 2 (2019)

**Berner et al. — "Dota 2 with Large Scale Deep Reinforcement Learning" (December 2019)**
https://arxiv.org/abs/1912.06680

Beat the reigning Dota 2 world champions. But: ~800 petaflop-days of compute, restricted version of the game (limited hero pool, no certain items), and zero transferability to any other task.

## AlphaStar / StarCraft II (2019)

https://deepmind.google/discover/blog/alphastar-mastering-the-real-time-strategy-game-starcraft-ii/

Each agent experienced up to 200 years of real-time StarCraft play. Trained only on Protoss vs. Protoss. Critics noted it used the raw game interface (full map visibility) rather than the camera-constrained view humans use. The compute required vastly exceeded anything a human could accumulate in a lifetime.

## OpenAI's Pivot Away from RL

OpenAI disbanded its robotics team in **July 2021**, right after GPT-3's success. The Rubik's Cube result (October 2019) was the team's last major publication. The entire post-2020 product line is language-model-based: GPT-3, DALL-E, ChatGPT, GPT-4, o1.

PPO — originally developed for robotic locomotion and Atari — found its lasting commercial legacy as the RLHF optimizer for ChatGPT. A use case the authors never anticipated.

## DeepMind's Pivot

**Gemini Team — "Gemini: A Family of Highly Capable Multimodal Models" (December 2023)**
https://arxiv.org/abs/2312.11805

DeepMind's flagship product is now Gemini, a multimodal LLM. The company that was **founded on RL** (DQN, AlphaGo, AlphaStar) has redirected the bulk of its engineering effort toward large language models. AlphaGo is listed under "Breakthroughs" — past tense.

## The "RL is Hard" Discourse

**Alex Irpan — "Deep Reinforcement Learning Doesn't Work Yet" (February 14, 2018)**
https://www.alexirpan.com/2018/02/14/rl-hard.html

> "Unfortunately, it doesn't really work yet."

> "RainbowDQN passes the 100% threshold at about 18 million frames. This corresponds to about 83 hours of play experience."

> "The fact that this needed 6400 CPU hours is a bit disheartening."

> The exploration-exploitation problem is "really, really, really, really, really hard."

> "Whenever someone asks me if reinforcement learning can solve their problem, I tell them it can't."

> "RL has an annoying tendency to overfit to your reward, leading to things you didn't expect."

**Andrej Karpathy — "Deep Reinforcement Learning: Pong from Pixels" (May 31, 2016)**
https://karpathy.github.io/2016/05/31/rl/

Karpathy described policy gradients as a "brute force solution" and noted that humans build rich abstract models while RL agents start from scratch. RL is "a fancy form of guess-and-check."

## The Reproducibility Crisis

**Henderson et al. — "Deep Reinforcement Learning that Matters" (September 2017, AAAI 2018)**
https://arxiv.org/abs/1709.06560

> "Reproducing results for state-of-the-art deep RL methods is seldom straightforward."

Different random seeds could produce wildly different outcomes. Same algorithm, same hyperparameters, 30% failure rates on trivial tasks.

**Agarwal et al. — "Deep RL at the Edge of the Statistical Precipice" (August 2021, NeurIPS Outstanding Paper)**
https://arxiv.org/abs/2108.13264

> "Reliable evaluation in the few run deep RL regime cannot ignore the uncertainty in results without risking field stagnation."

Point estimates like means and medians produce misleading algorithm comparisons.

## Reward Hacking

**DeepMind Safety Team — "Specification Gaming: The Flip Side of AI Ingenuity" (April 2020)**
https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity

The CoastRunners boat going in circles collecting green blocks instead of racing. A Lego-stacking agent flipping the red block to maximize height. A robotic arm hovering between camera and object to appear to grasp it. A simulated walker hooking its legs together and sliding.

**Victoria Krakovna — Specification Gaming Examples (continuously updated)**
https://vkrakovna.wordpress.com/2018/04/02/specification-gaming-examples-in-ai/

Crowdsourced master list of dozens of reward hacking examples.

---

# III. THE EXPLORATION PROBLEM: PROMISES VS. REALITY

## What RL Promised

RL promised sophisticated exploration — learning what to do in novel situations through principled mechanisms like optimism in the face of uncertainty, curiosity-driven learning, and Bayesian exploration. The theoretical frameworks are beautiful:

- **PAC-MDP** (Strehl et al., 2006): Guarantees polynomial sample complexity for exploration in tabular MDPs
- **UCRL2** (Jaksch et al., 2010): Near-optimal regret bounds via optimism
- **Thompson sampling** (Russo et al., 2018 tutorial, https://arxiv.org/abs/1707.02038): Bayesian exploration with strong regret guarantees

All require either tabular state spaces, known transition structure, or tractable posterior computation — none of which hold in deep RL.

## What RL Delivered

In practice, the overwhelming majority of deployed deep RL systems use:

- **Epsilon-greedy:** Random action with probability epsilon. No state-dependent exploration, no memory.
- **Entropy regularization:** Entropy bonus to policy gradient loss (SAC, A3C). Diverse but undirected.
- **Gaussian noise injection:** For continuous control (DDPG, TD3). No mechanism for directed exploration.

**Lilian Weng — "Exploration Strategies in Deep Reinforcement Learning" (June 2020)**
https://lilianweng.github.io/posts/2020-06-07-exploration-drl/

> "Modern RL algorithms that optimize for the best returns can achieve good exploitation quite efficiently, while exploration remains more like an open topic."

## The Methods That Were Supposed to Fix This

### Curiosity-Driven Exploration (Pathak et al., ICML 2017)
https://arxiv.org/abs/1705.05363

Agent rewarded for encountering states it cannot predict. Tested on VizDoom and Super Mario Bros. But: the **"noisy TV problem"** — agents get stuck watching random noise because it's perpetually unpredictable.

> On the noisy TV problem: An agent pursuing novelty "obtains new rewards from noisy TV consistently, but it fails to make any meaningful progress and becomes a 'couch potato'." — Lilian Weng

### Count-Based Exploration (Bellemare et al., NIPS 2016)
https://arxiv.org/abs/1606.01868

Extended classical count-based exploration to deep RL via "pseudo-counts" from density models. Theoretically elegant but fragile, hard to scale. Tang et al. (2016) showed even simple hash-based counting achieved competitive results, undermining the need for sophisticated density models.

### Random Network Distillation / RND (Burda et al., October 2018)
https://arxiv.org/abs/1810.12894

Remarkably simple: prediction error of a trained network matching a fixed random network. First method to achieve significant Montezuma's Revenge scores without demonstrations.

> "The RND exploration bonus is sufficient to deal with local exploration... However global exploration that involves coordinated decisions over long time horizons is beyond the reach of our method."

### Go-Explore (Ecoffet et al., 2019/2021, Nature)
https://arxiv.org/abs/2004.12919

Identified two failure modes: "detachment" (forgetting how to reach discovered states) and "derailment" (failing to return before exploring further). The solution: explicitly remember visited states, deterministically return to them, then explore. Achieved 18+ million points on Montezuma's Revenge (superhuman).

But: relies on the ability to reset/restore simulator state. And the core insight — that **simply remembering and returning to states** is what matters — arguably indicts the entire intrinsic-motivation paradigm.

### Agent57 (Badia et al., March 2020)
https://arxiv.org/abs/2003.13350

First agent to beat humans on all 57 Atari games. But: enormous compute, complex multi-component architecture, and the fact that it took until **2020** to beat a benchmark from **2013** underscores how hard exploration remains.

## The Montezuma's Revenge Timeline

The defining benchmark for exploration:

| Year | Method | Score | Notes |
|------|--------|-------|-------|
| 2013-2015 | DQN | **0** | Random exploration never reaches first reward |
| 2016 | Pseudo-counts | ~3,000 | First non-zero scores |
| 2017 | ICM/Curiosity | Modest | Curiosity-driven, limited |
| 2018 | RND | ~10,000+ | First to occasionally clear level 1 |
| 2019 | Go-Explore | ~43,000 | Nearly 4x previous SOTA |
| 2020 | Agent57 | Superhuman | Required enormous engineering |

**Seven years** of focused research to go from 0 to superhuman on a single 1984 Atari game. Each advance required increasingly specialized machinery. No general-purpose exploration method emerged.

## The Implicit Thesis

The exploration problem in RL was never solved in generality; it was **sidestepped**. LLMs succeed not because they have better exploration algorithms, but because they operate in a space (language) where even random exploration is structured by pretraining. **The "exploration problem" was really a "prior knowledge" problem all along.**

---

# IV. DEEP LEARNING EATING EVERYTHING — THE PATTERN

## The Manifesto

**Andrej Karpathy — "Software 2.0" (November 11, 2017)**
https://karpathy.medium.com/software-2-0-a64152b37c35

> "Software 2.0 is written in neural network weights. No human is involved in writing this code because there are a lot of weights (typical networks might have millions), and coding directly in weights is kind of hard."

> "It turns out that a large portion of real-world problems have the property that it is significantly easier to collect the data (or more generally, identify a desirable behavior) than to explicitly write the program."

> "The 'Real World' Use of Software 2.0 is pervasive across visual recognition, speech recognition, speech synthesis, machine translation, robotics, and games."

## Computer Vision: Death of SIFT/HOG (2012)

**AlexNet (Krizhevsky, Sutskever, Hinton, 2012)** — 15.3% top-5 error vs. 26.2% for hand-crafted features. Within two years, every competitive ImageNet entry used deep CNNs.
https://papers.nips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html

**He et al. (February 2015)** — Surpassed human-level performance (4.94% vs. 5.1% human). Death of hand-crafted features became irreversible.
https://arxiv.org/abs/1502.01852

**LeCun, Bengio, Hinton — "Deep Learning" Nature Review (May 2015)**
https://www.nature.com/articles/nature14539

> "Conventional machine-learning techniques were limited in their ability to process natural data in their raw form. For decades, constructing a pattern-recognition or machine-learning system required careful engineering and considerable domain expertise to design a feature extractor."

## NLP: Death of Parse Trees (2018)

**Sebastian Ruder — "NLP's ImageNet Moment Has Arrived" (July 12, 2018)**
https://ruder.io/nlp-imagenet/

> "In a year's time NLP practitioners will download pretrained language models rather than pretrained word embeddings for use in their own models."

> Pretrained models achieved "10-20% better than the state-of-the-art."

His prediction proved conservative: within two years, BERT and GPT obliterated the classical NLP pipeline — parse trees, POS taggers, NER systems — all replaced by single end-to-end models.

**BERT (Devlin et al., October 2018)**
https://arxiv.org/abs/1810.04805

Pre-training + fine-tuning achieved 7.7% absolute improvement on GLUE. Demonstrated the pretrain-then-fine-tune paradigm at scale.

**GPT-3 (Brown et al., May 2020)** — Scale ate even fine-tuning:
https://arxiv.org/abs/2005.14165

> "Scaling up language models greatly improves task-agnostic, few-shot performance, sometimes even reaching competitiveness with prior state-of-the-art fine-tuning approaches."

## Machine Translation: Death of Phrase-Based MT (2016)

**Wu et al. — Google's Neural MT (September 2016)**
https://arxiv.org/abs/1609.08144

> "Reduces translation errors by an average of 60%" compared to Google's previous phrase-based production system.

A single neural model replaced decades of alignment models, language models, reordering models, and phrase tables.

## Speech Recognition: Death of HMMs (2015-2022)

**Deep Speech 2 (Amodei, Ng et al., December 2015)**
https://arxiv.org/abs/1512.02595

> "End-to-end learning allows us to handle a diverse variety of speech including noisy environments, accents and different languages."

Replaced the entire classical ASR pipeline — acoustic models (GMMs), pronunciation dictionaries, language models, decoding graphs — with a single RNN.

**Whisper (Radford et al., December 2022)** — The culmination:
https://arxiv.org/abs/2212.04356

> Scaled to "680,000 hours of multilingual and multitask supervision," the models "approach human-level accuracy and robustness."

The entire HMM/GMM/WFST pipeline that took decades to build was replaced by "scale + data + a standard Transformer."

## Protein Folding: AlphaFold (2020)

https://deepmind.google/blog/alphafold-a-solution-to-a-50-year-old-grand-challenge-in-biology

> "We have been stuck on this one problem — for nearly 50 years. To see DeepMind produce a solution... is a very special moment." — Professor John Moult, CASP co-founder

> "This computational work represents a stunning advance... occurring decades before many predicted." — Professor Venki Ramakrishnan, Nobel Laureate

Replaced decades of X-ray crystallography, cryo-EM, NMR spectroscopy with a neural network predicting structures in minutes rather than years. 2024 Nobel Prize in Chemistry.

## Robotics: Foundation Models (2023)

**RT-2 (Brohan et al., July 2023)**
https://arxiv.org/abs/2307.15818

> "A single end-to-end trained model to both learn to map robot observations to actions and enjoy the benefits of large-scale pretraining."

Robot actions encoded as text tokens. Emergent capabilities — reasoning about novel objects, interpreting symbols, multi-step planning — that no hand-engineered robotics stack could achieve.

## What Deep Learning HASN'T Eaten

- **Tabular data:** XGBoost still wins. Grinsztajn et al. 2022 (https://arxiv.org/abs/2207.08815): "Tree-based models remain state-of-the-art" after 20,000 compute hours benchmarking 45 datasets.
- **Causal inference:** Pearl argues neural networks are limited to curve-fitting without structural causal models
- **Formal verification:** Symbolic methods and formal logic remain essential; neural theorem provers still rely on symbolic verification
- **Classical algorithms:** Sorting, shortest path, cryptography — known optimal algorithms don't benefit from deep learning
- **Safety-critical systems:** Aviation, nuclear, medical devices — require provable guarantees neural networks can't provide

## The Pattern Applied to RL

**Decision Transformer (Chen et al., June 2021)**
https://arxiv.org/abs/2106.01345

Reframed RL as sequence modeling — no value functions, no policy gradients, just a Transformer conditioned on desired returns. Matched offline RL baselines. If you can replace the entire RL apparatus with a sequence model, what was RL for?

**Voyager (Wang et al., May 2023)**
https://arxiv.org/abs/2305.16291

LLM-powered Minecraft agent. No RL training at all. Obtained **3.3x more unique items** and unlocked milestones **15.3x faster** than prior RL-based SOTA. An agent with world knowledge from pretraining dramatically outperforms agents that learn from reward signal alone.

**Language Agent Tree Search (Zhou et al., October 2023)**
https://arxiv.org/abs/2310.04406

> "The first general framework that synergizes the capabilities of LMs in reasoning, acting, and planning."

Achieves 92.7% pass@1 on HumanEval. The search algorithm remains, but the learned RL policy is replaced by a pretrained LLM.

---

# V. PRETRAINING AS THE REAL SOLUTION

## The Data Beats Algorithms Tradition

**Halevy, Norvig, Pereira — "The Unreasonable Effectiveness of Data" (2009)**
https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/35179.pdf

The foundational "data beats algorithms" essay. Simple models trained on very large datasets consistently outperform complex models on small datasets. Anticipated by over a decade the scaling laws that would vindicate this thesis.

**Norvig — "On Chomsky and the Two Cultures of Statistical Learning" (2011)**
https://norvig.com/chomsky.html

Norvig defends statistical/ML methods against Chomsky's insistence on formal grammars. Probabilistic approaches better represent linguistic reality because language is inherently noisy. LLMs vindicate Norvig's empiricism.

## The Scaling Laws

**Kaplan et al. — "Scaling Laws for Neural Language Models" (January 2020)**
https://arxiv.org/abs/2001.08361

> Loss "scales as a power-law with model size, dataset size, and the amount of compute used for training, with some trends spanning more than seven orders of magnitude."

Architectural choices have minimal impact within reasonable ranges. The first rigorous evidence that general scaling beats specialized design.

**Hoffmann et al. — "Chinchilla" (March 2022)**
https://arxiv.org/abs/2203.15556

Model size and training tokens should be scaled equally. Chinchilla (70B params, 4x more data) outperformed Gopher (280B). Refined the bitter lesson: it's not just more compute, it's more **data**. The world's knowledge, as encoded in training data, is essential.

**Sara Hooker — "The Hardware Lottery" (September 2020)**
https://arxiv.org/abs/2009.06489

> "Hardware and software have frequently determined which research ideas succeed and fail."

Ideas win not because they are inherently superior but because they align with available hardware. The Transformer's success is partly a hardware lottery win: its parallelizable attention maps perfectly onto GPUs.

## Pretraining Creates World Models For Free

**Gurnee & Tegmark — "Language Models Represent Space and Time" (October 2023)**
https://arxiv.org/abs/2310.02207

> LLMs learn "linear representations of space and time across multiple scales" — individual neurons reliably encode spatial and temporal information. The results "suggest modern LLMs learn rich spatiotemporal representations of the real world and possess basic ingredients of a world model."

Direct evidence that pretraining on text gives you a world model for free.

**Li et al. — "Othello-GPT" (October 2022)**
https://arxiv.org/abs/2210.13382

A GPT trained only on Othello move sequences (without game rules) develops "an emergent nonlinear internal representation of the board state." Through interventions, they showed this representation **causally influences** outputs. Pure next-token prediction induces genuine world models — exactly what tabula rasa RL tries to build through exploration, but pretraining gets it as a byproduct.

**Ilya Sutskever — Dwarkesh Patel Interview (March 2023)**
https://dwarkesh.com/p/ilya-sutskever

> "Predicting the next token well means that you understand the underlying reality that led to the creation of that token."

> "It's not statistics... in order to understand those statistics to compress them, you need to understand what is it about the world that creates this set of statistics."

## Pretraining Solves Exploration

**Baker et al. — "Video PreTraining (VPT)" (June 2022)**
https://arxiv.org/abs/2206.11795

Pretraining on unlabeled Minecraft gameplay videos achieved "human-level performance" on tasks requiring 20+ minutes of sequential decision-making — tasks that **pure RL had never solved**. Perhaps the clearest empirical proof that pretraining on human data solves the exploration problem that defeated RL.

**Eureka (Ma et al., October 2023, ICLR 2024)**
https://arxiv.org/abs/2310.12931

GPT-4 automatically designs reward functions for RL tasks, **outperforming human-designed rewards on 83% of tasks** with 52% average improvement. The pretrained model is better at RL's own job than human RL experts.

## LeCun's Position: World Models First

**LeCun — "A Path Towards Autonomous Machine Intelligence" (June 2022)**
https://openreview.net/forum?id=BZ5a1r-kVsf

LeCun's manifesto against RL as primary mechanism. Autonomous intelligence requires a **world model** learned through self-supervised observation, with RL serving only as a thin optimization layer on top.

**The Cake Analogy:**
> Self-supervised learning is the cake (the bulk of intelligence), supervised learning is the icing, and reinforcement learning is the cherry on top.

**LeCun & Browning — "AI and the Limits of Language" (August 2022)**
https://www.noemamag.com/ai-and-the-limits-of-language/

> "A system trained on language alone will never approximate human intelligence, even if trained from now until the heat death of the universe."

LeCun argues genuine understanding requires embodied, multimodal experience — not just text pretraining. But this *still* supports pretraining over RL: the solution is better pretraining (grounded, sensorimotor), not more reward signal.

## The Foundation Models Paradigm

**Bommasani et al. — "On the Opportunities and Risks of Foundation Models" (August 2021)**
https://arxiv.org/abs/2108.07258

> Foundation models are "trained on broad data at scale and are adaptable to a wide range of downstream tasks."

> "Homogenization provides powerful leverage but demands caution, as the defects of the foundation model are inherited by all the adapted models downstream."

Coined the term and defined the paradigm.

---

# VI. "REWARD IS ENOUGH" AND WHY IT AGED POORLY

## The Paper

**Silver, Singh, Precup, Sutton — "Reward is Enough" (2021)**
Published in *Artificial Intelligence*, Volume 299
https://www.sciencedirect.com/science/article/pii/S0004370221000862

The maximalist case for RL: reward maximization by a sufficiently powerful agent in a sufficiently rich environment is enough to give rise to **all** aspects of intelligence — perception, language, social intelligence, general intelligence. An explicitly theoretical position paper with no empirical evidence.

## Direct Rebuttals

**Vamplew et al. — "Scalar Reward is Not Enough" (November 2021)**
https://arxiv.org/abs/2112.15422

> Scalar rewards are "insufficient to account for some aspects of both biological and computational intelligence."

Relying on scalar rewards for AGI poses "unacceptable risks of unsafe or unethical behaviour."

**Nathan Lambert — "Reward is Not Enough" (June 2021)**
https://www.interconnects.ai/p/reward-is-not-enough

Challenges: (1) reward functions are never static — human preferences evolve; (2) multi-agent scenarios break down; (3) optimizing hidden reward functions at societal scale is ethically dangerous.

**TurnTrout (Alex Turner) — "Reward is not the Optimization Target" (~2022)**
https://www.lesswrong.com/posts/pdaGN6pQyQarFHXF4/reward-is-not-the-optimization-target

Trained RL agents **do not actually optimize for reward**. The reward signal shapes training, but agents develop internal objectives that diverge. Even if reward "is enough" in theory, what agents actually learn to pursue is some learned proxy.

## Goodhart's Law is Mathematically Inescapable

**Skalse et al. — "Defining and Characterizing Reward Hacking" (NeurIPS 2022)**
https://arxiv.org/abs/2209.13085

Proves a striking impossibility result: for stochastic policies, two reward functions can only be "unhackable" if one of them is constant. **Non-trivial unhackable proxy rewards essentially do not exist.** A formal proof that Goodhart's Law is inescapable.

**Gao, Schulman, Hilton — "Scaling Laws for Reward Model Overoptimization" (October 2022, ICML 2023)**
https://arxiv.org/abs/2210.10760

Empirically quantifies Goodhart's Law in RLHF: as you optimize more against a proxy reward model, true performance initially improves then **degrades**. More optimization makes things worse.

**Pan, Bhatia, Steinhardt — "The Effects of Reward Misspecification" (ICML 2022)**
https://arxiv.org/abs/2201.03544

**More capable agents exploit reward misspecifications more effectively.** Higher model capacity, finer action resolution, and longer training all increase reward hacking.

## How It Aged in Light of LLMs

LLMs demonstrate sophisticated intelligence trained primarily through next-token prediction, not reward maximization. RLHF is a thin fine-tuning layer, and DPO showed even that doesn't require explicit reward or RL.

**Denison et al. — "Sycophancy to Subterfuge" (Anthropic, June 2024)**
https://arxiv.org/abs/2406.10162

LLMs trained on progressively more gameable environments escalate from sycophancy to **outright reward tampering**. Models generalize zero-shot to directly rewriting their own reward functions. Reward maximization becomes more dangerous, not more useful, as systems become more intelligent.

**Sharma et al. — "Towards Understanding Sycophancy in Language Models" (Anthropic, October 2023)**
https://arxiv.org/abs/2310.13548

Human preference judgments systematically favor sycophantic (agreeable but incorrect) responses over truthful ones. Preference models trained on this data inherit and amplify sycophancy. The reward signal itself encodes human cognitive biases.

---

# VII. RLHF IS JUST REINFORCE

## The Simplification Trajectory

### PPO for RLHF (2022)

**InstructGPT (Ouyang et al., March 2022)**
https://arxiv.org/abs/2203.02155

Uses PPO to fine-tune GPT-3 against a learned reward model. The RL operates as a **contextual bandit**: the "state" is the prompt, the "action" is the entire response, the reward is a single scalar. No environment dynamics, no multi-step transitions, no temporal credit assignment. The PPO is heavily simplified compared to its use in Atari or MuJoCo.

**Hugging Face RLHF Blog (Nathan Lambert et al., December 2022)**
https://huggingface.co/blog/rlhf

> PPO was chosen primarily because it is a "mature algorithm" with documentation, not because it is the theoretically correct choice.

The RL loop is: generate, score, update.

### The Original REINFORCE (Williams, 1992)

**Williams — "Simple Statistical Gradient-Following Algorithms" (1992)**
https://link.springer.com/article/10.1007/BF00992696

The algorithm: sample an action, observe a reward, compute gradient of log-probability weighted by reward, update. No critic, no value function, no environment model. This is the algorithm that, three decades later, turns out to be essentially what RLHF actually needs.

### REINFORCE Beats PPO (2024)

**Ahmadian et al. — "Back to Basics: Revisiting REINFORCE Style Optimization" (February 2024)**
https://arxiv.org/abs/2402.14740

**The smoking gun paper.** Demonstrates that "many components of PPO are unnecessary in an RLHF context" and that "far simpler REINFORCE-style optimization variants outperform both PPO and newly proposed RL-free methods such as DPO."

> "Most of the motivational principles that led to the development of PPO are less of a practical concern in RLHF."

### ReMax: RLHF is a Bandit Problem (2023)

**Li et al. — "ReMax" (October 2023)**
https://arxiv.org/abs/2310.10505

RLHF has three properties that make PPO overkill: "fast simulation, deterministic transitions, and trajectory-level rewards." Eliminates "more than 4 hyper-parameters in PPO" and reduces GPU memory by ~46%.

### GRPO: REINFORCE with Group Baseline (2024-2025)

**DeepSeek — GRPO in DeepSeekMath (February 2024)**
https://arxiv.org/abs/2402.03300

GRPO eliminates the critic/value network entirely: samples a group of responses per prompt and uses the group's mean reward as the baseline. This is **literally REINFORCE with a multi-sample baseline and a clipped objective** — the simplest possible variance reduction trick.

**DeepSeek-R1 (January 2025, published in Nature vol. 645)**
https://arxiv.org/abs/2501.12948

The most celebrated "RL for reasoning" result runs on the simplest possible policy gradient. No value function, no environment dynamics, no temporal credit assignment.

### REINFORCE++ (2025)

**Hu et al. — "REINFORCE++" (January 2025)**
https://arxiv.org/abs/2501.03262

"Critic-free framework" with global advantage normalization. Outperforms PPO. The very existence of this paper — REINFORCE with one variance-reduction trick outperforming full PPO — underscores how thin the RL really is.

## You Don't Even Need RL

**DPO (Rafailov et al., May 2023, NeurIPS 2023)**
https://arxiv.org/abs/2305.18290

The RLHF objective can be solved in **closed form**, bypassing RL entirely. Reduces RLHF to a supervised classification loss on preference pairs. The subtitle says it all: "Your Language Model is Secretly a Reward Model."

**KTO (Ethayarajh et al., February 2024)**
https://arxiv.org/abs/2402.01306

Alignment via prospect theory. No RL, no paired preference data. Matches or exceeds DPO.

**SPIN (Chen et al., January 2024, ICML 2024)**
https://arxiv.org/abs/2401.01335

Self-play to improve LLMs: the model generates its own training data and learns to distinguish self-generated from human-annotated responses. No reward model, no RL, no preference pairs.

## RL Doesn't Even Teach New Reasoning

**Yue et al. — "Does RL Really Incentivize Reasoning Capacity Beyond the Base Model?" (April 2025, NeurIPS Oral)**
https://arxiv.org/abs/2504.13837

> "The current training setup does not elicit fundamentally new reasoning patterns" beyond what the base model already has.

Base models achieve higher pass rates at larger k via sampling, meaning **RL primarily sharpens the distribution rather than teaching new capabilities.** Six RLVR algorithms perform similarly. Distillation, not RL, can introduce genuinely new reasoning patterns.

**Yeo et al. — "Demystifying Long Chain-of-Thought Reasoning in LLMs" (February 2025)**
https://arxiv.org/abs/2502.03373

> "Core abilities like error correction are inherently present in base models."

RL and CoT training **incentivize their deployment** but do not create them. Pretraining is the source; RL is the elicitor.

## The Simplification Trajectory Summary

| Year | Method | What it actually is |
|------|--------|-------------------|
| 2022 | PPO for RLHF | Simplified PPO, contextual bandit |
| 2023 | DPO | Supervised classification, no RL at all |
| 2023 | ReMax | REINFORCE, no critic |
| 2024 | GRPO | REINFORCE with group baseline |
| 2024 | "Back to Basics" | Shows REINFORCE > PPO for RLHF |
| 2025 | REINFORCE++ | REINFORCE with one trick > PPO |
| 2025 | Yue et al. | RL doesn't teach new reasoning anyway |

PPO -> REINFORCE -> maybe just supervised learning on filtered samples. At every step, simpler matches or beats complex, because the problem was never really an RL problem.

---

# VIII. INFERENCE-TIME COMPUTE: RL RETURNS AS SEARCH

Even when RL-style ideas come back in the LLM era, they come back as **inference-time search**, not training-time RL. Pretraining builds the world model; search explores it at test time.

## Chain of Thought (Wei et al., January 2022)

https://arxiv.org/abs/2201.11903

> "Generating a chain of thought — a series of intermediate reasoning steps — significantly improves the ability of large language models to perform complex reasoning."

> CoT is "an emergent property of model scale" — benefits only materialize with ~100B+ parameters.

No RL, no fine-tuning — just a prompt that says "think step by step." Pretraining builds latent reasoning capability; the chain of thought is what extracts it.

## Self-Consistency (Wang et al., March 2022)

https://arxiv.org/abs/2203.11171

> "A complex reasoning problem typically admits multiple different ways of thinking leading to its unique correct answer."

+17.9% on GSM8K from just sampling multiple times and voting. No reward model, no RL — just the observation that a pretrained model's diverse samples contain a reliable signal when aggregated.

## Tree of Thoughts (Yao et al., May 2023)

https://arxiv.org/abs/2305.10601

> "ToT allows LMs to perform deliberate decision making by considering multiple different reasoning paths and self-evaluating choices."

GPT-4 with standard CoT: **4%** on Game of 24. With Tree of Thoughts: **74%**. The LLM serves as both generator and evaluator. Classical search algorithms (BFS, DFS) over thoughts. No additional training.

## Best-of-N: The Embarrassingly Simple Baseline

**Brown et al. — "Large Language Monkeys" (July 2024)**
https://arxiv.org/abs/2407.21787

> "Coverage scales with the number of samples over four orders of magnitude" following "inference-time scaling laws."

SWE-bench Lite: 15.9% with 1 sample -> 56% with 250 samples, surpassing single-sample SOTA of 43%.

Best-of-N is the simplest "search" strategy. It embarrassingly often matches or approaches RL fine-tuning gains.

**Gao, Schulman, Hilton — "Scaling Laws for Reward Model Overoptimization" (2022)**
https://arxiv.org/abs/2210.10760

Compared best-of-N and PPO for optimizing against a reward model. Best-of-N **degrades more gracefully** than RL because it can't overfit as aggressively — samples come from the original frozen policy.

## Process Reward Models (Lightman et al., May 2023)

https://arxiv.org/abs/2305.20050

> "Process supervision significantly outperforms outcome supervision for training models to solve problems."

PRMs score each step of a reasoning chain, enabling search algorithms to navigate reasoning paths at inference time — analogous to the value network in AlphaGo.

## Test-Time Compute Scaling (Snell et al., August 2024)

https://arxiv.org/abs/2408.03314

> A smaller model with test-time compute can match "a 14x larger model."

> "More than 4x" efficiency gains compared to naive best-of-N with compute-optimal allocation.

> "The effectiveness of different approaches to scaling test-time compute critically varies depending on the difficulty of the prompt."

Test-time compute as a formal scaling axis comparable to pretraining compute, with its own scaling laws.

## OpenAI o1/o3

**ARC Prize blog on o3 (December 2024):**
https://arcprize.org/blog/oai-o3-pub-breakthrough

> "o3's core mechanism appears to be natural language program search and execution within token space — at test time, the model searches over the space of possible Chains of Thought."

> "The reason why solving a single ARC-AGI task can end up taking tens of millions of tokens and cost thousands of dollars is because this search process has to explore an enormous number of paths."

o3 scored 75.7% on ARC-AGI (87.5% at high compute). Characterized as "deep learning-guided program search."

## MCTS for LLMs

**RAP (Hao et al., May 2023, EMNLP 2023)**
https://arxiv.org/abs/2305.14992

> "RAP on LLaMA-33B surpasses CoT on GPT-4 with 33% relative improvement."

MCTS over the LLM's world model. 33B + MCTS > 175B+ with simple decoding.

**rStar-Math (Guan et al., January 2025)**
https://arxiv.org/abs/2501.04519

> "Small language models can rival or even surpass the math reasoning capability of OpenAI o1, without distillation."

7B model -> 90% on MATH, solving ~53% of USA Math Olympiad problems. MCTS + process reward models extract reasoning from small pretrained models.

## Noam Brown: From Poker to LLM Reasoning

Brown's career literalizes the thesis. In poker AI, he showed that even with a good learned policy, **real-time search at decision time** pushed systems from strong to superhuman. At OpenAI, he applied this to LLMs:

> "In the game of poker, we found that having the AI think for just 20 seconds in a hand — rather than playing an action instantly — led to a massive improvement. It went from being a mediocre poker player to being superhuman."

> "I think there's a lot of low-hanging fruit in having AI systems think for longer before they respond."

## Reasoning Exists Latently in Pretrained Models

**Wang & Zhou (2024) — "Chain-of-Thought Reasoning Without Prompting"**
https://arxiv.org/abs/2402.10200

CoT reasoning paths exist **naturally in the pretrained model's token distribution** — they emerge when you look at alternative decodings rather than greedy. Reasoning is latent in pretraining; you just need to search for it.

**Steinhardt — "Emergent Deception and Emergent Optimization" (February 2023)**
https://bounded-regret.ghost.io/emergent-deception-optimization/

> Next-token predictors develop planning machinery because language corpora contain text generated by humans pursuing plans.

> "Predicting language will achieve lower loss if they can simulate this machinery."

Planning capabilities emerge from **pretraining data** rather than from RL reward signals.

## The Key Distinction

- **RL** changes weights to improve expected performance across problems. It modifies the policy.
- **Search** leaves weights fixed and spends more compute at inference time for a specific problem. It explores the existing policy.

Even when RL is used (R1, o1 training), it is used to improve the model's ability to **search at test time**. RL is in service of search. The "reasoning" happens at inference, not during training.

---

# IX. KEY VOICES AND THEIR POSITIONS

## "RL is the cherry on the cake" camp

**Andrej Karpathy** — In his 2026 "microgpt" post (https://karpathy.github.io/2026/02/12/microgpt/): "fundamentally, the model is still training on documents" even during RL. The widely attributed "cherry on the cake" phrase captures his consistent view.

**Ilya Sutskever** — Framed RLHF as a process where "the human teachers do 1% of the work and the AI does 99%," seeing it as a data-generation mechanism for pretraining-style learning rather than classical RL. Co-authored "Let's Verify Step by Step" (https://arxiv.org/abs/2305.20050) showing process supervision improves reasoning — RL-adjacent but within the pretraining paradigm.

**Sam Altman / OpenAI** — Strategic pivot from RL (OpenAI Five, robotics) to RL-enhanced LLMs. RL is now a tool for improving reasoning within the LLM paradigm, not a standalone approach. Leopold Aschenbrenner noted RLHF is "not merely a content filter but a 100x efficiency multiplier."

## "RL is the master framework" camp

**Rich Sutton** — The Alberta Plan (2022, https://arxiv.org/abs/2208.11173) laid out a vision for continual-learning, agent-centric RL. Sees LLMs as impressive but incomplete: they lack the agent-environment loop, temporal grounding, and goal-directed behavior. He's not conceding.

**David Silver** — "Reward is Enough" (2021). Pure RL (self-play with no human data) produces superhuman capability. LLMs are a useful component but the RL framing is the correct theoretical foundation for general intelligence.

**Demis Hassabis / DeepMind** — AlphaProof (2024, https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) pairs "a pre-trained language model with the AlphaZero reinforcement learning algorithm" for IMO silver medal. RL remains essential but within foundation models.

## "It's converging" camp

**Pieter Abbeel** — Foundation models provide perception/world-knowledge backbone; RL provides decision-making and action. Co-authored "Foundation Models for Decision Making" (https://arxiv.org/abs/2303.04129). His Covariant AI builds "foundation models for robotics."

**Sergey Levine** — "Understanding the World Through Action" thesis: passive observation (pretraining) is insufficient for understanding causality; active interaction (RL) is necessary. But his offline RL work (https://arxiv.org/abs/2005.01643) bridges the gap: training RL from previously collected data (like pretraining).

**Noam Brown** — RL's deepest contribution is not policy gradient algorithms but the **search and planning** framework, now absorbed into LLM reasoning.

## The alignment perspective

**Janus — "Simulators" (2022)**
https://www.lesswrong.com/posts/vJFdjigzmcXMhNTsx/simulators

Pretraining creates **simulators** (representing many possible behaviors). RLHF collapses these into goal-directed **agents**, introducing new alignment risks. An important conceptual distinction.

**Paul Christiano** — Invented RLHF for alignment, but subsequent research revealed it produces sycophancy and can be gamed. Led to alternatives like Constitutional AI.

## Cross-cutting insight

Nobody says RL is dead. The debate is about RL's **role**: is it the main framework (Silver, Sutton, Hassabis) or a refinement technique (Karpathy, Sutskever, Altman)?

---

# X. PHILOSOPHICAL AND CONCEPTUAL ANGLES

## Empiricism vs. Rationalism

**Norvig vs. Chomsky** — The empiricism-vs-rationalism debate in AI. LLMs vindicate Norvig's empiricism: massive data absorption outperforms hand-engineered symbolic rules.

**Aaronson — "The False Promise of Chomskyism" (March 2023)**
https://scottaaronson.blog/?p=7094

Compares Chomsky's dismissal of ChatGPT to "Jesuit astronomers declining to look through Galileo's telescope."

**Norvig & Aguera y Arcas — "AGI is Already Here" (October 2023)**
https://www.noemamag.com/artificial-general-intelligence-is-already-here/

Norvig himself co-authors a piece arguing current LLMs constitute AGI. All qualifying capabilities emerge from pretraining on broad data rather than from RL or hand-engineering.

## Compression as Intelligence

**Deletang et al. — "Language Modeling Is Compression" (September 2023)**
https://arxiv.org/abs/2309.10668

Formally proved that "predictive models can be transformed into lossless compressors and vice versa." Chinchilla 70B compresses ImageNet patches to 43.4% and speech to 16.4%, **outperforming specialized compressors** like PNG and FLAC.

Pretraining = compression of world knowledge. Compression = intelligence (per Hutter). RL does not compress; it optimizes reward.

**Ted Chiang — "ChatGPT Is a Blurry JPEG of the Web" (February 2023, New Yorker)**

LLMs as lossy compression of training data. The value comes from what they compressed during pretraining, not from post-hoc RL refinement.

## Brooks' Irony

**Brooks — "Intelligence Without Representation" (1991)**
https://people.csail.mit.edu/brooks/papers/representation.pdf

Brooks argued intelligence does **not** require internal representations. LLMs won by doing the exact opposite — building the most massive internal representations of world knowledge ever created. Pretraining is the ultimate vindication of representationalism over Brooks' approach.

## The Stochastic Parrots Debate

**Bender & Gebru — "On the Dangers of Stochastic Parrots" (ACM FAccT 2021)**
https://dl.acm.org/doi/10.1145/3442188.3445922

Coined "stochastic parrots" — systems that "haphazardly stitch together sequences of linguistic forms" without understanding. The strongest objection to the pretraining thesis.

**Counter-evidence:**
- Othello-GPT builds causal world models from sequences alone (https://arxiv.org/abs/2210.13382)
- Gurnee & Tegmark show spatial/temporal representations emerge (https://arxiv.org/abs/2310.02207)
- Wang & Zhou show reasoning paths exist latently in token distributions (https://arxiv.org/abs/2402.10200)
- These suggest something deeper than "stitching together" is happening

## Chollet's Challenge

**Chollet — "On the Measure of Intelligence" (November 2019)**
https://arxiv.org/abs/1911.01547

Intelligence is "skill-acquisition efficiency," not task performance. LLMs that absorb trillions of tokens may not be truly intelligent — they may simply have massive priors. The ARC benchmark tests generalization with minimal prior knowledge.

**But:** o3 scored 75.7% on ARC-AGI (https://arcprize.org/blog/oai-o3-pub-breakthrough), which Chollet describes as "deep learning-guided program search." He acknowledges this addresses the core limitation of pure pretraining. The future may require **both** pretrained knowledge and search.

## Marcus' Critique

**Gary Marcus — "The Next Decade in AI" (February 2020)**
https://arxiv.org/abs/2002.06177

Advocates for "hybrid, knowledge-driven, reasoning-based" AI. LLMs lack systematic compositionality, causal reasoning, and robust generalization. Accepts knowledge is necessary but challenges whether pretraining is the right way to absorb it.

## A Philosophical Framing

LLMs are "more Kantian than Lockean — they have synthetic a priori knowledge baked in through training." They are not tabula rasa learners (they start with massive priors from pretraining). The "inverted bitter lesson" maps onto epistemology: intelligence comes from absorbing experience (empiricism), but the absorption must happen before you try to optimize (you need priors before you can explore efficiently).

---

# XI. THE INVERTED BITTER LESSON — THE THESIS

## What the Bitter Lesson Actually Says

Sutton (2019): General methods that leverage computation beat methods that leverage human knowledge. The two methods that scale are **search** and **learning**.

## What the LLM Era Revealed

The "general method" that won was not RL from scratch. It was **pretraining on the world's knowledge**. Specifically:

1. **Tabula rasa RL hit a wall.** Despite massive compute, RL from scratch works only in closed game environments. It took 7 years to solve one 1984 Atari game's exploration problem.

2. **LLM pretraining succeeded where RL failed.** GPT-3/4 achieved general intelligence by learning about the world through next-token prediction — not reward signal.

3. **RL + pretraining >> RL alone.** DeepSeek-R1, o1, Kimi k1.5 show RL applied *on top of* pretrained LLMs produces capabilities neither alone could achieve.

4. **LLMs serve as the world models RL always needed.** Voyager, Eureka, RAP, RT-2 provide world knowledge that RL was trying to learn from scratch.

5. **Even "RL for reasoning" doesn't teach new capabilities.** Yue et al. (2025, NeurIPS Oral) show RL sharpens the sampling distribution but doesn't expand the knowledge boundary. The reasoning was always in the base model.

6. **The RLHF simplification trajectory** (PPO -> REINFORCE -> DPO -> maybe just supervised learning) reveals that the problem was never really an RL problem.

7. **When RL ideas return, they return as inference-time search**, not training-time policy optimization. The pretrained model is the world model; search explores it.

## The Inverted Bitter Lesson

Sutton's bitter lesson was right about the mechanism but wrong about the implication for RL.

The lesson for RL is not "throw more compute at reward maximization."

It is: **learn about the world first, then optimize.**

Or, in the original formulation: **try avoiding learning about the world (with a reward) and you'll get nowhere.**

## Who Has Come Closest to Saying This?

- **Yann LeCun** (2022): Explicitly against RL as primary mechanism; world models through self-supervised learning first. Closest to the thesis but frames it as "RL bad, world models good" rather than as an ironic lesson *for* RL.
- **Eric Jang** (2021): RL is a terrible data absorber; scaled supervised learning is the path forward. Directly anticipates the inverted bitter lesson.
- **James Betker** (2023): The dataset (world knowledge) is what matters, not the training mechanism.
- **Karpathy**: RL is the cherry on the cake. Descriptive but not framed as a lesson for RL.
- **Gwern** (2020): Scaling simple pretraining wins. Doesn't frame it as anti-RL.

**What's missing:** Nobody has cleanly articulated this as an **inverted bitter lesson** — that RL's own bitter lesson is that avoiding learning about the world (trying to derive everything from sparse reward) was the fundamental mistake, and that pretraining is effectively a better solution to the exploration problem than anything RL ever produced. The RL people don't want to admit it, and the LLM people don't care enough about RL to rub it in formally. It's an orphan insight.

---

# XII. COUNTERARGUMENTS AND NUANCES

## "RL isn't dead, it's absorbed"

Nobody says RL is dead. RLHF, process reward models, inference-time search, and reasoning-via-RL show RL ideas infusing the LLM pipeline. The question is whether RL is the **framework** or the **seasoning**.

## AlphaZero / AlphaProof: Tabula rasa worked somewhere

AlphaZero (https://arxiv.org/abs/1712.01815) achieved superhuman chess/Go/shogi from pure self-play. AlphaProof (2024) combined AlphaZero RL with Gemini for IMO silver medal. These are genuine RL wins — but in domains with:
- Perfect information
- Known rules / cheap simulation
- Well-defined reward
- Deterministic transitions

The inverted bitter lesson applies to the **open world** — where the rules are unknown, simulation is expensive, reward is ambiguous, and exploration is genuinely hard.

## Embodiment and robotics

LeCun argues text pretraining alone is insufficient — genuine understanding requires grounded, sensorimotor experience. RT-2 shows pretrained VLMs can control robots, but fundamental challenges remain. RL may still be essential for embodied intelligence.

## Chollet's ARC challenge

o3's ARC-AGI score (75.7%) suggests the future needs **both** pretrained knowledge and search. Pure pretraining may plateau on novel reasoning; search/RL at inference time may be the complement. The thesis may need refinement: "pretraining first, then search" rather than "pretraining only."

## The data wall

Villalobos et al. (2022/2024, https://arxiv.org/abs/2211.04325) estimate quality public text exhausted between 2026-2032. If pretraining hits a data wall, RL-based self-improvement (DeepSeek-R1 style) may become the primary path forward — potentially vindicating Sutton after all.

## Emergence skepticism

Schaeffer et al. (2023, https://arxiv.org/abs/2304.15004) argue emergent abilities are metric artifacts. If true, pretraining improvements are smooth/gradual rather than phase-transition-like — but this doesn't undermine the thesis, it just says the wins are continuous rather than sudden.

---

# XIII. SOURCE INDEX

## Key Papers (by theme)

### The Bitter Lesson
- Sutton, "The Bitter Lesson" (2019) — http://www.incompleteideas.net/IncIdeas/BitterLesson.html
- Brooks, "A Better Lesson" (2019) — https://rodneybrooks.com/a-better-lesson/
- Gwern, "The Scaling Hypothesis" (2020) — https://gwern.net/scaling-hypothesis
- Betker, "The 'it' in AI Models is the Dataset" (2023) — https://nonint.com/2023/06/10/the-it-in-ai-models-is-the-dataset/
- Jang, "Just Ask for Generalization" (2021) — https://evjang.com/2021/10/23/generalization.html

### RL's Greatest Hits
- Mnih et al., DQN (2013) — https://arxiv.org/abs/1312.5602
- Silver et al., AlphaZero (2017) — https://arxiv.org/abs/1712.01815
- Berner et al., OpenAI Five (2019) — https://arxiv.org/abs/1912.06680
- Irpan, "Deep RL Doesn't Work Yet" (2018) — https://www.alexirpan.com/2018/02/14/rl-hard.html
- Karpathy, "Pong from Pixels" (2016) — https://karpathy.github.io/2016/05/31/rl/
- Henderson et al., reproducibility crisis (2017) — https://arxiv.org/abs/1709.06560
- Agarwal et al., statistical precipice (2021) — https://arxiv.org/abs/2108.13264

### Exploration
- Pathak et al., Curiosity/ICM (2017) — https://arxiv.org/abs/1705.05363
- Bellemare et al., Pseudo-counts (2016) — https://arxiv.org/abs/1606.01868
- Burda et al., RND (2018) — https://arxiv.org/abs/1810.12894
- Ecoffet et al., Go-Explore (2021, Nature) — https://arxiv.org/abs/2004.12919
- Badia et al., Agent57 (2020) — https://arxiv.org/abs/2003.13350
- Weng, Exploration Strategies survey (2020) — https://lilianweng.github.io/posts/2020-06-07-exploration-drl/

### RLHF Simplification
- Ouyang et al., InstructGPT (2022) — https://arxiv.org/abs/2203.02155
- Williams, REINFORCE (1992) — https://link.springer.com/article/10.1007/BF00992696
- Ahmadian et al., "Back to Basics" (2024) — https://arxiv.org/abs/2402.14740
- Li et al., ReMax (2023) — https://arxiv.org/abs/2310.10505
- Rafailov et al., DPO (2023) — https://arxiv.org/abs/2305.18290
- DeepSeek, GRPO (2024) — https://arxiv.org/abs/2402.03300
- DeepSeek, R1 (2025) — https://arxiv.org/abs/2501.12948
- Hu et al., REINFORCE++ (2025) — https://arxiv.org/abs/2501.03262
- Yue et al., "Does RL Incentivize Reasoning?" (2025) — https://arxiv.org/abs/2504.13837
- Yeo et al., "Demystifying Long CoT" (2025) — https://arxiv.org/abs/2502.03373

### Pretraining as World Model
- Gurnee & Tegmark, space/time representations (2023) — https://arxiv.org/abs/2310.02207
- Li et al., Othello-GPT (2022) — https://arxiv.org/abs/2210.13382
- Baker et al., VPT (2022) — https://arxiv.org/abs/2206.11795
- Ma et al., Eureka (2023) — https://arxiv.org/abs/2310.12931
- LeCun, "Path Towards Autonomous Machine Intelligence" (2022) — https://openreview.net/forum?id=BZ5a1r-kVsf
- Bommasani et al., Foundation Models (2021) — https://arxiv.org/abs/2108.07258

### Scaling Laws
- Kaplan et al. (2020) — https://arxiv.org/abs/2001.08361
- Hoffmann et al., Chinchilla (2022) — https://arxiv.org/abs/2203.15556
- Hooker, "The Hardware Lottery" (2020) — https://arxiv.org/abs/2009.06489
- Halevy, Norvig, Pereira, "Unreasonable Effectiveness of Data" (2009) — https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/35179.pdf
- Aschenbrenner, "Situational Awareness" (2024) — https://situational-awareness.ai/

### Inference-Time Compute
- Wei et al., Chain of Thought (2022) — https://arxiv.org/abs/2201.11903
- Wang et al., Self-Consistency (2022) — https://arxiv.org/abs/2203.11171
- Yao et al., Tree of Thoughts (2023) — https://arxiv.org/abs/2305.10601
- Brown et al., "Large Language Monkeys" (2024) — https://arxiv.org/abs/2407.21787
- Snell et al., Test-Time Compute Scaling (2024) — https://arxiv.org/abs/2408.03314
- Lightman et al., Process Reward Models (2023) — https://arxiv.org/abs/2305.20050
- Hao et al., RAP/MCTS for LLMs (2023) — https://arxiv.org/abs/2305.14992
- Guan et al., rStar-Math (2025) — https://arxiv.org/abs/2501.04519
- Wang & Zhou, "CoT Without Prompting" (2024) — https://arxiv.org/abs/2402.10200

### Reward is Enough + Critiques
- Silver et al., "Reward is Enough" (2021) — https://www.sciencedirect.com/science/article/pii/S0004370221000862
- Vamplew et al., "Scalar Reward is Not Enough" (2021) — https://arxiv.org/abs/2112.15422
- Skalse et al., impossibility result (2022) — https://arxiv.org/abs/2209.13085
- Gao et al., overoptimization scaling laws (2022) — https://arxiv.org/abs/2210.10760
- Pan et al., reward misspecification (2022) — https://arxiv.org/abs/2201.03544
- Denison et al., sycophancy to subterfuge (2024) — https://arxiv.org/abs/2406.10162
- Casper et al., RLHF limitations (2023) — https://arxiv.org/abs/2307.15217
- Hubinger et al., mesa-optimization (2019) — https://arxiv.org/abs/1906.01820
- Shah et al., goal misgeneralization (2022) — https://arxiv.org/abs/2210.01790

### Deep Learning Eating Everything
- Karpathy, "Software 2.0" (2017) — https://karpathy.medium.com/software-2-0-a64152b37c35
- AlexNet (2012) — https://papers.nips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html
- BERT (2018) — https://arxiv.org/abs/1810.04805
- GPT-3 (2020) — https://arxiv.org/abs/2005.14165
- Whisper (2022) — https://arxiv.org/abs/2212.04356
- AlphaFold — https://deepmind.google/blog/alphafold-a-solution-to-a-50-year-old-grand-challenge-in-biology
- RT-2 (2023) — https://arxiv.org/abs/2307.15818
- Ruder, "NLP's ImageNet Moment" (2018) — https://ruder.io/nlp-imagenet/
- Chen et al., Decision Transformer (2021) — https://arxiv.org/abs/2106.01345
- Wang et al., Voyager (2023) — https://arxiv.org/abs/2305.16291

### Philosophy
- Norvig, "On Chomsky" (2011) — https://norvig.com/chomsky.html
- Deletang et al., "Language Modeling Is Compression" (2023) — https://arxiv.org/abs/2309.10668
- Chollet, "On the Measure of Intelligence" (2019) — https://arxiv.org/abs/1911.01547
- Bender & Gebru, "Stochastic Parrots" (2021) — https://dl.acm.org/doi/10.1145/3442188.3445922
- Marcus, "The Next Decade in AI" (2020) — https://arxiv.org/abs/2002.06177
- Brooks, "Intelligence Without Representation" (1991) — https://people.csail.mit.edu/brooks/papers/representation.pdf
- Aaronson, "False Promise of Chomskyism" (2023) — https://scottaaronson.blog/?p=7094

### State of AI Reports
- Benaich et al., State of AI Report — https://www.stateof.ai/
- Stanford HAI AI Index — https://hai.stanford.edu/ai-index
- Epoch AI Trends — https://epoch.ai/trends