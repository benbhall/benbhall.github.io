---
permalink: /ai-coding-guide/benchmarks/
title: "AI coding benchmarks"
toc: true
toc_label: "On this page"
toc_sticky: true
toc_icon: "file-alt"
---

<style>
@media (min-width: 64em) {
  .page__inner-wrap {
    max-width: 100%;
  }
  
  .sidebar__right {
    width: 300px;
    margin-right: 0;
  }
  
  .page__content {
    float: left;
    width: calc(100% - 320px);
  }
}

.callout {
  border-left: 4px solid #e05d45;
  background: #1a1d23;
  padding: 1em 1.2em;
  margin: 1em 0;
  border-radius: 0 8px 8px 0;
}
.callout.tip {
  border-left-color: #00adb5;
}
.callout strong {
  color: #e05d45;
}
.callout.tip strong {
  color: #00adb5;
}
.update-badge {
  display: inline-block;
  background: #373b44;
  padding: 0.3em 0.8em;
  border-radius: 20px;
  font-size: 0.85em;
  margin-bottom: 1em;
}
.source-box {
  background: #1a1d23;
  border: 1px solid #3d4144;
  border-radius: 8px;
  padding: 0.75em 1em;
  margin: 1em 0;
  font-size: 0.9em;
}
.source-box strong {
  color: #e05d45;
}
</style>

<span class="update-badge">📅 Snapshot: December 2026</span>

This page collates benchmark data from independent sources to help you compare models. **These aren't my benchmarks** - I'm just pulling highlights so you don't have to tab between sites.

For the latest data, always check the original sources. Data used here: LiveBench 2.0 (release 2026-11-06), Arena Code (published November 22, 2026), Terminal-Bench 4.0 run by Vals.ai (November 19, 2026), the Artificial Analysis Coding Agent Index (checked November 28, 2026) and ProgramBench (October 22, 2026).

SWE-bench Verified and Aider Polyglot have gone from this page. SWE-bench's standardized runs stopped in February 2026 and Aider's leaderboard stopped in October 2025, so neither had a score for any current model.

---

## LiveBench 2.0

<div class="source-box">
<strong>Source:</strong> <a href="https://livebench.ai/">livebench.ai</a> (release 2026-11-06) · seven suites of long-running, practical tasks · one run per suite
</div>

**What it measures:** models do longer pieces of work: extending applications over several rounds of changing requirements, fixing bugs taken from real merged pull requests, building decks and documents, completing tasks in a real browser, and writing research reports. Short reasoning and data-analysis questions make up the other two suites. The overall score weights long agentic work ×2, coding and design ×1.5, and the rest ×1. LiveBench doesn't show an overall column for this release, so I've worked it out from the suite scores with those weights. The same sum gives exactly the figures LiveBench published in October.

**Comparing with last month:** the November release refreshed the tasks and rescored every model, and most scores came down a point or two. Claude Fable 5.1 went from 85.7 to 84.0, mostly because its coding score dropped from 97.7 to 89.7. Compare models within one release, not across releases.

