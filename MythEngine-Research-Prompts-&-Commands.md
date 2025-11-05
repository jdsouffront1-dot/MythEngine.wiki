
<p>This page collects <strong>research patterns, analytical prompts, and command templates</strong> for exploring MythEngine’s datasets and coherence fields.<br>
It is both a <strong>technical guide</strong> and a <strong>thinking framework</strong> — designed for developers, physicists, data scientists, and cognitive researchers who want to experiment with coherence dynamics.</p>
<p>Each prompt is self-contained. You can run it, modify parameters, and observe emergent behaviors across phases.</p>
<hr>
<h2>🔹 PowerShell Quick Commands</h2>
<h3>✅ Phase Automation</h3>
<pre><code class="language-powershell"># Run any phase and save log
$phase = "phase29"
python ".\$phase.ps1" *&gt;&amp;1 | Tee-Object -FilePath "data\$phase_run.log"

# Check completion
Get-Content "data\$phase_run.log" | Select-String "complete"
</code></pre>
<h3>🔁 Recursive Phase Linking</h3>
<pre><code class="language-powershell"># Use previous phase output as input automatically
$prev = "phase29_summary.csv"
$next = "phase30_temporal_stability.py"
Copy-Item "data\$prev" "data\input_summary.csv"
python ".\$next"
</code></pre>
<h3>⚙️ Diagnostics</h3>
<pre><code class="language-powershell"># View available metrics and summaries
Get-ChildItem data -Filter "phase*_summary.csv" | Sort-Object LastWriteTime -Descending

# Extract key values
Get-Content data\phase30_run_fixed.log | Select-String -Pattern "TSI|CRI|complete"
</code></pre>
<hr>
<h2>🔹 Python Exploratory Commands</h2>
<h3>📊 Basic Coherence Analysis</h3>
<pre><code class="language-python">import pandas as pd, numpy as np
df = pd.read_csv("data/metrics.csv")
coherence = df['coherence']
epsilon = df['epsilon']

# Compute base coherence metrics
mean_coh = coherence.mean()
entropy = np.std(epsilon)
phi_flux = np.corrcoef(coherence[:-1], coherence[1:])[0,1]

print(f"Φ mean={mean_coh:.4f}, ε entropy={entropy:.4f}, Flux={phi_flux:.4f}")
</code></pre>
<h3>🧭 Coherence–Entropy Phase Map</h3>
<pre><code class="language-python">import matplotlib.pyplot as plt
plt.scatter(df['epsilon'], df['coherence'], c=np.arange(len(df)), cmap='plasma')
plt.xlabel('Entropy (ε)')
plt.ylabel('Coherence (Φ)')
plt.title('Φ–ε Phase Map')
plt.colorbar(label='Cycle')
plt.show()
</code></pre>
<h3>🔬 Recursive Drift Visualization</h3>
<pre><code class="language-python">phi_norm = (df['coherence'] - df['coherence'].mean()) / df['coherence'].std()
drift = np.gradient(phi_norm)
plt.plot(df['cycle'], drift, color='teal')
plt.title("Recursive Drift Field")
plt.xlabel("Cycle")
plt.ylabel("ΔΦ")
plt.grid(True, alpha=0.3)
plt.show()
</code></pre>
<hr>
<h2>🔹 Analytical Prompts (For Deeper Study)</h2>
<p>Each of these prompts is both a <em>question</em> and an <em>experiment</em>.<br>
They can guide investigations or serve as data-driven meditations.</p>

Research Prompt | What It Explores | How to Run
-- | -- | --
“How does coherence respond to entropy spikes?” | Temporal coupling of Φ and ε | Plot moving-window correlation between columns.
“At what phase does stability emerge?” | Onset of recursive order | Compare TSI and CRI across phases.
“Can coherence anticipate future entropy?” | Predictive causality | Compute lag correlation: np.corrcoef(phi[:-k], eps[k:]).
“What’s the attractor geometry of the system?” | Nonlinear stability manifold | Plot Φ(t) vs Φ(t+1) and color by ε.
“Where does information memory reside?” | Local persistence | Rolling mean of Φ variance.
“Does recursive equilibrium converge?” | Meta-stability check | Compare final CRI values across successive runs.


<hr>
<h2>🔹 For Contributors</h2>
<p>When extending MythEngine:</p>
<ol>
<li>
<p>Keep <strong>phase names descriptive and incremental</strong> (<code inline="">phase31_entropy_resonance.py</code>).</p>
</li>
<li>
<p>Ensure each new phase <strong>reads prior summaries</strong> and <strong>outputs CSV + plot</strong>.</p>
</li>
<li>
<p>Document <strong>equations and assumptions</strong> in a code comment header.</p>
</li>
<li>
<p>Use consistent variable naming (<code inline="">phi</code>, <code inline="">eps</code>, <code inline="">CRI</code>, <code inline="">TSI</code>).</p>
</li>
<li>
<p>Commit with precise logs:</p>
<pre><code class="language-bash">git add .
git commit -m "Phase 31: Entropy Resonance implemented"
git push
</code></pre>
</li>
</ol>
<hr>
<h2>🔹 Closing Remark</h2>
<blockquote>
<p>“MythEngine is not a model of the universe;<br>
it is a mirror held up to the act of modeling itself.”</p>
</blockquote>
<p>Each dataset, each phase, is a <em>sentence</em> in the same evolving language — the grammar of coherence.<br>
The researcher’s task is not to control it, but to learn to listen to the patterns that speak.</p>
<hr>
