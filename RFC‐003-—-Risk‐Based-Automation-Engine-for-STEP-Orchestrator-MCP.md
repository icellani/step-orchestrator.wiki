<p data-start="223" data-end="343"><strong data-start="223" data-end="234">Status:</strong> Draft<br data-start="240" data-end="243">
<strong data-start="243" data-end="254">Author:</strong> Igor Cellani<br data-start="267" data-end="270">
<strong data-start="270" data-end="282">Created:</strong> 2026-02-24<br data-start="293" data-end="296">
<strong data-start="296" data-end="315">Target Version:</strong> v0.4.0+<br data-start="323" data-end="326">
<strong data-start="326" data-end="341">Depends On:</strong></p>
<ul data-start="344" data-end="428">
<li data-start="344" data-end="386">
<p data-start="346" data-end="386">RFC-001 (Intelligent Monitoring Model)</p>
</li>
<li data-start="387" data-end="428">
<p data-start="389" data-end="428">RFC-002 (Adaptive Threshold Learning)</p>
</li>
</ul>
<p data-start="430" data-end="527"><strong data-start="430" data-end="453">Related Components:</strong> Change Orchestrator, Governance Engine, Monitoring Engine, Policy Layer</p>
<hr data-start="529" data-end="532">
<h1 data-start="534" data-end="546">1. Summary</h1>
<p data-start="548" data-end="634">This RFC introduces the <strong data-start="572" data-end="611">Risk-Based Automation Engine (RBAE)</strong> for STEP Orchestrator.</p>
<p data-start="636" data-end="777">The objective is to move from binary automation gating (“allowed” vs “blocked”) to a structured, explainable, and risk-aware execution model.</p>
<p data-start="779" data-end="812">The Risk-Based Automation Engine:</p>
<ul data-start="814" data-end="1010">
<li data-start="814" data-end="855">
<p data-start="816" data-end="855">Classifies change plans into risk tiers</p>
</li>
<li data-start="856" data-end="896">
<p data-start="858" data-end="896">Combines risk with system health state</p>
</li>
<li data-start="897" data-end="937">
<p data-start="899" data-end="937">Dynamically adjusts execution strategy</p>
</li>
<li data-start="938" data-end="966">
<p data-start="940" data-end="966">Enforces safety thresholds</p>
</li>
<li data-start="967" data-end="1010">
<p data-start="969" data-end="1010">Produces explainable governance decisions</p>
</li>
</ul>
<p data-start="1012" data-end="1116">This transforms STEP Orchestrator from a simple API executor into a controlled automation control plane.</p>
<hr data-start="1118" data-end="1121">
<h1 data-start="1123" data-end="1138">2. Motivation</h1>
<p data-start="1140" data-end="1190">Not all automation operations carry the same risk.</p>
<p data-start="1192" data-end="1201">Examples:</p>
<ul data-start="1203" data-end="1411">
<li data-start="1203" data-end="1244">
<p data-start="1205" data-end="1244">Updating 10 attribute values → low risk</p>
</li>
<li data-start="1245" data-end="1295">
<p data-start="1247" data-end="1295">Bulk patch of 10,000 products → medium/high risk</p>
</li>
<li data-start="1296" data-end="1353">
<p data-start="1298" data-end="1353">Approve-delete + purge across hierarchy → critical risk</p>
</li>
<li data-start="1354" data-end="1411">
<p data-start="1356" data-end="1411">Triggering workflow transitions in bulk → systemic risk</p>
</li>
</ul>
<p data-start="1413" data-end="1426">Additionally:</p>
<ul data-start="1428" data-end="1521">
<li data-start="1428" data-end="1474">
<p data-start="1430" data-end="1474">A healthy system can tolerate larger changes</p>
</li>
<li data-start="1475" data-end="1521">
<p data-start="1477" data-end="1521">A degraded system should restrict automation</p>
</li>
</ul>
<p data-start="1523" data-end="1567">This RFC formalizes the interaction between:</p>
<ul data-start="1569" data-end="1666">
<li data-start="1569" data-end="1580">
<p data-start="1571" data-end="1580">Plan risk</p>
</li>
<li data-start="1581" data-end="1606">
<p data-start="1583" data-end="1606">System health (RFC-001)</p>
</li>
<li data-start="1607" data-end="1645">
<p data-start="1609" data-end="1645">Adaptive anomaly detection (RFC-002)</p>
</li>
<li data-start="1646" data-end="1666">
<p data-start="1648" data-end="1666">Policy enforcement</p>
</li>
</ul>
<hr data-start="1668" data-end="1671">
<h1 data-start="1673" data-end="1683">3. Goals</h1>
<ul data-start="1685" data-end="1946">
<li data-start="1685" data-end="1727">
<p data-start="1687" data-end="1727">Introduce structured risk classification</p>
</li>
<li data-start="1728" data-end="1760">
<p data-start="1730" data-end="1760">Combine risk with health state</p>
</li>
<li data-start="1761" data-end="1802">
<p data-start="1763" data-end="1802">Dynamically modify execution parameters</p>
</li>
<li data-start="1803" data-end="1852">
<p data-start="1805" data-end="1852">Provide deterministic and explainable decisions</p>
</li>
<li data-start="1853" data-end="1892">
<p data-start="1855" data-end="1892">Prevent unsafe large-scale automation</p>
</li>
<li data-start="1893" data-end="1946">
<p data-start="1895" data-end="1946">Enable gradual degradation instead of full shutdown</p>
</li>
</ul>
<hr data-start="1948" data-end="1951">
<h1 data-start="1953" data-end="1967">4. Non-Goals</h1>
<ul data-start="1969" data-end="2089">
<li data-start="1969" data-end="2009">
<p data-start="1971" data-end="2009">Machine-learning-based risk prediction</p>
</li>
<li data-start="2010" data-end="2042">
<p data-start="2012" data-end="2042">Cross-tenant behavior analysis</p>
</li>
<li data-start="2043" data-end="2089">
<p data-start="2045" data-end="2089">Automatic rollback intelligence (future RFC)</p>
</li>
</ul>
<hr data-start="2091" data-end="2094">
<h1 data-start="2096" data-end="2124">5. High-Level Architecture</h1>
<pre class="overflow-visible! px-0!" data-start="2126" data-end="2379"><div class="w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>ChangeSpec</span><br><span>    │</span><br><span>    ▼</span><br><span>Risk Classifier</span><br><span>    │</span><br><span>    ▼</span><br><span>Health Evaluation (RFC-001 + RFC-002)</span><br><span>    │</span><br><span>    ▼</span><br><span>Risk-Health Matrix</span><br><span>    │</span><br><span>    ├── Allow (Full Speed)</span><br><span>    ├── Allow (Throttled)</span><br><span>    ├── Allow (Manual Approval Required)</span><br><span>    └── Block</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2381" data-end="2384">
<h1 data-start="2386" data-end="2416">6. Risk Classification Model</h1>
<p data-start="2418" data-end="2468">Every change plan receives a computed <code data-start="2456" data-end="2467">RiskLevel</code>.</p>
<h2 data-start="2470" data-end="2488">6.1 Risk Levels</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Level | Description
-- | --
Low | Minimal operational impact
Medium | Moderate impact or bulk operation
High | Large-scale changes or lifecycle operations
Critical | Destructive or systemic impact