| Model | Overall | Agentic | Coding | Design | Browser | Data | Research | Reasoning |
|-------|---------|---------|--------|--------|---------|------|----------|-----------|
| Gemini 4 Neon | 87.4 | 82.6 | 89.7 | 81.5 | 95.6 | 85.3 | 94.5 | 89.6 |
| Claude Fable 5.2 (xhigh) | 84.9 | 82.9 | 79.2 | 85.1 | 86.9 | 81.5 | 94.5 | 88.8 |
| GPT-6.2 Astra | 84.9 | 70.8 | 91.9 | 82.8 | 93.0 | 84.1 | 91.5 | 91.6 |
| GPT-6 Astra | 84.2 | 74.7 | 87.5 | 80.0 | 91.3 | 83.0 | 90.6 | 92.7 |
| Claude Fable 5.1 | 84.0 | 74.2 | 89.7 | 81.6 | 89.8 | 80.3 | 88.5 | 91.7 |
| Claude Opus 5.5 | 83.4 | 72.8 | 87.1 | 83.3 | 88.4 | 80.3 | 88.9 | 92.2 |
| Gemini 4 Carbon | 83.3 | 71.8 | 91.0 | 80.2 | 80.0 | 86.5 | 92.5 | 90.6 |
| GPT-6.1 Sol | 81.2 | 64.7 | 82.1 | 79.6 | 93.3 | 82.7 | 90.0 | 92.6 |
| GPT-6.2 Sol | 80.3 | 63.6 | 83.7 | 80.0 | 88.2 | 81.1 | 90.1 | 90.6 |
| GPT-6.1 Terra | 78.6 | 55.3 | 89.2 | 79.7 | 93.1 | 82.3 | 79.1 | 88.7 |
| Gemini 4 Argon | 77.7 | 58.5 | 85.7 | 69.2 | 82.8 | 85.2 | 86.8 | 95.1 |
| Gemini 4 Hydrogen | 77.0 | 61.8 | 78.5 | 77.3 | 77.1 | 83.2 | 86.8 | 88.6 |
| Claude Sonnet 5.5 | 76.8 | 62.5 | 77.2 | 81.3 | 89.3 | 59.5 | 88.0 | 91.6 |
| Qwen4 Max | 73.1 | 46.6 | 69.8 | 79.1 | 80.7 | 83.4 | 84.7 | 92.2 |
| Muse Wonder 1.0 | 70.7 | 46.2 | 74.9 | 70.9 | 60.0 | 81.6 | 93.0 | 90.6 |
| DeepSeek V4.1 Flash 1017 | 70.3 | 38.8 | 80.4 | 79.8 | 67.2 | 79.5 | 78.6 | 89.1 |
| Claude Haiku 5.5 | 68.9 | 47.9 | 77.6 | 79.3 | 69.5 | 53.1 | 84.3 | 82.4 |
| Kimi K3.1 Pro | 68.7 | 38.7 | 67.8 | 73.7 | 75.9 | 79.1 | 82.1 | 91.1 |
| Muse Spark 1.3 | 68.6 | 47.9 | 84.4 | 74.8 | 30.9 | 79.6 | 82.5 | 89.7 |
| Grok 4.7 | 67.9 | 45.3 | 73.1 | 75.0 | 49.3 | 76.9 | 89.5 | 82.7 |
| GPT-5.6 Terra | 67.2 | 25.9 | 84.2 | 70.9 | 70.3 | 79.3 | 79.7 | 90.6 |
| MiMo V2.6 Pro | 66.1 | 36.4 | 64.5 | 74.3 | 77.3 | 72.3 | 84.8 | 79.6 |
| Kimi K3 | 65.0 | 36.0 | 53.1 | 72.5 | 75.2 | 78.7 | 79.8 | 90.7 |
| MiniMax M3.1 Flash | 63.7 | 25.7 | 68.8 | 71.2 | 80.6 | 71.4 | 76.7 | 82.9 |
| Grok 4.6 | 63.5 | 18.7 | 76.7 | 76.3 | 49.4 | 75.3 | 88.8 | 91.2 |
{: .table .table-striped }

Sixteen more models scored between 32.4 and 62.8; see the LiveBench site for the full list. Claude Fable 5.2 also has a max-effort run, which scored a little lower (84.2) than its xhigh run.

<div class="callout tip">
<strong>Takeaway:</strong> Gemini 4 Neon leads at 87.4, 2.5 points clear of Claude Fable 5.2 and GPT-6.2 Astra (both 84.9), and at about $0.30 a task it's the cheapest model in the top six. Fable 5.2 has the best long agentic score (82.9) but an ordinary coding score (79.2), lower than Fable 5.1's. GPT-6.2 Sol scores 80.3 for $0.20 a task.
</div>

---

## Arena Code

<div class="source-box">
<strong>Source:</strong> <a href="https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset">Arena leaderboard dataset</a> (text arena, coding category, style control on; published November 22, 2026) · blind human votes between two anonymous models
</div>

People submit a coding prompt, get answers from two anonymous models and vote for the better one. The rating comes from those votes. Style control adjusts for things voters tend to reward regardless of quality, such as longer answers and heavy markdown; it's Arena's default view.

