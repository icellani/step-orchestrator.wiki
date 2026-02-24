<p data-start="197" data-end="382"><strong data-start="197" data-end="208">Status:</strong> Draft<br data-start="214" data-end="217">
<strong data-start="217" data-end="228">Author:</strong> Igor Cellani<br data-start="241" data-end="244">
<strong data-start="244" data-end="256">Created:</strong> 2026-02-24<br data-start="267" data-end="270">
<strong data-start="270" data-end="289">Target Version:</strong> v0.2.0+<br data-start="297" data-end="300">
<strong data-start="300" data-end="323">Related Components:</strong> Diagnostics, Governance, Change Automation, REST Invoker</p>
<hr data-start="384" data-end="387">
<h1 data-start="389" data-end="401">1. Summary</h1>
<p data-start="403" data-end="539">This RFC proposes the introduction of an <strong data-start="444" data-end="476">Intelligent Monitoring Model</strong> for the STEP Orchestrator MCP (Model Context Protocol) server.</p>
<p data-start="541" data-end="665">The objective is to move from basic REST latency probing to a structured, multi-signal <strong data-start="628" data-end="653">Health Scoring System</strong> focused on:</p>
<ul data-start="667" data-end="767">
<li data-start="667" data-end="690">
<p data-start="669" data-end="690">Event Processors (EP)</p>
</li>
<li data-start="691" data-end="729">
<p data-start="693" data-end="729">Outbound Integration Endpoints (OEP)</p>
</li>
<li data-start="730" data-end="767">
<p data-start="732" data-end="767">Inbound Integration Endpoints (IEP)</p>
</li>
</ul>
<p data-start="769" data-end="795">The monitoring model will:</p>
<ul data-start="797" data-end="1052">
<li data-start="797" data-end="831">
<p data-start="799" data-end="831">Produce a <strong data-start="809" data-end="831">0–100 health score</strong></p>
</li>
<li data-start="832" data-end="883">
<p data-start="834" data-end="883">Classify system state as <strong data-start="859" data-end="883">Green / Yellow / Red</strong></p>
</li>
<li data-start="884" data-end="930">
<p data-start="886" data-end="930">Detect workload anomalies and backlog growth</p>
</li>
<li data-start="931" data-end="973">
<p data-start="933" data-end="973">Automatically adjust QPS (auto-throttle)</p>
</li>
<li data-start="974" data-end="1018">
<p data-start="976" data-end="1018">Act as a safety gate for change automation</p>
</li>
<li data-start="1019" data-end="1052">
<p data-start="1021" data-end="1052">Provide explainable diagnostics</p>
</li>
</ul>
<p data-start="1054" data-end="1143">This system is SaaS-first and does not rely on infrastructure-level metrics (CPU/memory).</p>
<hr data-start="1145" data-end="1148">
<h1 data-start="1150" data-end="1165">2. Motivation</h1>
<p data-start="1167" data-end="1323">STEP REST API v2 does not expose infrastructure-level health metrics. However, it does expose operational signals that can be used to infer platform health:</p>
<ul data-start="1325" data-end="1489">
<li data-start="1325" data-end="1365">
<p data-start="1327" data-end="1365">Event processor status and queue depth</p>
</li>
<li data-start="1366" data-end="1413">
<p data-start="1368" data-end="1413">Integration endpoint status and queue backlog</p>
</li>
<li data-start="1414" data-end="1452">
<p data-start="1416" data-end="1452">Background process execution reports</p>
</li>
<li data-start="1453" data-end="1489">
<p data-start="1455" data-end="1489">HTTP error and rate-limit behavior</p>
</li>
</ul>
<p data-start="1491" data-end="1573">The current monitoring approach relies primarily on latency and HTTP status codes.</p>
<p data-start="1575" data-end="1648">This RFC formalizes a more intelligent, risk-aware monitoring model that:</p>
<ul data-start="1650" data-end="1784">
<li data-start="1650" data-end="1678">
<p data-start="1652" data-end="1678">Detects degradation trends</p>
</li>
<li data-start="1679" data-end="1712">
<p data-start="1681" data-end="1712">Prevents unsafe bulk automation</p>
</li>
<li data-start="1713" data-end="1741">
<p data-start="1715" data-end="1741">Enables dynamic throttling</p>
</li>
<li data-start="1742" data-end="1784">
<p data-start="1744" data-end="1784">Surfaces actionable operational insights</p>
</li>
</ul>
<hr data-start="1786" data-end="1789">
<h1 data-start="1791" data-end="1801">3. Goals</h1>
<ul data-start="1803" data-end="2074">
<li data-start="1803" data-end="1849">
<p data-start="1805" data-end="1849">Provide a deterministic Health Score (0–100)</p>
</li>
<li data-start="1850" data-end="1891">
<p data-start="1852" data-end="1891">Aggregate signals from EP, OEP, and IEP</p>
</li>
<li data-start="1892" data-end="1922">
<p data-start="1894" data-end="1922">Detect backlog growth trends</p>
</li>
<li data-start="1923" data-end="1950">
<p data-start="1925" data-end="1950">Provide hard safety gates</p>
</li>
<li data-start="1951" data-end="1991">
<p data-start="1953" data-end="1991">Enable explainable automation blocking</p>
</li>
<li data-start="1992" data-end="2021">
<p data-start="1994" data-end="2021">Maintain SaaS compatibility</p>
</li>
<li data-start="2022" data-end="2074">
<p data-start="2024" data-end="2074">Avoid dependency on external observability systems</p>
</li>
</ul>
<hr data-start="2076" data-end="2079">
<h1 data-start="2081" data-end="2095">4. Non-Goals</h1>
<ul data-start="2097" data-end="2230">
<li data-start="2097" data-end="2132">
<p data-start="2099" data-end="2132">Replace infrastructure monitoring</p>
</li>
<li data-start="2133" data-end="2172">
<p data-start="2135" data-end="2172">Replace STEP Admin Portal diagnostics</p>
</li>
<li data-start="2173" data-end="2202">
<p data-start="2175" data-end="2202">Provide distributed tracing</p>
</li>
<li data-start="2203" data-end="2230">
<p data-start="2205" data-end="2230">Predict failures using ML</p>
</li>
</ul>
<hr data-start="2232" data-end="2235">
<h1 data-start="2237" data-end="2263">5. Architecture Overview</h1>
<pre class="overflow-visible! px-0!" data-start="2265" data-end="2598"><div class="w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>REST Collectors (EP/OEP/IEP)</span><br><span>        │</span><br><span>        ▼</span><br><span>Snapshot Store (file/SQLite)</span><br><span>        │</span><br><span>        ▼</span><br><span>Scoring Engine</span><br><span>        │</span><br><span>        ▼</span><br><span>Aggregation Engine</span><br><span>        │</span><br><span>        ▼</span><br><span>Health Score + State</span><br><span>        │</span><br><span>        ├── MCP Tools (diagnostics.health_*)</span><br><span>        ├── Governance Policy Gate</span><br><span>        └── Auto-Throttle (QPS Adjustment)</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2600" data-end="2603">
<h1 data-start="2605" data-end="2628">6. Health Score Model</h1>
<h2 data-start="2630" data-end="2657">6.1 Global Score Formula</h2>
<pre class="overflow-visible! px-0!" data-start="2659" data-end="2740"><div class="w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>GlobalScore =</span><br><span>  0.40 * EP_score +</span><br><span>  0.35 * OEP_score +</span><br><span>  0.25 * IEP_score</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="2742" data-end="2754">Range: 0–100</p>
<hr data-start="2756" data-end="2759">
<h2 data-start="2761" data-end="2788">6.2 State Classification</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Score Range | State
-- | --
85–100 | Green
70–84 | Yellow
< 70 | Red

