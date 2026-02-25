<p data-start="202" data-end="439"><strong data-start="202" data-end="213">Status:</strong> Draft<br data-start="219" data-end="222">
<strong data-start="222" data-end="233">Author:</strong> Igor Cellani<br data-start="246" data-end="249">
<strong data-start="249" data-end="261">Created:</strong> 2026-02-24<br data-start="272" data-end="275">
<strong data-start="275" data-end="294">Target Version:</strong> v0.3.0+<br data-start="302" data-end="305">
<strong data-start="305" data-end="320">Depends On:</strong> RFC-001 (Intelligent Monitoring Model)<br data-start="359" data-end="362">
<strong data-start="362" data-end="385">Related Components:</strong> Monitoring Engine, Governance Policy, Auto-Throttle</p>
<hr data-start="441" data-end="444">
<h1 data-start="446" data-end="458">1. Summary</h1>
<p data-start="460" data-end="566">This RFC introduces <strong data-start="480" data-end="511">Adaptive Threshold Learning</strong> to the STEP Orchestrator Intelligent Monitoring Model.</p>
<p data-start="568" data-end="674">Instead of relying solely on static thresholds (e.g., unread events &gt; 10,000 = degraded), the system will:</p>
<ul data-start="676" data-end="857">
<li data-start="676" data-end="711">
<p data-start="678" data-end="711">Learn baseline behavior over time</p>
</li>
<li data-start="712" data-end="759">
<p data-start="714" data-end="759">Detect anomalies relative to historical norms</p>
</li>
<li data-start="760" data-end="791">
<p data-start="762" data-end="791">Adjust thresholds dynamically</p>
</li>
<li data-start="792" data-end="857">
<p data-start="794" data-end="857">Improve signal accuracy across tenants with different workloads</p>
</li>
</ul>
<p data-start="859" data-end="953">This feature enhances RFC-001 by making health scoring context-aware and environment-specific.</p>
<hr data-start="955" data-end="958">
<h1 data-start="960" data-end="975">2. Motivation</h1>
<p data-start="977" data-end="1027">Static thresholds are simple but insufficient for:</p>
<ul data-start="1029" data-end="1164">
<li data-start="1029" data-end="1050">
<p data-start="1031" data-end="1050">High-volume tenants</p>
</li>
<li data-start="1051" data-end="1083">
<p data-start="1053" data-end="1083">Seasonal workload fluctuations</p>
</li>
<li data-start="1084" data-end="1119">
<p data-start="1086" data-end="1119">Burst-driven inbound integrations</p>
</li>
<li data-start="1120" data-end="1164">
<p data-start="1122" data-end="1164">Tenants with expected large queue backlogs</p>
</li>
</ul>
<p data-start="1166" data-end="1178">For example:</p>
<ul data-start="1180" data-end="1288">
<li data-start="1180" data-end="1238">
<p data-start="1182" data-end="1238">5,000 unread events might be critical in one environment</p>
</li>
<li data-start="1239" data-end="1288">
<p data-start="1241" data-end="1288">50,000 unread events might be normal in another</p>
</li>
</ul>
<p data-start="1290" data-end="1343">Adaptive Threshold Learning allows the MCP to detect:</p>
<blockquote data-start="1345" data-end="1414">
<p data-start="1347" data-end="1414">“Abnormal relative to baseline” rather than “exceeds fixed number.”</p>
</blockquote>
<hr data-start="1416" data-end="1419">
<h1 data-start="1421" data-end="1431">3. Goals</h1>
<ul data-start="1433" data-end="1605">
<li data-start="1433" data-end="1470">
<p data-start="1435" data-end="1470">Learn baseline metrics per endpoint</p>
</li>
<li data-start="1471" data-end="1516">
<p data-start="1473" data-end="1516">Detect statistically significant deviations</p>
</li>
<li data-start="1517" data-end="1541">
<p data-start="1519" data-end="1541">Reduce false positives</p>
</li>
<li data-start="1542" data-end="1579">
<p data-start="1544" data-end="1579">Improve automation gating precision</p>
</li>
<li data-start="1580" data-end="1605">
<p data-start="1582" data-end="1605">Maintain explainability</p>
</li>
</ul>
<hr data-start="1607" data-end="1610">
<h1 data-start="1612" data-end="1626">4. Non-Goals</h1>
<ul data-start="1628" data-end="1729">
<li data-start="1628" data-end="1653">
<p data-start="1630" data-end="1653">Machine learning models</p>
</li>
<li data-start="1654" data-end="1671">
<p data-start="1656" data-end="1671">Neural networks</p>
</li>
<li data-start="1672" data-end="1699">
<p data-start="1674" data-end="1699">Cross-tenant data sharing</p>
</li>
<li data-start="1700" data-end="1729">
<p data-start="1702" data-end="1729">Predictive failure modeling</p>
</li>
</ul>
<p data-start="1731" data-end="1784">This is deterministic statistical adaptation, not AI.</p>
<hr data-start="1786" data-end="1789">
<h1 data-start="1791" data-end="1819">5. High-Level Architecture</h1>
<pre class="overflow-visible! px-0!" data-start="1821" data-end="2011"><div class="w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>Snapshots Store</span><br><span>      │</span><br><span>      ▼</span><br><span>Baseline Analyzer</span><br><span>      │</span><br><span>      ▼</span><br><span>Dynamic Threshold Engine</span><br><span>      │</span><br><span>      ▼</span><br><span>Scoring Adjustment Layer</span><br><span>      │</span><br><span>      ▼</span><br><span>Health Score (RFC-001)</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2013" data-end="2016">
<h1 data-start="2018" data-end="2046">6. Baseline Learning Model</h1>
<h2 data-start="2048" data-end="2066">6.1 Data Window</h2>
<p data-start="2068" data-end="2095">Baseline is computed using:</p>
<ul data-start="2097" data-end="2236">
<li data-start="2097" data-end="2131">
<p data-start="2099" data-end="2131">Rolling window (default: 7 days)</p>
</li>
<li data-start="2132" data-end="2175">
<p data-start="2134" data-end="2175">Sliding window minimum: 24 hours required</p>
</li>
<li data-start="2176" data-end="2236">
<p data-start="2178" data-end="2195">Configurable via:</p>
<ul data-start="2198" data-end="2236">
<li data-start="2198" data-end="2236">
<p data-start="2200" data-end="2236">MONITORING_BASELINE_DAYS (default 7)</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2238" data-end="2241">
<h2 data-start="2243" data-end="2288">6.2 Metrics Eligible for Adaptive Learning</h2>
<p data-start="2290" data-end="2303">Per endpoint:</p>
<ul data-start="2305" data-end="2376">
<li data-start="2305" data-end="2327">
<p data-start="2307" data-end="2327">Unread event backlog</p>
</li>
<li data-start="2328" data-end="2340">
<p data-start="2330" data-end="2340">Error rate</p>
</li>
<li data-start="2341" data-end="2354">
<p data-start="2343" data-end="2354">P95 latency</p>
</li>
<li data-start="2355" data-end="2365">
<p data-start="2357" data-end="2365">429 rate</p>
</li>
<li data-start="2366" data-end="2376">
<p data-start="2368" data-end="2376">5xx rate</p>
</li>
</ul>
<hr data-start="2378" data-end="2381">
<h1 data-start="2383" data-end="2405">7. Statistical Model</h1>
<p data-start="2407" data-end="2445">Adaptive thresholds are derived using:</p>
<h2 data-start="2447" data-end="2472">7.1 Moving Average (μ)</h2>
<p data-start="2474" data-end="2500">Mean over baseline window.</p>
<h2 data-start="2502" data-end="2531">7.2 Standard Deviation (σ)</h2>
<p data-start="2533" data-end="2563">Measure of expected variation.</p>
<hr data-start="2565" data-end="2568">
<h2 data-start="2570" data-end="2602">7.3 Dynamic Threshold Formula</h2>
<p data-start="2604" data-end="2620">For each metric:</p>
<pre class="overflow-visible! px-0!" data-start="2622" data-end="2672"><div class="w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>DynamicThreshold = μ + (k × σ)</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="2674" data-end="2680">Where:</p>
<ul data-start="2682" data-end="2763">
<li data-start="2682" data-end="2720">
<p data-start="2684" data-end="2720">k = sensitivity factor (default 2.5)</p>
</li>
<li data-start="2721" data-end="2763">
<p data-start="2723" data-end="2763">Configurable via MONITORING_SIGMA_FACTOR</p>
</li>
</ul>
<hr data-start="2765" data-end="2768">
<h2 data-start="2770" data-end="2801">7.4 Anomaly Detection Levels</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Deviation from μ | State Impact
-- | --
< 1σ | Normal
1σ–2σ | Warning
2σ–3σ | Degraded
> 3σ | Critical