| Rank | Model as listed | Score | 95% CI | Votes |
|------|-----------------|-------|--------|-------|
| 1 | Gemini 4 Carbon (High) | 1567 | 1548–1586 | 1,059 |
| 2 | Gemini 4 Neon (High) | 1558 | 1541–1576 | 1,320 |
| 3 | Gemini 4 Argon (High) | 1554 | 1545–1562 | 6,727 |
| 4 | Claude Fable 5 (High) | 1551 | 1545–1558 | 11,602 |
| 5 | Claude Opus 4.7 (High) | 1551 | 1545–1557 | 18,273 |
| 6 | Muse Wonder (Max) | 1549 | 1539–1559 | 4,087 |
| 7 | GPT-6 Astra (Max) | 1548 | 1539–1557 | 4,848 |
| 8 | Claude Opus 4.6 (High) | 1547 | 1542–1553 | 21,651 |
| 9 | Claude Opus 5.5 (High) | 1547 | 1537–1557 | 4,152 |
| 10 | Claude Opus 4.6 | 1547 | 1542–1552 | 24,458 |
| 11 | Claude Opus 4.7 | 1546 | 1540–1552 | 18,499 |
| 12 | GPT-6.1 Sol (Max) | 1544 | 1533–1555 | 3,504 |
| 13 | Muse Spark 1.2 (xHigh) | 1541 | 1531–1550 | 4,703 |
| 14 | GPT-6.1 Terra (Max) | 1541 | 1526–1555 | 1,933 |
| 15 | MiMo-V2.6-Pro | 1539 | 1521–1557 | 1,087 |
| 16 | Kimi K3 (Max) | 1537 | 1531–1544 | 11,065 |
| 17 | Kimi K3.1 Pro (Max) | 1535 | 1520–1550 | 1,645 |
| 18 | Muse Spark 1.3 (Max) | 1535 | 1527–1542 | 7,796 |
| 19 | Claude Fable 5.1 (Max) | 1534 | 1525–1544 | 4,418 |
| 20 | Muse Spark 1.1 | 1533 | 1527–1540 | 12,447 |
| 21 | Claude Opus 4.8 (High) | 1533 | 1528–1539 | 17,109 |
| 22 | GPT-5.6 Sol (xHigh) | 1533 | 1526–1540 | 11,542 |
| 23 | Claude Opus 5 (High) | 1532 | 1526–1538 | 18,683 |
| 24 | Claude Opus 4.5 (High, 32K, 20251101) | 1530 | 1523–1538 | 7,750 |
| 25 | Gemini 3.8 Flash (High) | 1530 | 1524–1536 | 19,012 |

<div class="callout tip">
<strong>Takeaway:</strong> Google's Gemini 4 models take the top three places. The top 25 span 37 points and most confidence intervals overlap with their neighbours, so the order within that group doesn't mean much. The newest models don't have many votes yet: Claude Fable 5.2 is on 1525 from 958 votes, give or take about 19. Arena still covers more models than any other source here, which makes it useful for models nobody else has tested.
</div>

---

## Terminal-Bench 4.0 (Vals.ai)

<div class="source-box">
<strong>Source:</strong> <a href="https://www.vals.ai/benchmarks/terminal-bench-4">vals.ai/benchmarks/terminal-bench-4</a> (updated November 19, 2026) · 70 models · every model run through the same agent, mini-SWE-agent
</div>

Terminal-Bench gives an agent a real terminal and a job to finish, such as compiling a project, repairing a broken environment, or setting up and training a small model. A task only counts if the automated checks at the end pass. The official Terminal-Bench leaderboard mixes results from different agents, many of them submitted by vendors. Vals.ai runs every model with the same agent, so its results are fairer to compare. That's the version used here and in the comparison table.

| Rank | Model | Tasks passed |
|------|-------|--------------|
| 1 | Claude Fable 5.2 | 65.2% |
| 2 | Claude Opus 5.5 | 65.2% |
| 3 | Claude Sonnet 5.5 | 64.1% |
| 4 | Kimi K3.1 Pro | 63.6% |
| 5 | GPT-6.2 Astra | 63.1% |
| 6 | Gemini 4 Carbon | 63.1% |
| 7 | Gemini 4 Neon | 61.6% |
| 8 | GPT-6.2 Sol | 60.6% |
| 9 | GPT-6 Astra | 59.6% |
| 10 | Claude Fable 5.1 | 58.1% |
| 11 | Muse Wonder Full | 58.1% |
| 12 | Gemini 4 Argon | 57.6% |
| 13 | GPT-6.1 Sol | 55.1% |
| 14 | Gemini 4 Hydrogen | 54.0% |
| 15 | Claude Opus 5 | 53.5% |
| 16 | GPT-6.1 Terra | 49.5% |
| 17 | Muse Wonder | 49.5% |
| 18 | Qwen4 Max | 48.5% |
| 19 | GPT-6 Sol | 44.4% |
| 20 | Claude Fable 5 | 41.4% |

<div class="callout tip">
<strong>Takeaway:</strong> Claude Fable 5.2 and Opus 5.5 tie at the top, with Sonnet 5.5 a point behind. Kimi K3.1 Pro comes fourth (63.6%), much higher than it places on LiveBench or Arena. Some models that Arena's voters like struggle here: Gemini 3.8 Flash rates 1530 on Arena but passes only 19.7% of tasks.
</div>

---

## Artificial Analysis Coding Agent Index

