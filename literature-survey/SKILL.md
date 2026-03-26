# How to Conduct a Literature Survey with AI Agents

A methodology for conducting thorough, verified literature surveys using AI coding agents with web search tools.

## Principles

1. **Start from the current year and work backwards.** If it's 2026, search for "2026" explicitly first, then 2025, then older. Agents default to training knowledge which has a cutoff — you will miss recent work unless you force recency.

2. **Every paper must have a canonical link.** An arXiv link, ACL Anthology URL, or venue proceedings page serves as proof of existence. If you can't find a link, the paper may be hallucinated. Treat unlinked citations as unverified.

3. **Extract benchmark numbers from every paper.** Don't just summarize what a paper does — record what benchmarks it used and what scores it achieved. These numbers become your targets and comparison points.

4. **Verify venues and dates.** Agents frequently get venues wrong (e.g., citing a 2023 arXiv preprint that was actually published at EMNLP 2024). Always check the actual publication venue via web search.

5. **Search for competitors, not just context.** The survey should identify what you need to beat, not just what exists.

6. **Collect full citation metadata.** Beyond just confirming a paper exists, collect DOI, journal/venue volume, pages, and publisher. You'll need these for BibTeX/references later. Search for missing metadata via DOI lookup or publisher pages.

## Phase 1: Parallel Topic Decomposition

Decompose the research landscape into 4-6 orthogonal threads. Launch parallel search agents for each. Example threads for an ML systems paper:
- Core technical area (the main problem space)
- Adjacent methods (alternative approaches to the same problem)
- Key components (sub-problems your method addresses)
- Evaluation methodology (benchmarks and baselines others use)
- Competing systems (deployed or published systems solving similar problems)

**What to ask each agent:** For each paper found, provide: title, authors, year, venue, arXiv ID, 2-3 sentence summary, benchmarks used with specific numbers, and relevance to the project.

**Known limitation:** Subagents may not have web search access and will fall back to training knowledge. This is fine for Phase 1 — treat their output as a starting bibliography to verify, not as ground truth.

## Phase 2: Web-Verified Search

Take the topics and paper names from Phase 1 and re-search using web search tools. This is where you catch:
- Papers from the current year that agents missed
- Correct venues (not just "arXiv")
- Actual arXiv IDs for canonical linking
- Papers the agents hallucinated (no search results = suspicious)

**Search strategy:**
- Search by exact paper title + "arxiv" to find the canonical page
- Search by topic + current year to find recent work
- Search for "awesome list" or "survey" in the area — these aggregate recent papers efficiently and are high-value targets. One fetch of a survey paper or awesome-list can yield 30+ relevant papers in a single call.
- Search for benchmark names + your research area keywords to find who evaluated on what

**Fallback search tool chain:** Your primary web search tool may be blocked or unavailable. Always have fallbacks ready: try `WebSearch`, MCP-provided search tools, or even `WebFetch` on known aggregator URLs. Don't stop at the first tool that fails — try all available options before concluding a paper can't be found.

**Tools:** Use whatever web search is available (`WebSearch`, MCP search tools, etc.). Use `WebFetch` on arXiv pages, project pages, and blog posts to extract details.

## Phase 3: Paper-by-Paper Verification

For every paper in your survey:
1. **Confirm existence**: Web search for the exact title. If no results, remove it.
2. **Get canonical link**: arXiv page, ACL Anthology, venue proceedings, or project page. Add as a clickable markdown link.
3. **Verify venue and year**: Check if the arXiv preprint was later published at a conference/journal. Use the publication venue, not "arXiv" when a venue exists. Note the arXiv ID regardless.
4. **Verify authors**: Spot-check that the author list matches the actual paper page.