</div></div>
<p data-start="5244" data-end="5276">Red blocks all change execution.</p>
<hr data-start="5278" data-end="5281">
<h1 data-start="5283" data-end="5298">11. MCP Tools</h1>
<h2 data-start="5300" data-end="5334">11.1 diagnostics.health_summary</h2>
<p data-start="5336" data-end="5344">Returns:</p>
<ul data-start="5346" data-end="5442">
<li data-start="5346" data-end="5360">
<p data-start="5348" data-end="5360">Global score</p>
</li>
<li data-start="5361" data-end="5380">
<p data-start="5363" data-end="5380">EP/OEP/IEP scores</p>
</li>
<li data-start="5381" data-end="5395">
<p data-start="5383" data-end="5395">Health state</p>
</li>
<li data-start="5396" data-end="5408">
<p data-start="5398" data-end="5408">Top issues</p>
</li>
<li data-start="5409" data-end="5426">
<p data-start="5411" data-end="5426">Recommendations</p>
</li>
<li data-start="5427" data-end="5442">
<p data-start="5429" data-end="5442">Suggested QPS</p>
</li>
</ul>
<hr data-start="5444" data-end="5447">
<h2 data-start="5449" data-end="5482">11.2 diagnostics.health_trends</h2>
<p data-start="5484" data-end="5492">Returns:</p>
<ul data-start="5494" data-end="5552">
<li data-start="5494" data-end="5507">
<p data-start="5496" data-end="5507">p95 latency</p>
</li>
<li data-start="5508" data-end="5518">
<p data-start="5510" data-end="5518">429 rate</p>
</li>
<li data-start="5519" data-end="5529">
<p data-start="5521" data-end="5529">5xx rate</p>
</li>
<li data-start="5530" data-end="5552">
<p data-start="5532" data-end="5552">Queue backlog trends</p>
</li>
</ul>
<hr data-start="5554" data-end="5557">
<h2 data-start="5559" data-end="5592">11.3 diagnostics.top_offenders</h2>
<p data-start="5594" data-end="5605">Filters by:</p>
<ul data-start="5607" data-end="5623">
<li data-start="5607" data-end="5611">
<p data-start="5609" data-end="5611">EP</p>
</li>
<li data-start="5612" data-end="5617">
<p data-start="5614" data-end="5617">OEP</p>
</li>
<li data-start="5618" data-end="5623">
<p data-start="5620" data-end="5623">IEP</p>
</li>
</ul>
<p data-start="5625" data-end="5634">Sorts by:</p>
<ul data-start="5636" data-end="5675">
<li data-start="5636" data-end="5652">
<p data-start="5638" data-end="5652">unread backlog</p>
</li>
<li data-start="5653" data-end="5665">
<p data-start="5655" data-end="5665">error rate</p>
</li>
<li data-start="5666" data-end="5675">
<p data-start="5668" data-end="5675">latency</p>
</li>
</ul>
<hr data-start="5677" data-end="5680">
<h1 data-start="5682" data-end="5700">12. Data Storage</h1>
<p data-start="5702" data-end="5722">Snapshots stored as:</p>
<ul data-start="5724" data-end="5771">
<li data-start="5724" data-end="5742">
<p data-start="5726" data-end="5742">File mode: JSONL</p>
</li>
<li data-start="5743" data-end="5771">
<p data-start="5745" data-end="5771">SQLite mode: indexed table</p>
</li>
</ul>
<p data-start="5773" data-end="5788">Stored metrics:</p>
<ul data-start="5790" data-end="5872">
<li data-start="5790" data-end="5801">
<p data-start="5792" data-end="5801">timestamp</p>
</li>
<li data-start="5802" data-end="5815">
<p data-start="5804" data-end="5815">endpoint ID</p>
</li>
<li data-start="5816" data-end="5831">
<p data-start="5818" data-end="5831">unread events</p>
</li>
<li data-start="5832" data-end="5845">
<p data-start="5834" data-end="5845">error count</p>
</li>
<li data-start="5846" data-end="5859">
<p data-start="5848" data-end="5859">p95 latency</p>
</li>
<li data-start="5860" data-end="5872">
<p data-start="5862" data-end="5872">HTTP stats</p>
</li>
</ul>
<hr data-start="5874" data-end="5877">
<h1 data-start="5879" data-end="5909">13. Observability Philosophy</h1>
<p data-start="5911" data-end="5965">This model does not attempt to monitor infrastructure.</p>
<p data-start="5967" data-end="5987">Instead, it answers:</p>
<blockquote data-start="5989" data-end="6048">
<p data-start="5991" data-end="6048">“Is it operationally safe to automate changes right now?”</p>
</blockquote>
<p data-start="6050" data-end="6117">It prioritizes workload health, backlog growth, and error behavior.</p>
<hr data-start="6119" data-end="6122">
<h1 data-start="6124" data-end="6152">14. Backward Compatibility</h1>
<p data-start="6154" data-end="6199">This feature is additive and does not change:</p>
<ul data-start="6201" data-end="6282">
<li data-start="6201" data-end="6231">
<p data-start="6203" data-end="6231">REST API invocation behavior</p>
</li>
<li data-start="6232" data-end="6253">
<p data-start="6234" data-end="6253">MCP protocol format</p>
</li>
<li data-start="6254" data-end="6282">
<p data-start="6256" data-end="6282">Existing diagnostics tools</p>
</li>
</ul>
<hr data-start="6284" data-end="6287">
<h1 data-start="6289" data-end="6300">15. Risks</h1>
<ul data-start="6302" data-end="6482">
<li data-start="6302" data-end="6353">
<p data-start="6304" data-end="6353">Overly aggressive thresholds may block automation</p>
</li>
<li data-start="6354" data-end="6416">
<p data-start="6356" data-end="6416">Backlog spikes during expected peak hours may require tuning</p>
</li>
<li data-start="6417" data-end="6482">
<p data-start="6419" data-end="6482">Tenants with very high throughput may require custom thresholds</p>
</li>
</ul>
<hr data-start="6484" data-end="6487">
<h1 data-start="6489" data-end="6514">16. Future Enhancements</h1>
<ul data-start="6516" data-end="6676">
<li data-start="6516" data-end="6543">
<p data-start="6518" data-end="6543">Prometheus metrics export</p>
</li>
<li data-start="6544" data-end="6571">
<p data-start="6546" data-end="6571">OpenTelemetry integration</p>
</li>
<li data-start="6572" data-end="6613">
<p data-start="6574" data-end="6613">Adaptive thresholds (baseline learning)</p>
</li>
<li data-start="6614" data-end="6646">
<p data-start="6616" data-end="6646">Per-workspace health isolation</p>
</li>
<li data-start="6647" data-end="6676">
<p data-start="6649" data-end="6676">Predictive backlog modeling</p>
</li>
</ul>
<hr data-start="6678" data-end="6681">
<h1 data-start="6683" data-end="6699">17. Conclusion</h1>
<p data-start="6701" data-end="6819">This RFC introduces a structured, explainable, and SaaS-compatible monitoring intelligence layer to STEP Orchestrator.</p>
<p data-start="6821" data-end="6832">It enables:</p>
<ul data-start="6834" data-end="6933">
<li data-start="6834" data-end="6852">
<p data-start="6836" data-end="6852">Safer automation</p>
</li>
<li data-start="6853" data-end="6876">
<p data-start="6855" data-end="6876">Operational awareness</p>
</li>
<li data-start="6877" data-end="6898">
<p data-start="6879" data-end="6898">Adaptive throttling</p>
</li>
<li data-start="6899" data-end="6933">
<p data-start="6901" data-end="6933">Transparent governance decisions</p>
</li>
</ul>
<p data-start="6935" data-end="7058">The monitoring model transforms STEP Orchestrator from a simple API client into a true control plane for STEP environments.</p>