<div class="source-box">
<strong>Source:</strong> <a href="https://artificialanalysis.ai/agents/coding-agents">artificialanalysis.ai/agents/coding-agents</a> (version 2.1, checked November 28, 2026) · average of three benchmarks, three attempts each
</div>

This index tests **a model inside an agent**, usually the vendor's own (Claude Code, Codex, Antigravity CLI and so on), so it's the closest of these sources to how you'd actually use them. It averages FrontierCode-AA 2.0 (132 tasks), SWE-Atlas-QnA-AA (124 tasks) and Terminal-Bench 4.1 (66 tasks). Because the agent changes from row to row, a gap between two rows could be the agent as much as the model.

| Agent + model | Index | FrontierCode | SWE-Atlas | Terminal-Bench 4.1 |
|---------------|-------|--------------|-----------|--------------------|
| Antigravity CLI + Gemini 4 Neon (xhigh) | 58.6 | 43.0 | 67.7 | 65.2 |
| Claude Code + Claude Fable 5.2 (xhigh) | 58.5 | 49.2 | 62.1 | 64.1 |
| Claude Code + Claude Opus 5.5 (max) | 58.2 | 44.0 | 65.9 | 64.6 |
| Claude Code + Claude Sonnet 5.5 (max) | 56.3 | 39.1 | 64.2 | 65.7 |
| Antigravity CLI + Gemini 4 Carbon (high) | 55.5 | 38.0 | 63.7 | 64.6 |
| Codex + GPT-6 Astra (max) | 53.1 | 42.6 | 59.1 | 57.6 |
| Claude Code + Claude Fable 5.1 (max) | 52.5 | 33.0 | 66.4 | 58.1 |
| Codex + GPT-6.1 Sol (max) | 52.2 | 42.5 | 59.9 | 54.0 |
| Codex + GPT-6.1 Terra (max) | 48.6 | 41.4 | 54.0 | 50.5 |
| Kimi Code CLI + Kimi K3.1 Pro | 48.6 | 22.0 | 56.7 | 67.2 |
| Antigravity CLI + Gemini 4 Argon (high) | 45.5 | 24.8 | 55.1 | 56.6 |
| Muse Code + Muse Wonder (max) | 44.5 | 24.4 | 61.6 | 47.5 |
| Grok Build + Grok 4.7 (xhigh) | 41.6 | 29.7 | 62.9 | 32.3 |
| Claude Code + GLM-5.3 Flash (max) | 38.9 | 18.8 | 55.6 | 42.4 |
| DeepSeek harness + DeepSeek V4.1 Flash 1017 (max) | 36.8 | 20.7 | 61.6 | 28.3 |
| Claude Code + Qwen3.8 Max | 32.7 | 24.8 | 56.2 | 17.2 |
| Claude Code + Claude Haiku 5.5 (max) | 29.6 | 23.1 | 33.9 | 31.8 |

<div class="callout tip">
<strong>Takeaway:</strong> The top three are within half a point: Gemini 4 Neon in Antigravity CLI (58.6), Fable 5.2 in Claude Code (58.5) and Opus 5.5 in Claude Code (58.2). Sonnet 5.5 is about two points behind at half the price of Opus 5.5.
</div>

---

## ProgramBench

<div class="source-box">
<strong>Source:</strong> <a href="https://programbench.com/">ProgramBench</a> · 200 tasks · leaderboard updated October 22, 2026 · <a href="https://arxiv.org/abs/2605.03546">paper</a>
</div>

ProgramBench asks an agent to recreate a program from its compiled executable and documentation, without source code, decompilation, or internet access. It measures a much harder and different task than fixing a bounded repository issue. A task counts as resolved only when the recreated program passes all behavioral tests.

| Rank | Model / effort | Resolved | Almost resolved | Run cost |
|------|----------------|----------|-----------------|----------|
| 1 | Claude Opus 5.5 (xhigh) | 18.5% | 70.5% | $36.36 |
| 2 | Claude Fable 5.1 (xhigh) | 9.0% | 55.5% | $56.84 |
| 3 | Muse Wonder Full | 8.5% | 60.0% | not published |
| 4 | Muse Wonder (xhigh) | 5.5% | 50.5% | $36.53 |
| 5 | GPT-6 Astra (max) | 5.0% | 52.5% | $11.47 |
| 6 | Claude Opus 5 (xhigh) | 4.5% | 37.0% | $50.53 |
| 7 | Muse Spark 1.3 (max) | 2.5% | 25.0% | $6.46 |
| 8 | Muse Spark 1.3 (xhigh) | 1.0% | 16.5% | $2.02 |
| 9 | GPT-5.6 Sol (xhigh) | 1.0% | 15.5% | $6.08 |
| 10 | GPT-5.5 (xhigh) | 0.5% | 13.5% | $8.85 |