</div></div>
<hr data-start="6121" data-end="6124">
<h1 data-start="6126" data-end="6154">20. Backward Compatibility</h1>
<ul data-start="6156" data-end="6263">
<li data-start="6156" data-end="6187">
<p data-start="6158" data-end="6187">Fully compatible with RFC-001</p>
</li>
<li data-start="6188" data-end="6231">
<p data-start="6190" data-end="6231">Static thresholds remain default fallback</p>
</li>
<li data-start="6232" data-end="6263">
<p data-start="6234" data-end="6263">Adaptive mode can be disabled</p>
</li>
</ul>
<hr data-start="6265" data-end="6268">
<h1 data-start="6270" data-end="6295">21. Future Enhancements</h1>
<ul data-start="6297" data-end="6457">
<li data-start="6297" data-end="6343">
<p data-start="6299" data-end="6343">Seasonal baseline segmentation (hour-of-day)</p>
</li>
<li data-start="6344" data-end="6380">
<p data-start="6346" data-end="6380">Separate weekday/weekend baselines</p>
</li>
<li data-start="6381" data-end="6427">
<p data-start="6383" data-end="6427">Endpoint grouping (critical vs non-critical)</p>
</li>
<li data-start="6428" data-end="6457">
<p data-start="6430" data-end="6457">Predictive backlog modeling</p>
</li>
</ul>
<hr data-start="6459" data-end="6462">
<h1 data-start="6464" data-end="6480">22. Conclusion</h1>
<p data-start="6482" data-end="6617">Adaptive Threshold Learning transforms STEP Orchestrator monitoring from static rule-based detection into a statistically aware system.</p>
<p data-start="6619" data-end="6630">It enables:</p>
<ul data-start="6632" data-end="6747">
<li data-start="6632" data-end="6662">
<p data-start="6634" data-end="6662">Tenant-specific intelligence</p>
</li>
<li data-start="6663" data-end="6688">
<p data-start="6665" data-end="6688">Reduced false positives</p>
</li>
<li data-start="6689" data-end="6715">
<p data-start="6691" data-end="6715">Better automation gating</p>
</li>
<li data-start="6716" data-end="6747">
<p data-start="6718" data-end="6747">Transparent anomaly detection</p>
</li>
</ul>
<p data-start="6749" data-end="6883">This RFC represents a controlled evolution toward intelligent operational governance while preserving deterministic safety guarantees.</p>