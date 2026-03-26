# Literature Survey: Parallax -- Scaling Performance with Test-Time Compute

Generated with Claude Code on 2026-03-24.
## 1. Test-Time Compute Scaling: Foundations

### 1.1 Compute-Optimal Inference

**Snell et al. (2024). "Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters."** ICLR 2025 Oral. [arXiv:2408.03314](https://arxiv.org/abs/2408.03314).
- Foundational paper showing that adaptive allocation of test-time compute can outperform scaling model parameters. A smaller model with compute-optimal test-time scaling can outperform a 14x larger model in FLOPs-matched comparisons. Studies two mechanisms: search-based (with process reward models) and distribution-based (updating response distributions). Effectiveness varies critically by prompt difficulty, motivating adaptive compute allocation.
- **Benchmarks**: MATH (500 problems from test set). Compute-optimal strategy achieves 4x efficiency over baseline best-of-N. On easier problems, iterative revision yields 27.8% accuracy gains; parallel sampling shows only 5.4%. On complex tasks, adaptive search with dense verifiers yields 19.1% improvement. Tested on PaLM 2 models.
- **Relevance to Parallax**: Directly validates our premise. Parallax's planner performs adaptive compute allocation (D=1,2,3) based on query complexity, aligned with their finding that compute-optimal strategies must be difficulty-aware.

**Zhang et al. (2025). "What, How, Where, and How Well? A Survey on Test-Time Scaling in Large Language Models."** [arXiv:2503.24235](https://arxiv.org/abs/2503.24235). [Project page](https://testtimescaling.github.io/).
- Comprehensive 2025 survey organizing TTC research across four dimensions: What to scale (parallel vs sequential vs hybrid vs internal), How to scale (stimulation, verification, search, aggregation), Where to scale (reasoning vs general-purpose), and How Well (performance, efficiency, controllability, scalability). Covers 30+ methods.
- **Relevance to Parallax**: Positions Parallax within the parallel scaling + aggregation quadrant. No surveyed method combines structured diversity with rank aggregation as Parallax does.

### 1.2 Sequential Scaling (Chain-of-Thought Family)

**Wei et al. (2022). "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models."** NeurIPS 2022. [arXiv:2201.11903](https://arxiv.org/abs/2201.11903).
- Seminal work showing that prompting models to generate intermediate reasoning steps dramatically improves performance on complex reasoning tasks. Established that emergent reasoning can be elicited through few-shot prompting.
- **Benchmarks**: GSM8K (zero-shot ~15% -> CoT ~40%), plus MultiArith, ASDiv, AQuA, SVAMP, StrategyQA, and others.

**Madaan et al. (2023). "Self-Refine: Iterative Refinement with Self-Feedback."** NeurIPS 2023. [arXiv:2303.17651](https://arxiv.org/abs/2303.17651). [Project page](https://selfrefine.info/).
- LLM generates output, provides feedback on its own output, then refines. No additional training required. Evaluated on 7 tasks: dialogue, code optimization, sentiment reversal, acronym generation, constrained generation, math reasoning, story generation.
- **Benchmarks**: ~20% absolute improvement on average across tasks (GPT-3.5/GPT-4). 5%-40% range depending on task. Typically 2-3 refinement iterations.
- **Compute**: 2-6 LLM calls (generate + feedback + refine per iteration). Sequential — latency scales linearly with iterations.
- **Relevance to Parallax**: Primary sequential refinement baseline. Self-Refine is sequential (latency grows); Parallax is parallel (constant latency). Both are training-free.

**Yao et al. (2023). "Tree of Thoughts: Deliberate Problem Solving with Large Language Models."** NeurIPS 2023. [arXiv:2305.10601](https://arxiv.org/abs/2305.10601).
- Explores multiple reasoning paths in a tree structure with BFS/DFS search and self-evaluation.
- **Benchmarks**: Game of 24: 4% (CoT) -> 74% (ToT) with GPT-4. Also tested on Creative Writing and Mini Crosswords. 10-100+ LLM calls depending on tree depth/breadth.
- **Relevance to Parallax**: ToT explores the *reasoning* space sequentially; Parallax explores the *behavioral response* space in parallel. Complementary approaches. ToT has high latency due to sequential search.

**Besta et al. (2023). "Graph of Thoughts: Solving Elaborate Problems with Large Language Models."** AAAI 2024. [arXiv:2308.09687](https://arxiv.org/abs/2308.09687).
- Generalizes ToT to arbitrary graph structures, allowing thought aggregation, refinement, and looping. More flexible than tree-based exploration. 20-100+ LLM calls.

### 1.3 Parallel Scaling (Sampling + Selection)

**Wang et al. (2022). "Self-Consistency Improves Chain of Thought Reasoning in Language Models."** ICLR 2023. [arXiv:2203.11171](https://arxiv.org/abs/2203.11171).
- Samples multiple CoT reasoning paths and selects the most consistent answer via majority voting. Simple, effective, no training required.
- **Benchmarks**: GSM8K +17.9%, SVAMP +11.0%, AQuA +12.2%, StrategyQA +6.4%, ARC-challenge +3.9% over standard CoT. Typically N=5-40 samples.
- **Relevance to Parallax**: Key baseline. Self-consistency uses random sampling + majority voting; Parallax uses structured sampling + comparative ranking. Self-consistency is limited to tasks with discrete answers where majority voting works.

**Chen et al. (2023). "Universal Self-Consistency for Large Language Model Generation."** [arXiv:2311.17311](https://arxiv.org/abs/2311.17311).
- Extends self-consistency to open-ended tasks by using LLMs themselves to select the most consistent response among candidates. Matches standard self-consistency on math reasoning, matches execution-based voting on code generation without requiring execution.
- **Benchmarks**: Mathematical reasoning, code generation, long-context summarization, open-ended QA.
- **Relevance to Parallax**: Closest prior work for open-ended tasks. USC uses a single LLM selection call; Parallax uses distributed comparative ranking with statistical aggregation, which should be more robust.

**Wang et al. (2025). "Ranked Voting based Self-Consistency of Large Language Models."** ACL 2025 Findings. [ACL Anthology](https://aclanthology.org/2025.findings-acl.744/).
- Proposes generating multiple ranked answers per trial and using ranked voting (instant-runoff, Borda count, mean reciprocal rank) instead of majority voting.
- **Benchmarks**: 6 datasets — 3 multiple-choice, 3 open-ended QA. Improvements over standard majority voting across both open-source and proprietary LLMs.
- **Relevance to Parallax**: Very related — validates that ranking-based aggregation outperforms simple voting. Parallax goes further with Plackett-Luce statistical aggregation and structured diversity.

**Huang et al. (2025). "Is Best-of-N the Best of Them? Coverage, Scaling, and Optimality in Inference-Time Alignment."** [arXiv:2503.21878](https://arxiv.org/abs/2503.21878).
- Formalizes inference-time alignment, shows Best-of-N suffers from reward hacking at large N. Introduces InferenceTimePessimism which is "scaling-monotonic" (quality never degrades as compute increases). Coverage of the pre-trained policy is the critical factor.
- **Relevance to Parallax**: Directly motivates structured diversity — if the policy doesn't cover high-quality regions, more random sampling won't help. Parallax's dimension decomposition explicitly maximizes coverage.

**Chen et al. (2021). "Evaluating Large Language Models Trained on Code" (Codex).** [arXiv:2107.03374](https://arxiv.org/abs/2107.03374).
- Introduces pass@k metric showing probability of at least one correct solution scales predictably with sample count k.
- **Benchmarks**: HumanEval (164 problems). Codex 12B: pass@1=28.8%, pass@100=72.3%.

**Li et al. (2022). "Competition-Level Code Generation with AlphaCode."** Science. [arXiv:2203.07814](https://arxiv.org/abs/2203.07814).
- Extreme parallel sampling (millions of samples) with clustering and filtering. Shows pass@k improvements continue at very large k, but clustering is needed to avoid redundancy.
- **Benchmarks**: Codeforces competitions. Top 54% of participants with massive sampling + clustering.
- **Relevance to Parallax**: AlphaCode's clustering addresses the same diversity problem Parallax solves with structured dimensions, but requires post-hoc clustering rather than pre-hoc decomposition.

**Parashar et al. (2025). "Inference-Time Computations for LLM Reasoning and Planning: A Benchmark and Insights" (Sys2Bench).** [arXiv:2502.12521](https://arxiv.org/abs/2502.12521).
- Benchmark for evaluating inference-time techniques across 11 tasks in 5 categories: arithmetic, logical, common sense, algorithmic reasoning, and planning. Key finding: "no single inference-time technique consistently performs well across all reasoning and planning tasks."
- **Relevance to Parallax**: Parallax's adaptive dimensionality (D=1,2,3) may address this — different query complexities get different compute allocations. Sys2Bench could be an additional evaluation benchmark.

### 1.4 MCTS-Based Approaches

**Zhang et al. (2024). "Accessing GPT-4 Level Mathematical Olympiad Solutions via Monte Carlo Tree Self-refine with LLaMa-3 8B."** [arXiv:2406.07394](https://arxiv.org/abs/2406.07394).

- MCTS applied to math reasoning — smaller models with MCTS compete with much larger models. Treats problem-solving as sequential decision-making with LLM-based evaluation. 100-1000+ LLM calls.

**Wang et al. (2025). "Every Rollout Counts: Optimal Resource Allocation for Efficient Test-Time Scaling."** [arXiv:2506.15707](https://arxiv.org/abs/2506.15707).
- Direction-Oriented Resource Allocation (DORA) decouples direction quality from candidate count. Up to 3.1% accuracy gains on MATH500 and AIME.
- **Relevance to Parallax**: DORA also recognizes the importance of diverse "directions" vs. more samples per direction, validating Parallax's orthogonal dimension approach.

**Hao et al. (2025). "RL of Thoughts: Navigating LLM Reasoning with Inference-time Reinforcement Learning."** [arXiv:2505.14140](https://arxiv.org/abs/2505.14140).
- Trains a lightweight RL navigator (<3K params) to dynamically select reasoning logic blocks during inference without modifying LLM weights. Up to 13.4% improvement. Sub-10B models perform comparably to 100B-scale.
- **Benchmarks**: AIME, MATH, GPQA. Tested on GPT, Llama, Qwen, DeepSeek.
- **Relevance to Parallax**: Different approach — RLoT selects reasoning strategies sequentially per-step; Parallax decomposes behavioral space in parallel. Could be complementary.

### 1.5 Commercial Reasoning Systems

**OpenAI o1/o3 (2024-2025).**
- Uses hidden internal chain-of-thought with beam search / MCTS-like exploration and trained verifiers. Sequential scaling — high latency.
- **Benchmarks**: AIME 2024 (o3 significantly ahead), MATH-500 97.3%, GPQA Diamond 87.7%, Codeforces 2727 Elo, ARC-AGI 25% (FrontierMath).
- **Relevance to Parallax**: o1/o3 represents the sequential scaling paradigm — powerful but latency-heavy and closed-source. Parallax offers a complementary parallel scaling approach with constant latency.

**DeepSeek R1 (2025).**
- Transparent long CoT via RL (GRPO). MoE architecture (selective parameter activation). 2.66M H800 GPU hours for training.
- **Benchmarks**: AIME 2024 79.8%, MATH-500 97.3%.
- **Relevance to Parallax**: R1 is internal/sequential scaling. Parallax could wrap R1 as a base model to add parallel exploration on top.

---

## 2. The Verification Gap and LLM-as-Judge

### 2.1 Self-Correction Limitations

**Huang et al. (2024). "Large Language Models Cannot Self-Correct Reasoning Yet."** ICLR 2024. [arXiv:2310.01798](https://arxiv.org/abs/2310.01798).
- Demonstrates that intrinsic self-correction (without external feedback) rarely improves and sometimes degrades performance. Establishes the fundamental verification gap.
- **Relevance to Parallax**: Directly motivates why "pick the best" verification fails. Parallax reframes selection as comparative ranking, a fundamentally different (easier) task.

### 2.2 Reward Models and Verifiers

**Lightman et al. (2023). "Let's Verify Step by Step."** ICLR 2024. [arXiv:2305.20050](https://arxiv.org/abs/2305.20050).
- Process reward models (PRMs) providing step-level feedback significantly outperform outcome reward models (ORMs) for best-of-N selection in math reasoning.
- **Benchmarks**: MATH test subset — PRM solves 78.2% with best-of-N selection (GPT-4 base). Trained on PRM800K human step-level labels.
- **Relevance to Parallax**: PRMs require expensive training data (800K labels) and lock you into a model family. Parallax achieves effective selection without training via comparative ranking.

**Cobbe et al. (2021). "Training Verifiers to Solve Math Word Problems."** [arXiv:2110.14168](https://arxiv.org/abs/2110.14168).
- Pioneering work on ORMs showing trained verifiers enable significant gains through best-of-N sampling. Verification can be easier than generation.
- **Benchmarks**: GSM8K. 6B verifier + best-of-100 outperforms 175B model without verifier.

**Gao et al. (2023). "Scaling Laws for Reward Model Overoptimization."** ICML 2023. [arXiv:2210.10760](https://arxiv.org/abs/2210.10760).
- Reward models degrade predictably when over-optimized against. Without diversity, optimization collapses to narrow regions exploiting reward model errors.
- **Relevance to Parallax**: Parallax avoids reward model overoptimization entirely by using comparative ranking without a learned reward signal.

**Khalifa et al. (2025). "Process Reward Models That Think" (ThinkPRM).** TMLR. [arXiv:2504.16828](https://arxiv.org/abs/2504.16828).
- Generative step-wise reward models requiring only 1% of PRM800K labels while outperforming discriminative verifiers. Latest advancement in verification.

**Shi & Jin (2025). "Heimdall: Test-Time Scaling on the Generative Verification."** [arXiv:2504.10337](https://arxiv.org/abs/2504.10337).
- Long CoT verification reaching 94.5-97.5% accuracy on competitive math. Introduces "Pessimistic Verification" for solution ranking.

### 2.3 LLM-as-a-Judge

**Zheng et al. (2023). "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena."** NeurIPS 2023. [arXiv:2306.05685](https://arxiv.org/abs/2306.05685).
- Establishes that strong LLMs can serve as effective judges with high human agreement. Introduces MT-Bench (80 multi-turn questions, 8 categories). Foundation of automated evaluation.
- **Relevance to Parallax**: Parallax uses LLM-as-judge for ranking, validated by this work. But uses comparative ranking (easier) rather than absolute scoring.

**Wang et al. (2024). "Large Language Models are not Fair Evaluators."** ACL 2024. [arXiv:2305.17926](https://arxiv.org/abs/2305.17926).
- Pairwise comparisons are more reliable than absolute scoring, but reveals position bias and systematic biases in LLM judges.
- **Relevance to Parallax**: Validates comparative approach. Parallax mitigates position bias by shuffling response order before ranking and aggregating across multiple batches.

**Gu et al. (2024). "A Survey on LLM-as-a-Judge."** [arXiv:2411.15594](https://arxiv.org/abs/2411.15594) (revised 2025).
- Comprehensive survey covering reliability enhancement, consistency improvement, bias mitigation, and diverse assessment scenarios for LLM evaluators.

### 2.4 Rank Aggregation

**Bai et al. (2022). "Constitutional AI: Harmlessness from AI Feedback."** Anthropic. [arXiv:2212.08073](https://arxiv.org/abs/2212.08073).
- Demonstrates that models make relative judgments between outputs more reliably than absolute quality assessments. Foundation for RLAIF.

**Yuan et al. (2024). "Self-Rewarding Language Models."** ICML 2024. [arXiv:2401.10020](https://arxiv.org/abs/2401.10020).
- Models generate their own rewards through LLM-as-judge, iteratively improving both generation and evaluation. Still faces verification gap challenges.

---

## 3. Diversity in LLM Generation

### 3.1 Evidence for Clustering

**Holtzman et al. (2020). "The Curious Case of Neural Text Degeneration."** ICLR 2020. [arXiv:1904.09751](https://arxiv.org/abs/1904.09751).
- Likelihood maximization produces degenerate, repetitive text. Naive sampling with varying temperature either clusters or becomes incoherent. Introduces nucleus (top-p) sampling.
- **Relevance to Parallax**: Foundational evidence that random sampling produces clustered outputs, motivating structured diversity.

**Deng, Brucks & Toubia (2026). "Examining and Addressing Barriers to Diversity in LLM-Generated Ideas."** [arXiv:2602.20408](https://arxiv.org/abs/2602.20408).
- Identifies two fundamental barriers: (1) individual-level fixation (early outputs constrain subsequent generation), and (2) collective-level knowledge aggregation (LLMs aggregate knowledge into a unified distribution rather than exhibiting the knowledge partitioning inherent to human populations). Proposes CoT to reduce fixation + "ordinary personas" as diverse sampling cues anchoring generation in distinct semantic regions. Combination exceeds human-level idea diversity.
- **Relevance to Parallax**: Directly validates Parallax's core premise. Their "personas anchoring generation in distinct regions" is conceptually identical to Parallax's behavioral dimension coordinates. Provides theoretical grounding for why structured diversity works.

### 3.2 Diversity-Promoting Methods

**Vijayakumar et al. (2018). "Diverse Beam Search: Decoding Diverse Solutions from Neural Sequence Models."** AAAI 2018. [arXiv:1610.02424](https://arxiv.org/abs/1610.02424).
- Explicitly optimizes for diversity by maintaining diverse groups of beams with diversity-augmented scoring.

**Li et al. (2023). "Contrastive Decoding: Open-ended Text Generation as Optimization."** ACL 2023. [arXiv:2210.15097](https://arxiv.org/abs/2210.15097).
- Maximizes difference between expert and amateur model log-probabilities. More diverse, human-like outputs.

### 3.3 Structured Exploration

**Zhou et al. (2024). "Self-Discover: Large Language Models Self-Compose Reasoning Structures."** Google DeepMind. [arXiv:2402.03620](https://arxiv.org/abs/2402.03620).
- LLMs self-discover task-specific reasoning structures by selecting and composing atomic reasoning modules. Explores different combinations of reasoning strategies.
- **Relevance to Parallax**: Related concept — self-composing structures vs. Parallax's planner-identified behavioral dimensions. Self-Discover focuses on reasoning structure; Parallax on response behavioral space.

**Khot et al. (2023). "Decomposed Prompting: A Modular Approach for Solving Complex Tasks."** ICLR 2023. [arXiv:2210.02406](https://arxiv.org/abs/2210.02406).
- Decomposes complex tasks into subtasks with distinct handlers. Structured exploration along functional boundaries.

---

## 4. Multi-Agent Systems

**Wang et al. (2024). "Mixture-of-Agents Enhances Large Language Model Capabilities."** [arXiv:2406.04692](https://arxiv.org/abs/2406.04692). [Blog](https://www.together.ai/blog/together-moa).
- Layered multi-agent architecture where each layer's agents receive all previous layer outputs as auxiliary information.
- **Architecture**: 3 layers, 6 proposer models per layer (WizardLM-2-8x22b, Qwen1.5-110B-Chat, Qwen1.5-72B-Chat, Llama-3-70B-Chat, Mixtral-8x22B, dbrx-instruct), Qwen1.5-110B-Chat as aggregator. MoA-Lite: 2 layers with Qwen1.5-72B-Chat aggregator.
- **Benchmarks**: AlpacaEval 2.0: 65.1% LC win rate (MoA) vs 57.5% (GPT-4o). MT-Bench: 9.25 (MoA) vs 9.19 (GPT-4o). MoA w/ GPT-4o: 65.7% AlpacaEval, 9.40 MT-Bench. MoA-Lite: 59.3% AlpacaEval, 9.18 MT-Bench.
- **Latency**: Authors note "it does come at the cost of a slower time to first token" — latency scales with number of layers.
- **Relevance to Parallax**: PRIMARY BASELINE. MoA uses sequential refinement layers (latency scales with depth); Parallax uses parallel generation + ranking (constant latency). Both use multiple LLM calls but with fundamentally different architectures.

**Li et al. (2024). "More Agents Is All You Need."** [arXiv:2402.05120](https://arxiv.org/abs/2402.05120).
- Sampling-and-voting ("Agent Forest") with multiple agents. Performance scales with agent count, with harder tasks benefiting more. "Orthogonal to existing complicated methods."
- **Benchmarks**: GSM8K ~12-24% relative improvement, MATH ~6-10%, HumanEval ~4-9%. Llama2-13B with Agent Forest approaches raw Llama2-70B (59% vs 54% on GSM8K). Ensembles up to ~40 agents.
- **Relevance to Parallax**: Shows scaling laws for naive multi-agent sampling. Parallax should show better scaling efficiency through structured diversity.

**Du et al. (2024). "Improving Factuality and Reasoning in Language Models through Multiagent Debate."** ICML 2024. [arXiv:2305.14325](https://arxiv.org/abs/2305.14325).
- Multi-agent debate where agents propose, critique, and iterate. Agents naturally take different perspectives. Reduces errors through structured disagreement. 2-4 agents, 2-3 rounds.

**Liang et al. (2024). "Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate."** EMNLP 2024. [arXiv:2305.19118](https://arxiv.org/abs/2305.19118).
- Explicitly assigns different roles/perspectives to debate agents. Structured role assignment increases diversity of explored solutions.
- **Relevance to Parallax**: Related to dimension assignment but uses debate (sequential) rather than independent parallel generation.

**Venkatraman et al. (2026). "Recursive Self-Aggregation Unlocks Deep Thinking in Large Language Models."** [arXiv:2509.26626](https://arxiv.org/abs/2509.26626). [[Recursive Self-Aggregation (RSA)]]
- Population-based iterative algorithm: maintains N candidate solutions, repeatedly samples K from the pool, asks LLM to synthesize an improved version, feeds back into the population for T iterations. No external verifier — relies on LLM's inherent ability to evaluate and recombine reasoning fragments. Evolutionary crossover-inspired.
- **Benchmarks**: ARC-AGI-2: 37.78% -> 59.31% (Gemini 3 Flash). AIME-25: Qwen3-4B achieves 73.18%. HMMT-25: 47.55%. LiveCodeBench-v6, Reasoning Gym, SuperGPQA. ~90% cost savings vs larger models.
- **Relevance to Parallax**: CRITICAL COMPETITOR. Both maintain candidate pools and use LLM-based selection without external verifiers. Key differences: (1) RSA is iterative (T rounds, latency O(T)), Parallax is single-pass (latency O(1)). (2) RSA uses random initial sampling + iterative refinement; Parallax uses structured pre-hoc dimension decomposition. (3) RSA aggregates by LLM synthesis; Parallax ranks comparatively and selects. RSA may produce higher quality at cost of latency; Parallax trades some quality ceiling for constant latency.

---

## 5. Latency Comparison

A core claim of Parallax is constant latency regardless of parallel width. Here is how methods compare:

| Method | Sequential Depth | Wall-Clock Scaling | Notes |
|--------|-----------------|-------------------|-------|
| **Zero-shot / CoT** | 1 | O(1) | Single call |
| **Self-Consistency** | 1 | O(1) | All N samples in parallel, then vote |
| **Best-of-N + Judge** | 2 | O(1) | Generate in parallel, then judge |
| **Self-Refine** | K iterations | O(K) | Each iteration depends on previous |
| **Multi-Agent Debate** | R rounds | O(R) | Each round depends on previous |
| **Tree-of-Thoughts** | depth x breadth | O(depth) | Sequential tree traversal |
| **MCTS** | many rollouts | O(rollouts) | Sequential rollout + backprop |
| **Mixture-of-Agents** | L layers | O(L) | Each layer depends on previous |
| **RSA (2026)** | T iterations | O(T) | Population refinement, T typically 3-5+ |
| **OpenAI o1/o3** | long CoT | O(tokens) | Sequential internal reasoning |
| **Parallax** | 3 (plan->gen->rank) | O(1) | Fixed 3-stage pipeline regardless of D |

Key insight: Self-Consistency and Best-of-N also have O(1) wall-clock for generation, but they lack structured diversity (random sampling) and robust selection (voting or single-shot judging). Parallax matches their latency profile while adding both structured diversity and statistical rank aggregation.

---

## 6. Recommended Baselines

### Tier 1: Must-Have (compute-matched comparisons)

| Baseline                    | Method                              | LLM Calls | Why                                 |
| --------------------------- | ----------------------------------- | --------- | ----------------------------------- |
| **Zero-shot**               | Direct single call                  | 1         | Lower bound                         |
| **CoT**                     | Chain-of-thought                    | 1         | Sequential baseline                 |
| **Self-Consistency (N=27)** | Random sampling + majority vote     | 27        | Same parallel budget as D=3         |
| **Best-of-N + random**      | Random sampling + random selection  | 27        | Ablation: shows value of ranking    |
| **Best-of-N + LLM-judge**   | Random sampling + LLM scoring       | 27 + K    | Shows value of structured diversity |
| **Mixture-of-Agents**       | Layered refinement                  | ~9-27     | Primary multi-agent competitor      |
| **RSA**                     | Population refinement, T iterations | N*T       | Closest 2026 competitor, iterative  |

### Tier 2: Strong Additions

| Baseline | Method | LLM Calls | Why |
|----------|--------|-----------|-----|
| **Universal Self-Consistency** | Random sampling + LLM consistency selection | N+1 | Open-ended task baseline |
| **More Agents + voting** | Multi-agent sampling + vote | N | Scaling law comparison |
| **Self-Refine** | Iterative self-feedback | 2-6 | Sequential refinement baseline |
| **Ranked Voting SC** | Ranked voting aggregation | N | Validates ranking > voting |

### Tier 3: Ablation Studies

| Ablation                                                             | What it tests                         |
| -------------------------------------------------------------------- | ------------------------------------- |
| Parallax without structured diversity (random sampling + PL ranking) | Value of dimension decomposition      |
| Parallax without ranking (structured sampling + random selection)    | Value of Plackett-Luce aggregation    |
| Parallax without adaptive D (fixed D=2 always)                       | Value of complexity-adaptive planning |
| Parallax with absolute scoring instead of comparative ranking        | Ranking vs scoring                    |

---

## 7. Recommended Benchmarks

### Tier 1: Must Include

| Benchmark          | Type                   | Size        | Metric                 | Why                           |
| ------------------ | ---------------------- | ----------- | ---------------------- | ----------------------------- |
| **GSM8K**          | Grade school math      | 1,319 test  | Accuracy               | Most common TTC benchmark     |
| **MATH**           | Competition math       | 5,000 test  | Accuracy               | Gold standard reasoning       |
| **HumanEval**      | Code generation        | 164         | Pass@k                 | Standard code benchmark       |
| **AlpacaEval 2.0** | Open-ended instruction | 805         | Win rate (GPT-4 judge) | Showcases diversity advantage |
| **MMLU**           | General knowledge      | 14,042 test | Accuracy               | Universal benchmark           |

### Tier 2: Strong Additions

| Benchmark         | Type                      | Size          | Metric            | Why                            |
| ----------------- | ------------------------- | ------------- | ----------------- | ------------------------------ |
| **MT-Bench**      | Multi-turn dialogue       | 80 (x2 turns) | LLM judge 1-10    | Multi-category evaluation      |
| **Arena-Hard**    | Hard real queries         | 500           | Win rate vs GPT-4 | Complex open-ended queries     |
| **BBH**           | Hard reasoning            | ~6,500        | Accuracy          | Designed for CoT benefit       |
| **LiveCodeBench** | Code (contamination-free) | Growing       | Pass@k            | Temporal contamination control |

### Tier 3: If Space Allows

| Benchmark | Type | Metric | Why |
|-----------|------|--------|-----|
| **GPQA Diamond** | Expert science QA | Accuracy | Expert-level difficulty |
| **MBPP** | Python problems | Pass@k | Complement to HumanEval |
| **ARC-Challenge** | Science reasoning | Accuracy | Science reasoning |

### Modern Benchmarks (2025-2026)

The landscape has shifted significantly. Many classic benchmarks (GSM8K, MMLU, HumanEval) are near-saturated by frontier models. Recent papers increasingly use harder, contamination-resistant benchmarks. Here are the most relevant modern benchmarks, categorized by fit for Parallax:

#### Math & Reasoning (harder successors to GSM8K/MATH)

| Benchmark     | What it tests                          | Size     | Top scores                                  | Link                                                                                          | Parallax fit                                        |
| ------------- | -------------------------------------- | -------- | ------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| **MATH-500**  | Competition math (subset)              | 500      | o3: 97.3%, R1: 97.3%                        | —                                                                                             | Moderate — near-saturated by reasoning models       |
| **AIME 2025** | AMC competition problems               | 30       | Top models 70-80%+                          | [PDF](https://intuitionlabs.ai/pdfs/aime-2025-benchmark-an-analysis-of-ai-math-reasoning.pdf) | Good — hard enough that diversity helps             |
| **MMLU-Pro**  | Harder MMLU with 10 options            | ~12K     | GPT-4o ~73%                                 | [Explainer](https://intuitionlabs.ai/articles/mmlu-pro-ai-benchmark-explained)                | Good — replaces saturated MMLU                      |
| **SuperGPQA** | Graduate-level, 285 disciplines        | Large    | R1: 61.8%                                   | [arXiv:2502.14739](https://arxiv.org/abs/2502.14739)                                          | Good — broad, unsaturated                           |
| **ARC-AGI-2** | Abstract reasoning, pattern completion | 360 eval | Pure LLMs: ~0%, best systems single-digit % | [arcprize.org](https://arcprize.org/arc-agi/2/)                                               | Unclear — may need fundamentally different approach |

#### Knowledge & Factuality

| Benchmark                      | What it tests                                | Size     | Top scores                        | Link                                                 | Parallax fit                                   |
| ------------------------------ | -------------------------------------------- | -------- | --------------------------------- | ---------------------------------------------------- | ---------------------------------------------- |
| **SimpleQA**                   | Short-form factuality ("know what you know") | ~4K      | Adversarial vs GPT-4              | [arXiv:2411.04368](https://arxiv.org/abs/2411.04368) | Low — factual recall, less diversity benefit   |
| **GPQA Diamond**               | PhD-level science (bio, chem, physics)       | 198      | o3: 87.7%                         | —                                                    | Good — hard reasoning with multiple approaches |
| **Humanity's Last Exam (HLE)** | Hardest questions across 100+ subjects       | 2,500    | Gemini 3 Pro: 38.3%, GPT-5: 25.3% | [lastexam.ai](https://lastexam.ai/)                  | Good — very unsaturated, diverse domains       |
| **FrontierMath**               | Research-level mathematics                   | Hundreds | o3: 25%                           | —                                                    | Good — extremely hard, TTC-designed            |
|                                |                                              |          |                                   |                                                      |                                                |

#### Code & Software Engineering

| Benchmark              | What it tests                           | Size    | Top scores                                    | Link                                                                  | Parallax fit                                        |
| ---------------------- | --------------------------------------- | ------- | --------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------- |
| **SWE-bench Verified** | Real GitHub issues, unit-test validated | 500     | Claude 4.5 Opus: 76.8%, Gemini 3 Flash: 75.8% | [swebench.com](https://www.swebench.com/)                             | High — real-world coding, multiple valid approaches |
| **SWE-bench Pro**      | Harder subset of SWE-bench              | ~?      | —                                             | [Scale Labs](https://labs.scale.com/leaderboard/swe_bench_pro_public) | High — same reasoning                               |
| **LiveCodeBench**      | Contemporary code, contamination-free   | Growing | —                                             | [livecodebench.github.io](https://livecodebench.github.io/)           | High — clean evaluation                             |

#### Agentic & Real-World

| Benchmark              | What it tests                                                        | Size  | Top scores                  | Link                                                       | Parallax fit                                             |
| ---------------------- | -------------------------------------------------------------------- | ----- | --------------------------- | ---------------------------------------------------------- | -------------------------------------------------------- |
| **Terminal-Bench 2.0** | Terminal tasks: kernel builds, git servers, ML training, crypto, SSL | 89    | ForgeCode (Opus 4.6): 81.8% | [tbench.ai](https://www.tbench.ai/)                        | Moderate — agentic, multi-step (Parallax is single-turn) |
| **BrowseComp**         | Web browsing agent tasks                                             | —     | —                           | [OpenAI](https://openai.com/index/browsecomp/)             | Low — agent benchmark, not single-response               |
| **Arena-Hard**         | Hard real user queries from Chatbot Arena                            | 500   | —                           | [lmsys.org](https://lmsys.org/blog/2024-04-19-arena-hard/) | High — open-ended, diversity matters                     |
| **WildBench**          | Real-world user queries                                              | 1,024 | —                           | —                                                          | High — diverse, realistic                                |

#### What 2025-2026 Papers Actually Use

Based on the TTC survey (Zhang et al. 2025) and the Awesome Inference-Time Scaling list, the most commonly used benchmarks in recent TTC papers are:

| Benchmark | Frequency in TTC papers | Notes |
|-----------|------------------------|-------|
| **MATH / MATH-500** | Very high | Standard for math reasoning TTC |
| **GSM8K** | Very high | Still used despite near-saturation for comparability |
| **AIME 2024/2025** | High | Replacing MATH for harder eval |
| **HumanEval / MBPP** | High | Code generation standard |
| **LiveCodeBench** | Rising | Contamination-free code |
| **MMLU-Pro** | Rising | Replacing saturated MMLU |
| **AlpacaEval 2.0** | Moderate | Open-ended instruction following |
| **GPQA Diamond** | Moderate | Expert-level science |
| **MT-Bench / Arena-Hard** | Moderate | Open-ended with LLM judge |
| **ARC-AGI-2** | Low but growing | Novel reasoning, explicitly TTC-relevant |

#### Recommended Modern Benchmark Suite for Parallax

Given saturation of classic benchmarks and Parallax's strengths, I'd recommend:

**Core suite (must-have):**
1. **MATH-500** — comparability with o1/o3/R1, standard TTC benchmark
2. **AIME 2025** — hard math, unsaturated
3. **MMLU-Pro** — replaces MMLU, harder, 10-choice
4. **LiveCodeBench** — contamination-free code
5. **AlpacaEval 2.0** — open-ended (Parallax's sweet spot)
6. **Arena-Hard** — hard open-ended (Parallax's sweet spot)

**Strong additions:**
7. **GPQA Diamond** — expert science reasoning
8. **HLE** — frontier difficulty, very unsaturated
9. **SWE-bench Verified** — real-world coding (if Parallax can be applied to multi-file tasks)
10. **SuperGPQA** — broad graduate-level knowledge

**Include for comparability (even if near-saturated):**
11. **GSM8K** — still expected by reviewers
12. **HumanEval** — pass@k comparability

### Benchmark Numbers from Key Competitors (verified)

| Method | GSM8K | MATH | HumanEval | AlpacaEval 2.0 | MT-Bench |
|--------|-------|------|-----------|----------------|----------|
| **CoT (GPT-4)** | ~95% | ~52% | — | — | — |
| **Self-Consistency** | +17.9% over CoT | — | — | — | — |
| **Best-of-N + PRM** (Lightman) | — | 78.2% (GPT-4 base) | — | — | — |
| **Best-of-100 + ORM** (Cobbe) | 6B beats 175B | — | — | — | — |
| **Codex pass@100** | — | — | 72.3% (12B) | — | — |
| **More Agents (Llama2-13B, ~40)** | ~59% | +6-10% rel | +4-9% rel | — | — |
| **MoA (open-source)** | — | — | — | 65.1% | 9.25 |
| **MoA-Lite** | — | — | — | 59.3% | 9.18 |
| **MoA w/ GPT-4o** | — | — | — | 65.7% | 9.40 |
| **GPT-4o** | — | — | — | 57.5% | 9.19 |
| **RSA (Qwen3-4B)** | — | — | — | — | — |
| **Self-Refine (GPT-4)** | — | — | — | — | — |
| **ToT (GPT-4)** | — | — | — | — | — |
| **o3** | — | 97.3% (MATH-500) | — | — | — |
| **DeepSeek R1** | — | 97.3% (MATH-500) | — | — | — |

**RSA additional benchmarks** (Venkatraman et al. 2026): ARC-AGI-2: 59.31% (Gemini 3 Flash), AIME-25: 73.18% (Qwen3-4B), HMMT-25: 47.55%, LiveCodeBench-v6 and SuperGPQA also tested.

*Note: Many methods were only evaluated on subsets of these benchmarks. Cells left blank where the original paper did not report results on that benchmark. "rel" = relative improvement.*

### Where Parallax Should Shine Most

1. **Open-ended tasks** (AlpacaEval, MT-Bench, Arena-Hard) — structured behavioral diversity produces meaningfully different candidates; no single "correct" answer means diversity = quality
2. **Complex reasoning** (MATH, BBH, GPQA) — multiple valid solution approaches benefit from structured exploration
3. **Code generation** (HumanEval, LiveCodeBench) — different coding paradigms/styles naturally map to behavioral dimensions

### Where Gains May Be More Modest

1. **Simple factual recall** (easy MMLU questions) — limited solution space, diversity adds less
2. **Highly constrained tasks** — when there's essentially one valid response format

---

## 8. Key Papers by Relevance to Parallax

### Must-Read in Full Detail (7 papers)

Read these cover-to-cover before writing. These are papers where you need to understand the exact algorithm, evaluation methodology, and results — not just the abstract.

1. + **Venkatraman et al. 2026 — RSA** ([arXiv](https://arxiv.org/abs/2509.26626)) [[Recursive Self-Aggregation (RSA)]]
   Closest competitor. Population-based, no verifier, LLM-as-aggregator. Reviewers WILL ask "how is this different from RSA?" Need to know exact algorithm, iteration count, population dynamics, and where they plateau — because Parallax's pitch is same quality ballpark at O(1) latency.

2. **Snell et al. 2024 — Scaling TTC Optimally** ([arXiv](https://arxiv.org/abs/2408.03314)) [[Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters]]
   THE foundational paper. ICLR 2025 oral. Establishes compute-optimal TTC. Need to understand difficulty-adaptive allocation, search-based vs distribution-based scaling, and MATH evaluation methodology.

3. **Wang et al. 2024 — Mixture-of-Agents** ([arXiv](https://arxiv.org/abs/2406.04692))
   Primary multi-agent baseline. Need to understand exactly how layered refinement works, latency profile, and why 65.1% AlpacaEval is the number to beat. Also their "collaborativeness" finding.
	- PD: Perhaps this is more important predecessor to RSA, and a deep dive is not necessary.

5. **Huang et al. 2024 — LLMs Cannot Self-Correct** ([arXiv](https://arxiv.org/abs/2310.01798))
   Core motivation for the selection mechanism. Need to cite specific findings precisely and show how comparative ranking sidesteps the verification gap.
	-  PD: pretty much as it says on the tin, can skip deep dive

6. **Deng, Brucks & Toubia 2026 — Diversity Barriers** ([arXiv](https://arxiv.org/abs/2602.20408)) [[Examining and Addressing Barriers to Diversity in LLM-Generated Ideas]]
   Theoretical grounding for structured diversity. Identifies fixation + knowledge aggregation as barriers. "Personas anchoring in distinct semantic regions" IS the behavioral dimension coordinates concept. Gives scientific justification for the planner.
	- PD: seems pretty interesting and is quite recent, so going to read.

7. **Huang et al. 2025 — Is Best-of-N the Best?** ([arXiv](https://arxiv.org/abs/2503.21878)) [[Is Best-of-N the Best of Them]]
   Formalizes why Best-of-N fails at scale (reward hacking, coverage). Need to engage with InferenceTimePessimism and explain how Parallax achieves scaling-monotonicity differently.
	- Some theoretical work in the sea of empirical claims, will read.

8. **Wang et al. 2025 — Ranked Voting SC** ([ACL](https://aclanthology.org/2025.findings-acl.744/))
   Most directly validates the aggregation approach. Shows ranking > voting with Borda, instant-runoff, MRR. Need to understand how Plackett-Luce compares to and improves upon these.

### Read Abstract + Results, Skim Method

- Wang et al. 2022 — self-consistency ([arXiv](https://arxiv.org/abs/2203.11171)) — baseline, method is simple
- Lightman et al. 2023 — process reward models ([arXiv](https://arxiv.org/abs/2305.20050)) — argue training-free beats this
- Zheng et al. 2023 — LLM-as-judge ([arXiv](https://arxiv.org/abs/2306.05685)) — understand position bias and mitigations

### Validate Our Design Choices
- Wang et al. 2024 (ACL) — comparative > absolute evaluation ([arXiv](https://arxiv.org/abs/2305.17926))
- Holtzman et al. 2020 — naive sampling clusters ([arXiv](https://arxiv.org/abs/1904.09751))
- Li et al. 2024 — more agents helps, diminishing returns ([arXiv](https://arxiv.org/abs/2402.05120))
- Gao et al. 2023 — reward model overoptimization ([arXiv](https://arxiv.org/abs/2210.10760))

### Provide Context and Contrast
- Wei et al. 2022 — chain-of-thought ([arXiv](https://arxiv.org/abs/2201.11903))
- Yao et al. 2023 — tree of thoughts ([arXiv](https://arxiv.org/abs/2305.10601))
- Madaan et al. 2023 — Self-Refine ([arXiv](https://arxiv.org/abs/2303.17651))
- OpenAI o1/o3, DeepSeek R1 — commercial sequential scaling

### Latest 2025-2026 Work
- Zhang et al. 2025 — TTC survey ([arXiv](https://arxiv.org/abs/2503.24235))
- Khalifa et al. 2025 — ThinkPRM (generative verifiers) ([arXiv](https://arxiv.org/abs/2504.16828))
- Wang et al. 2025 — DORA (direction-oriented allocation) ([arXiv](https://arxiv.org/abs/2506.15707))
- Shi & Jin 2025 — Heimdall (pessimistic verification) ([arXiv](https://arxiv.org/abs/2504.10337))
- Chen et al. 2025 — VG-Search (variable granularity, 52% FLOP reduction) ([arXiv](https://arxiv.org/abs/2505.11730))
- Parashar et al. 2025 — Sys2Bench, TTC-specific benchmark ([arXiv](https://arxiv.org/abs/2502.12521))
- Hao et al. 2025 — RLoT, RL navigator for reasoning ([arXiv](https://arxiv.org/abs/2505.14140))

## Core literature backing Parallax's design
                      
- LLMs cannot self-correct (Huang 2024) → motivates comparative ranking over verification  
- Naive sampling clusters (Holtzman 2020, Deng 2026) → motivates structured diversity via  
behavioral dimensions                                                                      
- Ranking > voting (Wang 2025) → validates Plackett-Luce aggregation                       
- Best-of-N fails at scale via reward hacking (Huang 2025) → motivates structured coverage