These are ProgramBench's own mini-SWE-agent runs; run cost is the average API cost per task. Claude Opus 5.5 resolved four times as many tasks as Opus 5, at a lower cost per task. Full-resolution rates are low by design, so don't read them as a day-to-day coding success rate.

ProgramBench's own leaderboard hasn't changed since October 22, so Claude Fable 5.2 isn't on it. Vals.ai ran ProgramBench separately on November 19 with the same agent: Fable 5.2 resolved 19.0% and Opus 5.5 18.5%, and no other model passed 7%. Vals' numbers differ from the official ones for some models (Muse Wonder Full, for one, resolved 0.5% in the Vals run), so I haven't mixed them into the table above. The full Vals results are at [vals.ai/benchmarks/programbench](https://www.vals.ai/benchmarks/programbench).

---

## What benchmarks don't tell you

- **Latency** - high-scoring models can feel sluggish
- **Consistency** - benchmark runs are controlled; your prompts aren't
- **Your stack** - generic benchmarks miss framework-specific quirks
- **Cost at scale** - 5% better might not justify 3x the price

The best benchmark is running a model on your own work for a day.

---

## Other benchmarks

| Benchmark | What it tests | Notes |
|-----------|---------------|-------|
| **HumanEval** | Python function completion | Classic but dated |
| **MBPP** | Basic Python problems | Also dated |
| **CodeContests** | Competitive programming | Harder, less realistic |
| **LiveCodeBench** | Fresh problems | [livecodebench.github.io](https://livecodebench.github.io/) - avoids training contamination |
| **SWE-bench Verified** | Fixing real GitHub issues in Python repos | [swebench.com](https://www.swebench.com/) - no standardized runs since February 2026, and vendors' own scores aren't comparable with each other |
| **SWE-bench Pro** | Harder, multi-language issue fixing | [Scale AI leaderboard](https://labs.scale.com/leaderboard/swe_bench_pro_public) - hasn't added the latest models |
| **Aider Polyglot** | Code editing in six languages | [aider.chat](https://aider.chat/docs/leaderboards/) - frozen since October 2025 |
| **FrontierSWE** | Very long software tasks, up to 20 hours each | [frontierswe.com](https://frontierswe.com) - 34 tasks, covers the newest frontier models but few others |

SWE-bench and Aider were on this page until November. They dropped off because nobody is running them on new models any more, which tends to happen to a benchmark once the top scores bunch together.

---

## Appendix: GitHub Copilot — billing changed June 1, 2026

GitHub moved Copilot to **usage-based AI credit billing** on June 1, 2026. The old "premium request multiplier" system is now legacy-only for some existing annual Pro/Pro+ subscribers. For current usage:

- **1 AI credit = $0.01 USD**
- Models are priced per token; Copilot rates can differ from provider API rates
- The Copilot column in these tables now simply shows **✓** (available) or **-** (not available)

Models listed in Copilot as of late November 2026:

| Provider | Models |
|----------|--------|
| OpenAI | GPT-6/6.2 Astra, GPT-6/6.1/6.2 Sol, GPT-6.1 Terra, GPT-6 Luna, GPT-5.6 Sol/Terra/Luna, GPT-5.4 nano, GPT-5.3-Codex |
| Anthropic | Claude Fable 5/5.1/5.2, Opus 5/5.5, Opus 4.8, Sonnet 5/5.5, Sonnet 4/4.6, Haiku 5.5, Haiku 4.5 |
| Google | Gemini 4 Neon, Gemini 4 Carbon, Gemini 4 Argon, Gemini 4 Hydrogen, Gemini 3.8 Flash |
| xAI / Moonshot / Microsoft | Grok 4.5/4.6/4.7, Kimi K3, MAI-Code-1.1-Flash |

Since the November update, GitHub has added Claude Fable 5.2, GPT-6.2 Astra, GPT-6.2 Sol, Gemini 4 Neon, Gemini 4 Carbon and Gemini 4 Hydrogen. Fable 5.2 has to be turned on by an enterprise admin.

Copilot's per-token rates can differ from provider API pricing and may have context tiers, cached-input rates, cache-write charges, or promotional prices. The API-based $/task column is not an estimate of Copilot's bill. Consult the linked rate card before quoting a Copilot cost. `1 AI credit = $0.01`.

<div class="source-box">
<strong>Source:</strong> <a href="https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing">GitHub Copilot models and pricing</a>
</div>

← Back to [AI Guide](/ai-coding-guide/)