</div></div>
<hr data-start="6602" data-end="6605">
<h1 data-start="6607" data-end="6632">16. Future Enhancements</h1>
<ul data-start="6634" data-end="6802">
<li data-start="6634" data-end="6663">
<p data-start="6636" data-end="6663">Dynamic concurrency scaling</p>
</li>
<li data-start="6664" data-end="6709">
<p data-start="6666" data-end="6709">Simulation mode (dry-run impact estimation)</p>
</li>
<li data-start="6710" data-end="6740">
<p data-start="6712" data-end="6740">Change blast-radius modeling</p>
</li>
<li data-start="6741" data-end="6772">
<p data-start="6743" data-end="6772">Workflow-aware risk weighting</p>
</li>
<li data-start="6773" data-end="6802">
<p data-start="6775" data-end="6802">Partial rollback automation</p>
</li>
</ul>
<hr data-start="6804" data-end="6807">
<h1 data-start="6809" data-end="6825">17. Conclusion</h1>
<p data-start="6827" data-end="6913">The Risk-Based Automation Engine completes the STEP Orchestrator control plane vision.</p>
<p data-start="6915" data-end="6929">Combined with:</p>
<ul data-start="6931" data-end="7005">
<li data-start="6931" data-end="6965">
<p data-start="6933" data-end="6965">RFC-001 (Intelligent Monitoring)</p>
</li>
<li data-start="6966" data-end="7005">
<p data-start="6968" data-end="7005">RFC-002 (Adaptive Threshold Learning)</p>
</li>
</ul>
<p data-start="7007" data-end="7024">This RFC enables:</p>
<ul data-start="7026" data-end="7153">
<li data-start="7026" data-end="7052">
<p data-start="7028" data-end="7052">Safe automation at scale</p>
</li>
<li data-start="7053" data-end="7075">
<p data-start="7055" data-end="7075">Risk-aware execution</p>
</li>
<li data-start="7076" data-end="7096">
<p data-start="7078" data-end="7096">Dynamic throttling</p>
</li>
<li data-start="7097" data-end="7123">
<p data-start="7099" data-end="7123">Deterministic governance</p>
</li>
<li data-start="7124" data-end="7153">
<p data-start="7126" data-end="7153">Transparent decision making</p>
</li>
</ul>
<p data-start="7155" data-end="7246">STEP Orchestrator evolves from API executor to a true enterprise-grade automation governor.</p>