**Common errors to watch for:**
- Wrong year (preprint year vs publication year)
- Wrong venue (arXiv vs actual conference)
- Merged papers (agent combines details from two different papers into one)
- Hallucinated papers (plausible title/authors but paper doesn't exist)
- Wrong author attribution (right paper, wrong first author)

## Phase 4: Benchmark & Result Extraction

For each key paper (especially baselines and competitors):
1. **Fetch the paper page** (arXiv, project page, or blog post)
2. **Extract specific numbers**: accuracy, win rate, pass@k, etc. on named benchmarks
3. **Note the evaluation setup**: what model, what N (sample count), what compute budget
4. **Record in a comparison table**: Method | Benchmark1 | Benchmark2 | ... with actual numbers

**Where to find numbers (in order of reliability):**
1. Project pages / official blogs (often have result tables — these are significantly better than arXiv abstracts for numbers)
2. Third-party analysis pages (paperium.net, emergentmind.com, etc.)
3. arXiv abstract (usually only has headline numbers — almost never has detailed benchmark tables)
4. Full paper PDF (best data but hardest to parse with tools)

**Leave cells blank rather than guessing.** Note "---" where a paper didn't evaluate on a benchmark. This is more useful than approximate or hallucinated numbers.

## Phase 5: Modern Benchmark Discovery

Benchmarks evolve fast. Many classic benchmarks become saturated. Search for:
- Benchmark aggregator sites (benchlm.ai, lmcouncil.ai, artificialanalysis.ai)
- Individual benchmark project pages for current leaderboard scores
- What benchmarks recent papers (last 6 months) actually use

**For each benchmark, record:**
- Name, what it tests, size, primary metric
- Current top scores (to gauge saturation)
- Link to leaderboard or project page
- Whether it's rising or declining in usage
- Fit for the project's method (where would the approach shine vs struggle)

**Key question to answer:** Are commonly-used benchmarks in your area saturated? If top models score >95%, gains are hard to show. Prefer benchmarks where there's room to demonstrate improvement.

## Phase 6: Classify Papers by Role

Not all papers in the survey serve the same purpose. Explicitly classify each paper:

### Critical Competitors
Papers whose methods are architecturally or conceptually similar to yours. These are the papers reviewers will compare you against. You must benchmark against them directly.

**How to identify:** Ask "if a reviewer reads our paper and this paper, would they ask why we didn't compare?" If yes, it's a critical competitor.

### Context Papers
Foundational or seminal work that establishes the problem space, terminology, or baseline approaches. You cite these to position your work but don't necessarily benchmark against all of them.

### Validation Papers
Papers whose findings support your design choices. These provide evidence that a component of your approach (e.g., comparative ranking > absolute scoring) works, even if the overall system is different.

### Contrast Papers
Papers that take a fundamentally different approach to the same problem. Useful for the related work section to explain why your approach differs and what tradeoffs exist.

## Phase 7: Identify Core Tradeoffs

Every method in the survey makes tradeoffs. Map these explicitly — they determine how to design fair comparisons and what axes your method should be evaluated on.

Common tradeoff axes:
- **Compute cost vs quality**: How many LLM calls for how much improvement?
- **Latency vs throughput**: Sequential depth vs parallel width?
- **Training required vs training-free**: Does the method need fine-tuning, reward model training, or preference data?
- **Model-specific vs model-agnostic**: Is it locked to one model family or works with any base model?
- **Task-specific vs general-purpose**: Does it only work on math/code, or on open-ended tasks too?
- **Diversity vs consistency**: Does it explore broadly or converge on a single answer?

**Build a tradeoff table** for your baselines showing where each method falls on each axis. This reveals your method's unique position and informs ablation design.

**Fair comparisons require matching the right axis.** When comparing methods, hold the relevant tradeoff constant. For compute cost: match total LLM calls. For latency: match wall-clock time. Don't compare a 27-call method against a 3-call method without acknowledging the budget difference.

## Phase 8: Design Ablation Studies

The survey should directly inform what ablations to run. For each core component of your method, ask:
1. **What prior work does this component improve upon?** (The survey should have identified this)
2. **What happens if you remove it and fall back to the prior approach?** (This is the ablation)
3. **What specific claim does this ablation test?** (State it explicitly)

Good ablations isolate exactly one design choice and show its contribution. The survey tells you what the "default" alternative is for each component — that's your ablation condition.

## Phase 9: Identify Must-Read Papers

Not every paper in the survey needs to be read in full. But some must be read cover-to-cover before writing. The survey should produce a short list (typically a handful) of must-reads.

**A paper is a must-read if any of the following apply:**
1. **Closest competitor** — architecturally or conceptually similar enough that reviewers will ask "how is this different?" You need to know their exact algorithm, not just the abstract.
2. **Foundational premise** — your method builds directly on their finding or framework. You need to cite their specific results accurately and explain how you extend them.
3. **Primary baseline** — you will benchmark against them. You need to understand their evaluation methodology, what model they used, and their exact numbers to ensure a fair comparison.
4. **Theoretical justification** — they provide the scientific grounding for a core design choice. You need to engage with their argument, not just cite the headline.
5. **Aggregation/selection method** — if your method uses a specific technique (e.g., rank aggregation, voting), read the paper that validates or introduces that technique in detail.

**For each must-read, note:**
- Why it's a must-read (which criterion above)
- What specifically you need to learn from a full read (exact algorithm? evaluation setup? specific finding?)
- What question a reviewer might ask that this paper helps you answer

**Remaining papers** fall into "read abstract + results" (understand what they did and what numbers they got) or "skim for context" (cite for positioning but don't need deep understanding).

## Phase 10: Compile and Structure

Organize the survey by research theme, not chronologically. For each section:
- Papers with full citations and canonical links
- Benchmark numbers inline
- Explicit relevance notes to the project

Add dedicated sections for:
- **Tradeoff / compute comparison table**: How does each method's compute cost, latency, and training requirements compare?
- **Baseline recommendations**: Tiered (must-have, strong additions, ablations) with compute budgets and tradeoff positions
- **Benchmark recommendations**: Tiered (must-have, strong additions, for comparability) with justification and saturation status
- **Competitor benchmark numbers**: Table of what scores to beat
- **Ablation design**: What to ablate, what claim each ablation tests, what the fallback condition is

## Checklist Before Finalizing

- [ ] Every paper has a canonical link (arXiv, ACL Anthology, or venue page)
- [ ] Venues are verified (not just "arXiv" when a conference publication exists)
- [ ] Current year papers are included (searched explicitly for current year)
- [ ] Benchmark numbers are present for all key competitors
- [ ] No unverified papers remain (every entry was found via web search)
- [ ] Baselines are compared on matching tradeoff axes (compute budget, latency, training requirements)
- [ ] Modern benchmarks are included alongside classic ones
- [ ] Saturation status is noted for each benchmark
- [ ] Papers are classified (critical competitor, context, validation, contrast)
- [ ] Core tradeoffs are mapped across all methods
- [ ] Ablation studies are designed from the survey findings
- [ ] Must-read list identified with justification
- [ ] Full citation metadata collected (DOI, volume, pages) for BibTeX generation
