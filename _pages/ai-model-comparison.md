---
permalink: /ai-coding-guide/compare/
title: "AI coding model comparison"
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

/* ==================== BASE (works in both modes) ==================== */
#model-table { border-collapse: collapse !important; width: 100% !important; }
#model-table thead th { padding: 12px 10px !important; font-weight: 600; white-space: nowrap; cursor: pointer; border: none !important; }
#model-table tbody td { padding: 10px 12px !important; border: none !important; background: transparent !important; }
.filter-buttons { margin: 1em 0 1.5em 0; display: flex; flex-wrap: wrap; gap: 8px; }
.filter-btn { border-radius: 20px; padding: 6px 14px; cursor: pointer; font-size: 0.9em; transition: all 0.2s; border-width: 1px; border-style: solid; }
.update-badge { display: inline-block; padding: 0.3em 0.8em; border-radius: 20px; font-size: 0.85em; margin-bottom: 1em; }
.callout { border-left: 4px solid #00adb5; padding: 1em 1.2em; margin: 1em 0; border-radius: 0 8px 8px 0; }
.source-box { border-radius: 8px; padding: 0.75em 1em; margin: 1em 0; font-size: 0.9em; border-width: 1px; border-style: solid; }
.model-name { font-weight: 600; }
.family-anthropic { border-left: 3px solid #d97706 !important; padding-left: 8px !important; }
.family-openai { border-left: 3px solid #10b981 !important; padding-left: 8px !important; }
.family-google { border-left: 3px solid #3b82f6 !important; padding-left: 8px !important; }
.family-deepseek { border-left: 3px solid #8b5cf6 !important; padding-left: 8px !important; }
.family-zhipu { border-left: 3px solid #ec4899 !important; padding-left: 8px !important; }
.family-minimax { border-left: 3px solid #14b8a6 !important; padding-left: 8px !important; }
.family-moonshot { border-left: 3px solid #f59e0b !important; padding-left: 8px !important; }
.family-meta { border-left: 3px solid #1877f2 !important; padding-left: 8px !important; }
.family-alibaba { border-left: 3px solid #ff6a00 !important; padding-left: 8px !important; }
.family-mistral { border-left: 3px solid #6366f1 !important; padding-left: 8px !important; }
.family-xai { border-left: 3px solid #ef4444 !important; padding-left: 8px !important; }
.family-xiaomi { border-left: 3px solid #f97316 !important; padding-left: 8px !important; }
#model-table tbody td.not-tested { font-size: 0.8em; font-style: italic; }

/* ==================== DARK MODE (default for dark skin) ==================== */
#model-table thead th { background: #1a1d23 !important; color: #e05d45 !important; border-bottom: 2px solid #e05d45 !important; }
#model-table thead th:hover { background: #2d333b !important; }
#model-table tbody tr { background: #252a34 !important; }
#model-table tbody tr:nth-child(odd) { background: #1e222a !important; }
#model-table tbody tr:hover { background: #3d4144 !important; }
#model-table tbody td { color: #e8e8e8 !important; border-bottom: 1px solid #3d4144 !important; }
#model-table thead .sorting:after, #model-table thead .sorting_asc:after, #model-table thead .sorting_desc:after { opacity: 0.5 !important; }
#model-table thead .sorting_asc:after, #model-table thead .sorting_desc:after { opacity: 1 !important; color: #00adb5 !important; }
.dataTables_wrapper { color: #e8e8e8 !important; }
.dataTables_length label, .dataTables_filter label { color: #a8a8a8 !important; }
.dataTables_filter input { background: #2d333b !important; border: 1px solid #3d4144 !important; border-radius: 6px !important; color: #e8e8e8 !important; padding: 8px 12px !important; }
.dataTables_length select { background: #2d333b !important; border: 1px solid #3d4144 !important; border-radius: 6px !important; color: #e8e8e8 !important; }
.dataTables_info { color: #a8a8a8 !important; }
.dataTables_paginate { display: flex; gap: 6px; align-items: center; justify-content: flex-end; margin-top: 1em; }
.dataTables_paginate .paginate_button { background: #2d333b !important; border: 1px solid #3d4144 !important; color: #e8e8e8 !important; padding: 6px 12px !important; border-radius: 6px !important; cursor: pointer !important; transition: all 0.2s !important; text-decoration: none !important; }
.dataTables_paginate .paginate_button:hover:not(.disabled) { background: #373b44 !important; color: #00adb5 !important; border-color: #00adb5 !important; }
.dataTables_paginate .paginate_button.current { background: #e05d45 !important; color: white !important; border-color: #e05d45 !important; }
.dataTables_paginate .paginate_button.disabled { opacity: 0.4 !important; cursor: not-allowed !important; }
.model-name { color: #e8e8e8 !important; }
.copilot-free { color: #4ade80 !important; font-weight: 600; }
.copilot-cheap { color: #00adb5 !important; font-weight: 600; }
.copilot-standard { color: #e8e8e8 !important; }
.copilot-expensive { color: #f59e0b !important; font-weight: 600; }
.copilot-none { color: #6b7280 !important; }
.score-high { color: #4ade80 !important; font-weight: 600; }
.score-mid { color: #22d3ee !important; }
.score-low { color: #9ca3af !important; }
#model-table tbody td.not-tested { color: #6b7280 !important; }
.filter-btn { background: #2d333b; border-color: #3d4144; color: #a8a8a8; }
.filter-btn:hover { border-color: #00adb5; color: #00adb5; }
.filter-btn.active { background: #00adb5 !important; border-color: #00adb5 !important; color: #1a1d23 !important; }
.update-badge { background: #373b44; color: #e8e8e8; }
.callout { background: #1a1d23; }
.callout strong { color: #00adb5; }
.source-box { background: #1a1d23; border-color: #3d4144; }

/* ==================== LIGHT MODE (via .light-theme class) ==================== */
body.light-theme #model-table thead th { background: #f3f4f6 !important; color: #dc2626 !important; border-bottom: 2px solid #dc2626 !important; }
body.light-theme #model-table thead th:hover { background: #e5e7eb !important; }
body.light-theme #model-table tbody tr { background: #ffffff !important; }
body.light-theme #model-table tbody tr:nth-child(odd) { background: #f9fafb !important; }
body.light-theme #model-table tbody tr:hover { background: #e5e7eb !important; }
body.light-theme #model-table tbody td { color: #1f2937 !important; border-bottom: 1px solid #e5e7eb !important; }
body.light-theme .dataTables_wrapper { color: #4b5563 !important; }
body.light-theme .dataTables_length label, body.light-theme .dataTables_filter label { color: #4b5563 !important; }
body.light-theme .dataTables_info { color: #4b5563 !important; }
body.light-theme .dataTables_filter input { background: #fff !important; border: 1px solid #d1d5db !important; color: #1f2937 !important; }
body.light-theme .dataTables_length select { background: #fff !important; border: 1px solid #d1d5db !important; color: #1f2937 !important; }
body.light-theme .dataTables_paginate .paginate_button { background: #f3f4f6 !important; border: 1px solid #d1d5db !important; color: #1f2937 !important; padding: 6px 12px !important; border-radius: 6px !important; }
body.light-theme .dataTables_paginate .paginate_button:hover:not(.disabled) { background: #e5e7eb !important; color: #0891b2 !important; border-color: #0891b2 !important; }
body.light-theme .dataTables_paginate .paginate_button.current { background: #dc2626 !important; color: white !important; border-color: #dc2626 !important; }
body.light-theme .dataTables_paginate .paginate_button.disabled { opacity: 0.4 !important; }
body.light-theme .model-name { color: #1f2937 !important; }
body.light-theme .copilot-free { color: #16a34a !important; }
body.light-theme .copilot-cheap { color: #0891b2 !important; }
body.light-theme .copilot-standard { color: #1f2937 !important; }
body.light-theme .copilot-expensive { color: #d97706 !important; }
body.light-theme .copilot-none { color: #9ca3af !important; }
body.light-theme .score-high { color: #16a34a !important; }
body.light-theme .score-mid { color: #0891b2 !important; }
body.light-theme .score-low { color: #9ca3af !important; }
body.light-theme #model-table tbody td.not-tested { color: #9ca3af !important; }
body.light-theme .filter-btn { background: #f3f4f6 !important; border-color: #d1d5db !important; color: #4b5563 !important; }
body.light-theme .filter-btn:hover { border-color: #0891b2 !important; color: #0891b2 !important; }
body.light-theme .filter-btn.active { background: #0891b2 !important; border-color: #0891b2 !important; color: white !important; }
body.light-theme .update-badge { background: #e5e7eb !important; color: #1f2937 !important; }
body.light-theme .callout { background: #f3f4f6 !important; }
body.light-theme .callout strong { color: #0891b2 !important; }
body.light-theme .source-box { background: #f3f4f6 !important; border-color: #d1d5db !important; }

/* Adjust search box width to match table */
#model-search {
  max-width: calc(100% - 320px); /* Matches table width minus sidebar */
}

/* Style pagination and info text */
.dataTables_info, .dataTables_paginate {
  font-size: 0.85em;
  color: #a8a8a8;
}

/* Further reduce font size for search placeholder text */
#model-search::placeholder {
  font-size: 0.75em;
  color: #a8a8a8;
}

/* Further reduce font size for preset filter buttons */
.filter-btn {
  font-size: 0.75em;
}

/* Match font size for number dropdown text */
#model-count {
  font-size: 0.75em;
}
</style>

<span class="update-badge">📅 Data snapshot: December 2026</span>

<div class="callout">
<strong>Using GitHub Copilot?</strong> Hit the <strong>Copilot</strong> filter above to see models listed as available there. Copilot uses per-token AI credit billing; the $/task column estimates a separate direct-API task cost. See <a href="https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing">GitHub's rate card</a> for Copilot-specific rates.
</div>

<div class="callout">
<strong>Why some cells say "not tested".</strong> Each benchmark only scores the models its maintainers choose to run. LiveBench 2.0 has 41 models in its November release, all of them recent. Arena Code covers almost everything because anyone can vote. Vals.ai has run Terminal-Bench 4.0 on 70 models, mostly from 2026. "Not tested" means the source has no result for that model, not that the model scored badly. The table sorts by LiveBench 2.0, then by Arena.
</div>

<div class="filter-buttons">
  <button class="filter-btn active" data-filter="">All models</button>
  <button class="filter-btn" data-filter="copilot-available">Copilot</button>
  <button class="filter-btn" data-filter="Anthropic">Claude</button>
  <button class="filter-btn" data-filter="OpenAI">GPT/o-series</button>
  <button class="filter-btn" data-filter="Google">Gemini</button>
  <button class="filter-btn" data-filter="xAI">Grok</button>
  <button class="filter-btn" data-filter="DeepSeek">DeepSeek</button>
  <button class="filter-btn" data-filter="Zhipu">GLM</button>
  <button class="filter-btn" data-filter="Minimax">Minimax</button>
  <button class="filter-btn" data-filter="Moonshot">Kimi</button>
  <button class="filter-btn" data-filter="Meta">Meta</button>
  <button class="filter-btn" data-filter="Alibaba">Qwen</button>
  <button class="filter-btn" data-filter="Xiaomi">MiMo</button>
</div>

<div style="display: flex; align-items: center; gap: 1em;">
  <label for="model-count" style="display: none;">Show</label>
  <select id="model-count" name="model-count">
    <option value="10">10</option>
    <option value="25" selected>25</option>
    <option value="50">50</option>
    <option value="100">100</option>
  </select>
  <input type="text" id="model-search" placeholder="Search models" style="flex-grow: 1;" />
</div>

<table id="model-table" class="display" style="width:100%">
  <thead>
    <tr>
      <th>Model</th>
      <th>Family</th>
      <th>Copilot</th>
      <th>$/task</th>
      <th>LiveBench 2.0</th>
      <th>Arena Code</th>
      <th>Terminal-Bench</th>
    </tr>
  </thead>
  <tbody>
    <tr><td class="model-name family-anthropic">Claude Fable 5.1</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="1.0">$1.00</td><td class="score-high" data-order="84.0">84.0</td><td class="score-high" data-order="1534" title="Claude Fable 5.1 (Max), 4,418 votes">1534</td><td class="score-high" data-order="58.08">58.1%</td></tr>
    <tr><td class="model-name family-openai">GPT-6 Astra</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="1.0">$1.00</td><td class="score-high" data-order="84.2">84.2</td><td class="score-high" data-order="1548" title="GPT-6 Astra (Max), 4,848 votes">1548</td><td class="score-high" data-order="59.6">59.6%</td></tr>
    <tr><td class="model-name family-anthropic">Claude Opus 5.5</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="0.4">$0.40</td><td class="score-high" data-order="83.4">83.4</td><td class="score-high" data-order="1547" title="Claude Opus 5.5 (High), 4,152 votes">1547</td><td class="score-high" data-order="65.15">65.2%</td></tr>
    <tr><td class="model-name family-openai">GPT-6.1 Sol</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.2">$0.20</td><td class="score-high" data-order="81.2">81.2</td><td class="score-high" data-order="1544" title="GPT-6.1 Sol (Max), 3,504 votes">1544</td><td class="score-high" data-order="55.05">55.0%</td></tr>
    <tr><td class="model-name family-anthropic">Claude Sonnet 5.5</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="0.2">$0.20</td><td class="score-mid" data-order="76.8">76.8</td><td class="score-mid" data-order="1516" title="Claude Sonnet 5.5 (xHigh), 3,993 votes">1516</td><td class="score-high" data-order="64.14">64.1%</td></tr>
    <tr><td class="model-name family-google">Gemini 4 Argon</td><td>Google</td><td class="copilot-standard">✓</td><td data-order="0.4">$0.40</td><td class="score-mid" data-order="77.7">77.7</td><td class="score-high" data-order="1554" title="Gemini 4 Argon (High), 6,727 votes">1554</td><td class="score-high" data-order="57.58">57.6%</td></tr>
    <tr><td class="model-name family-openai">GPT-6.1 Terra</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.1">$0.10</td><td class="score-mid" data-order="78.6">78.6</td><td class="score-high" data-order="1541" title="GPT-6.1 Terra (Max), 1,933 votes">1541</td><td class="score-mid" data-order="49.49">49.5%</td></tr>
    <tr><td class="model-name family-meta">Muse Wonder 1.0</td><td>Meta</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="score-mid" data-order="70.7">70.7</td><td class="score-high" data-order="1549" title="Muse Wonder (Max), 4,087 votes">1549</td><td class="score-mid" data-order="49.49">49.5%</td></tr>
    <tr><td class="model-name family-deepseek">DeepSeek V4.1 Flash</td><td>DeepSeek</td><td class="copilot-none">-</td><td data-order="0.027">$0.03*</td><td class="score-mid" data-order="70.3">70.3</td><td class="score-mid" data-order="1525" title="DeepSeek-V4.1-Flash-20260910 (Max), 3,693 votes">1525</td><td class="score-low" data-order="31.82">31.8%</td></tr>
    <tr><td class="model-name family-moonshot">Kimi K3.1 Pro</td><td>Moonshot</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="score-mid" data-order="68.7">68.7</td><td class="score-high" data-order="1535" title="Kimi K3.1 Pro (Max), 1,645 votes">1535</td><td class="score-high" data-order="63.64">63.6%</td></tr>
    <tr><td class="model-name family-xai">Grok 4.7</td><td>xAI</td><td class="copilot-standard">✓</td><td data-order="0.16">$0.16</td><td class="score-mid" data-order="67.9">67.9</td><td class="score-low" data-order="1492" title="Grok 4.7 (xHigh), 5,720 votes">1492</td><td class="score-low" data-order="28.79">28.8%</td></tr>
    <tr><td class="model-name family-anthropic">Claude Haiku 5.5</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="0.01">$0.01</td><td class="score-mid" data-order="68.9">68.9</td><td class="score-low" data-order="1488" title="Claude Haiku 5.5 (High), 4,369 votes">1488</td><td class="score-mid" data-order="36.36">36.4%</td></tr>
    <tr><td class="model-name family-xiaomi">MiMo V2.6 Pro</td><td>Xiaomi</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="score-mid" data-order="66.1">66.1</td><td class="score-high" data-order="1539" title="MiMo-V2.6-Pro, 1,087 votes">1539</td><td class="score-low" data-order="31.31">31.3%</td></tr>
    <tr><td class="model-name family-openai">GPT-5.6 Terra</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.22">$0.22</td><td class="score-mid" data-order="67.2">67.2</td><td class="score-mid" data-order="1518" title="GPT-5.6 Terra (xHigh), 12,731 votes">1518</td><td class="score-low" data-order="22.73">22.7%</td></tr>
    <tr><td class="model-name family-xai">Grok 4.6</td><td>xAI</td><td class="copilot-standard">✓</td><td data-order="0.16">$0.16</td><td class="score-low" data-order="63.5">63.5</td><td class="score-mid" data-order="1508" title="Grok 4.6 (High), 8,516 votes">1508</td><td class="score-low" data-order="17.17">17.2%</td></tr>
    <tr><td class="model-name family-minimax">MiniMax M3.1 Flash</td><td>Minimax</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="score-low" data-order="63.7">63.7</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="25.25">25.2%</td></tr>
    <tr><td class="model-name family-openai">GPT-6 Luna</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.01">$0.01</td><td class="score-low" data-order="60.4">60.4</td><td class="score-mid" data-order="1504" title="GPT-6 Luna (Max), 27,621 votes">1504</td><td class="score-low" data-order="13.64">13.6%</td></tr>
    <tr><td class="model-name family-moonshot">Kimi K3</td><td>Moonshot</td><td class="copilot-standard">✓</td><td data-order="99">-</td><td class="score-mid" data-order="65.0">65.0</td><td class="score-high" data-order="1537" title="Kimi K3 (Max), 11,065 votes">1537</td><td class="score-low" data-order="17.17">17.2%</td></tr>
    <tr><td class="model-name family-meta">Muse Spark 1.3</td><td>Meta</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="score-mid" data-order="68.6">68.6</td><td class="score-high" data-order="1535" title="Muse Spark 1.3 (Max), 7,796 votes">1535</td><td class="score-low" data-order="24.75">24.8%</td></tr>
    <tr><td class="model-name family-zhipu">GLM-5.3 Flash</td><td>Zhipu</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="score-low" data-order="60.7">60.7</td><td class="score-mid" data-order="1527" title="GLM-5.3-Flash, 14,221 votes">1527</td><td class="score-mid" data-order="37.37">37.4%</td></tr>
    <tr><td class="model-name family-alibaba">Qwen3.8 Max</td><td>Alibaba</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="score-low" data-order="60.9">60.9</td><td class="score-mid" data-order="1524" title="Qwen3.8-Max, 10,866 votes">1524</td><td class="score-low" data-order="34.34">34.3%</td></tr>
    <tr><td class="model-name family-google">Gemini 3.8 Flash</td><td>Google</td><td class="copilot-standard">✓</td><td data-order="0.075">$0.075†</td><td class="score-low" data-order="57.3">57.3</td><td class="score-high" data-order="1530" title="Gemini 3.8 Flash (High), 19,012 votes">1530</td><td class="score-low" data-order="19.7">19.7%</td></tr>
    <tr><td class="model-name family-alibaba">Qwen3.8 27B</td><td>Alibaba</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="score-low" data-order="54.0">54.0</td><td class="score-low" data-order="1498" title="Qwen3.8-27B, 9,898 votes">1498</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-anthropic">Claude Fable 5</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="1.0">$1.00</td><td class="not-tested" data-order="-1">not tested</td><td class="score-high" data-order="1551" title="Claude Fable 5 (High), 11,602 votes">1551</td><td class="score-mid" data-order="41.41">41.4%</td></tr>
    <tr><td class="model-name family-anthropic">Claude Opus 5</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="0.5">$0.50</td><td class="not-tested" data-order="-1">not tested</td><td class="score-high" data-order="1532" title="Claude Opus 5 (High), 18,683 votes">1532</td><td class="score-mid" data-order="53.53">53.5%</td></tr>
    <tr><td class="model-name family-anthropic">Claude Sonnet 5</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="0.2">$0.20</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1519" title="Claude Sonnet 5 (High), 14,001 votes">1519</td><td class="score-low" data-order="10.61">10.6%</td></tr>
    <tr><td class="model-name family-anthropic">Claude Opus 4.8</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="0.5">$0.50</td><td class="not-tested" data-order="-1">not tested</td><td class="score-high" data-order="1533" title="Claude Opus 4.8 (High), 17,109 votes">1533</td><td class="score-low" data-order="23.23">23.2%</td></tr>
    <tr><td class="model-name family-anthropic">Claude Opus 4.7</td><td>Anthropic</td><td class="copilot-none">-</td><td data-order="0.5">$0.50</td><td class="not-tested" data-order="-1">not tested</td><td class="score-high" data-order="1551" title="Claude Opus 4.7 (High), 18,273 votes">1551</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-anthropic">Claude Opus 4.6</td><td>Anthropic</td><td class="copilot-none">-</td><td data-order="0.5">$0.50</td><td class="not-tested" data-order="-1">not tested</td><td class="score-high" data-order="1547" title="Claude Opus 4.6 (High), 21,651 votes">1547</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-anthropic">Claude Opus 4.5</td><td>Anthropic</td><td class="copilot-none">-</td><td data-order="0.5">$0.50</td><td class="not-tested" data-order="-1">not tested</td><td class="score-high" data-order="1530" title="Claude Opus 4.5 (High, 32K, 20251101), 7,750 votes">1530</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-anthropic">Claude Sonnet 4.6</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="0.3">$0.30</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1529" title="Claude Sonnet 4.6, 19,370 votes">1529</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-anthropic">Claude Sonnet 4.5</td><td>Anthropic</td><td class="copilot-none">-</td><td data-order="0.3">$0.30</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1519" title="Claude Sonnet 4.5 (High, 32K, 20250929), 19,761 votes">1519</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-anthropic">Claude Haiku 4.5</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="0.1">$0.10</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="1482" title="Claude Haiku 4.5 (20251001), 39,452 votes">1482</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-openai">GPT-6 Sol</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.2">$0.20</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1519" title="GPT-6 Sol (Max), 5,514 votes">1519</td><td class="score-mid" data-order="44.44">44.4%</td></tr>
    <tr><td class="model-name family-openai">GPT-5.6 Sol</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.4">$0.40‡</td><td class="not-tested" data-order="-1">not tested</td><td class="score-high" data-order="1533" title="GPT-5.6 Sol (xHigh), 11,542 votes">1533</td><td class="score-mid" data-order="37.88">37.9%</td></tr>
    <tr><td class="model-name family-openai">GPT-5.6 Luna</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.022">$0.02</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1503" title="GPT-5.6 Luna (xHigh), 10,926 votes">1503</td><td class="score-low" data-order="11.62">11.6%</td></tr>
    <tr><td class="model-name family-openai">GPT-5.5</td><td>OpenAI</td><td class="copilot-none">-</td><td data-order="0.55">$0.55</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1518" title="GPT-5.5 (High), 18,742 votes">1518</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-openai">GPT-5.4</td><td>OpenAI</td><td class="copilot-none">-</td><td data-order="0.275">$0.28</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1520" title="GPT-5.4 (High), 17,359 votes">1520</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-openai">GPT-5.4 mini</td><td>OpenAI</td><td class="copilot-none">-</td><td data-order="0.083">$0.08</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="1495" title="GPT-5.4 mini (High), 17,015 votes">1495</td><td class="score-low" data-order="2.52">2.5%</td></tr>
    <tr><td class="model-name family-openai">GPT-5.4 nano</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.023">$0.02</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="1460" title="GPT-5.4 nano (High), 17,389 votes">1460</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-openai">GPT-5.2</td><td>OpenAI</td><td class="copilot-none">-</td><td data-order="0.228">$0.23</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="1489" title="GPT-5.2 (High), 12,110 votes">1489</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-openai">GPT-5 mini</td><td>OpenAI</td><td class="copilot-none">-</td><td data-order="0.033">$0.03</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="1432" title="GPT-5 mini (High), 5,497 votes">1432</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-google">Gemini 3.6 Flash</td><td>Google</td><td class="copilot-none">-</td><td data-order="0.075">$0.075†</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1518" title="Gemini 3.6 Flash (High), 10,109 votes">1518</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-google">Gemini 3.1 Pro</td><td>Google</td><td class="copilot-none">-</td><td data-order="0.22">$0.22</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1520" title="Gemini 3.1 Pro Preview, 35,951 votes">1520</td><td class="score-low" data-order="2.52">2.5%</td></tr>
    <tr><td class="model-name family-google">Gemini 3.5 Flash-Lite</td><td>Google</td><td class="copilot-none">-</td><td data-order="0.04">$0.04</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1502" title="Gemini 3.5 Flash-Lite, 9,661 votes">1502</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-google">Gemini 3 Flash</td><td>Google</td><td class="copilot-none">-</td><td data-order="0.06">$0.06</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1506" title="Gemini 3 Flash, 6,548 votes">1506</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-xai">Grok 4.5</td><td>xAI</td><td class="copilot-standard">✓</td><td data-order="0.16">$0.16</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1514" title="Grok 4.5, 10,840 votes">1514</td><td class="score-low" data-order="8.59">8.6%</td></tr>
    <tr><td class="model-name family-deepseek">DeepSeek V4 Pro 0813</td><td>DeepSeek</td><td class="copilot-none">-</td><td data-order="0.1056">$0.106*</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1503" title="DeepSeek-V4-Pro (High, 20260813), 2,739 votes">1503</td><td class="score-low" data-order="14.14">14.1%</td></tr>
    <tr><td class="model-name family-meta">Muse Spark 1.2</td><td>Meta</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="not-tested" data-order="-1">not tested</td><td class="score-high" data-order="1541" title="Muse Spark 1.2 (xHigh), 4,703 votes">1541</td><td class="score-low" data-order="6.06">6.1%</td></tr>
    <tr><td class="model-name family-zhipu">GLM-5.3</td><td>Zhipu</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1523" title="GLM-5.3 (Max), 8,144 votes">1523</td><td class="score-mid" data-order="38.89">38.9%</td></tr>
    <tr><td class="model-name family-zhipu">GLM-5.2</td><td>Zhipu</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1516" title="GLM-5.2 (Max), 14,291 votes">1516</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-zhipu">GLM-5</td><td>Zhipu</td><td class="copilot-none">-</td><td data-order="0.05">$0.05</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="1498" title="GLM-5, 7,519 votes">1498</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-zhipu">GLM-4.7</td><td>Zhipu</td><td class="copilot-none">-</td><td data-order="0.05">$0.05</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="1484" title="GLM-4.7, 2,472 votes">1484</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-moonshot">Kimi K2.5</td><td>Moonshot</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="1505" title="Kimi K2.5 (Instant), 1,864 votes">1505</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-minimax">MiniMax M3</td><td>Minimax</td><td class="copilot-none">-</td><td data-order="99">-</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="1491" title="MiniMax-M3, 21,489 votes">1491</td><td class="score-low" data-order="1.01">1.0%</td></tr>
    <tr><td class="model-name family-minimax">MiniMax M2.5</td><td>Minimax</td><td class="copilot-none">-</td><td data-order="0.07">$0.07</td><td class="not-tested" data-order="-1">not tested</td><td class="score-low" data-order="1446" title="MiniMax-M2.5, 11,225 votes">1446</td><td class="not-tested" data-order="-1">not tested</td></tr>
    <tr><td class="model-name family-anthropic">Claude Fable 5.2</td><td>Anthropic</td><td class="copilot-standard">✓</td><td data-order="0.8">$0.80</td><td class="score-high" data-order="84.9">84.9</td><td class="score-mid" data-order="1525" title="Claude Fable 5.2 (Max), 958 votes">1525</td><td class="score-high" data-order="65.15">65.2%</td></tr>
    <tr><td class="model-name family-openai">GPT-6.2 Astra</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.8">$0.80</td><td class="score-high" data-order="84.9">84.9</td><td class="score-mid" data-order="1516" title="GPT-6.2 Astra (Max), 1,173 votes">1516</td><td class="score-high" data-order="63.13">63.1%</td></tr>
    <tr><td class="model-name family-openai">GPT-6.2 Sol</td><td>OpenAI</td><td class="copilot-standard">✓</td><td data-order="0.2">$0.20</td><td class="score-high" data-order="80.3">80.3</td><td class="score-mid" data-order="1514" title="GPT-6.2 Sol (Max), 1,298 votes">1514</td><td class="score-high" data-order="60.61">60.6%</td></tr>
    <tr><td class="model-name family-google">Gemini 4 Neon</td><td>Google</td><td class="copilot-standard">✓</td><td data-order="0.3">$0.30</td><td class="score-high" data-order="87.4">87.4</td><td class="score-high" data-order="1558" title="Gemini 4 Neon (High), 1,320 votes">1558</td><td class="score-high" data-order="61.62">61.6%</td></tr>
    <tr><td class="model-name family-google">Gemini 4 Carbon</td><td>Google</td><td class="copilot-standard">✓</td><td data-order="0.4">$0.40</td><td class="score-high" data-order="83.3">83.3</td><td class="score-high" data-order="1567" title="Gemini 4 Carbon (High), 1,059 votes">1567</td><td class="score-high" data-order="63.13">63.1%</td></tr>
    <tr><td class="model-name family-google">Gemini 4 Hydrogen</td><td>Google</td><td class="copilot-standard">✓</td><td data-order="0.15">$0.15</td><td class="score-mid" data-order="77.0">77.0</td><td class="score-mid" data-order="1514" title="Gemini 4 Hydrogen (High), 1,075 votes">1514</td><td class="score-mid" data-order="54.04">54.0%</td></tr>
    <tr><td class="model-name family-alibaba">Qwen4 Max</td><td>Alibaba</td><td class="copilot-none">-</td><td data-order="0.12">$0.12</td><td class="score-mid" data-order="73.1">73.1</td><td class="not-tested" data-order="-1">not tested</td><td class="score-mid" data-order="48.48">48.5%</td></tr>
  </tbody>
</table>

## Column guide

| Column | What it means |
|--------|---------------|
| **Copilot** | Available in GitHub Copilot (✓ = listed, - = not listed). Copilot usage is billed in AI credits based on tokens used. |
| **$/task** | Estimated direct-API cost for 50K input + 10K output tokens; it is not a Copilot bill estimate. |
| **LiveBench 2.0** | Weighted overall score (0-100) across seven suites: long agentic work, coding, design, browser use, data analysis, research and reasoning. Release 2026-11-06 ([source](https://livebench.ai/)). LiveBench refreshed its tasks in this release and every model was rescored, so most scores are a point or two lower than last month's. Not comparable with the old LiveBench 1 scores this page showed until October. |
| **Arena Code** | Rating from blind human votes on coding prompts, with Arena's default style control. Published November 22, 2026 ([source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)). Where Arena lists several effort settings for a model, the highest-rated one is shown; hover a score to see which, and how many votes it has. Current models sit between about 1490 and 1550, and the 95% confidence intervals are roughly ±6 to ±18 points, so many neighbouring models are statistically tied. |
| **Terminal-Bench** | % of Terminal-Bench 4.0 tasks completed: real jobs done in a terminal, such as building software, fixing a broken environment or training a small model. Vals.ai runs every model through the same agent (mini-SWE-agent), so the scores are comparable. Updated November 19, 2026 ([source](https://www.vals.ai/benchmarks/terminal-bench-4)). Where Vals tested more than one effort setting or build, the best is shown. |

*DeepSeek V4.1 Flash and V4 Pro have peak and off-peak rates; this estimate uses peak pricing. Arena's DeepSeek V4.1 Flash score is for the September 10 build, LiveBench's for the October 17 build. †Gemini 3.6/3.8 Flash promotional API pricing runs through Dec 31, 2026; after that it doubles to $0.15/task. ‡GPT-5.6 Sol's $0.40 was a promotional rate that ended Nov 30, 2026, and OpenAI hasn't published the new one. Gemini 4 Argon and 4 Carbon are shown at their full prices; their promotions also ended Nov 30. GPT-6.2 Astra and Sol cost more for prompts over 272K tokens, and Claude Haiku 5.5's $0.01 applies to prompts up to 100K tokens. Qwen4 Max uses Alibaba's international (Singapore) price. Gemini 2.5 Pro and 2.5 Flash have been removed: Google shuts them down on Dec 1, 2026 and will route their requests to Gemini 3.8 Flash and 3.5 Flash-Lite.*

Terminal-Bench replaces the SWE-bench Verified column this month. SWE-bench's standardized runs stopped in February 2026, so no current model had a score. Aider's archived results have gone too, as its leaderboard hasn't changed since October 2025. The [benchmarks page](/ai-coding-guide/benchmarks/) has the LiveBench per-suite scores, ProgramBench and the Artificial Analysis Coding Agent Index.

<div class="source-box">
<strong>Data sources:</strong> 
<a href="https://livebench.ai/">LiveBench 2.0</a> (release 2026-11-06) ·
<a href="https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset">Arena Code</a> (published Nov 22, 2026) ·
<a href="https://www.vals.ai/benchmarks/terminal-bench-4">Terminal-Bench 4.0 on Vals.ai</a> (updated Nov 19, 2026) ·
<a href="https://programbench.com/">ProgramBench</a> (leaderboard updated Oct 22, 2026) ·
<a href="https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing">GitHub Copilot</a> (AI credit billing since Jun 2026)<br>
<strong>API pricing:</strong> 
<a href="https://platform.claude.com/docs/en/about-claude/pricing">Anthropic</a> · 
<a href="https://developers.openai.com/api/docs/pricing">OpenAI</a> · 
<a href="https://aistudio.google.com/docs/pricing">Google</a> · 
<a href="https://api-docs.deepseek.com/quick_start/pricing">DeepSeek</a> · 
<a href="https://docs.x.ai/docs/models">xAI</a> · 
<a href="https://open.bigmodel.cn/pricing">Zhipu (GLM)</a>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/datatables/1.10.21/js/jquery.dataTables.min.js"></script>
<script>
jQuery.noConflict();
jQuery(document).ready(function($) {
  var table = $('#model-table').DataTable({
    pageLength: parseInt($('#model-count').val()) || 25,
    order: [[4, 'desc'], [5, 'desc']],
    language: {
      search: "🔍",
      lengthMenu: "Show _MENU_ models",
      info: "Showing _START_ to _END_ of _TOTAL_ models",
      infoEmpty: "No models found",
      infoFiltered: "(filtered from _MAX_ total)"
    },
    dom: 'rtip' // Remove default dropdown and search box
  });

  // Update table when dropdown changes
  $('#model-count').on('change', function() {
    var newLength = parseInt($(this).val());
    table.page.len(newLength).draw();
  });

  // Update table when search box changes
  $('#model-search').on('keyup', function() {
    table.search($(this).val()).draw();
  });

  $('.filter-btn').on('click', function() {
    $('.filter-btn').removeClass('active');
    $(this).addClass('active');
    var filter = $(this).data('filter');

    // Clear all filters first
    table.search('').columns().search('').draw();

    // Apply new filter
    if (filter === '') {
      // "All models" - already cleared above
    } else if (filter === 'copilot-available') {
      table.column(2).search('^✓$', true, false).draw();
    } else {
      // Family filter (Anthropic, OpenAI, Google)
      table.column(1).search('^' + filter + '$', true, false).draw();
    }
  });
});
</script>
