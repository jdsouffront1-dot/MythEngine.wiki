Welcome to the MythEngine wiki!
<hr>
<h1><strong>MythEngine — Core Reference &amp; Research Notes</strong></h1>
<hr>
<h2>🔹 Overview</h2>
<p><strong>MythEngine</strong> is a research framework designed to study how <strong>coherence, entropy, and information</strong> interact in dynamic systems — physical, cognitive, or computational.<br>
It treats information not as passive data, but as <strong>a self-organizing field</strong> that seeks local and global stability.</p>
<p>Each <em>Phase</em> of MythEngine represents a discrete experiment — a computational meditation on coherence evolution.<br>
The engine’s design allows recursive feedback between phases, gradually constructing a causal model of emergent order.</p>
<hr>
<h2>🔹 Key Principles</h2>

Concept | Description
-- | --
Meaning Density (MD) | Quantifies how much structured information exists within a local system.
Φ (Phi) | Global coherence — the degree to which information states align harmonically.
ε (Epsilon) | Entropic deviation — measure of disorder or divergence from equilibrium.
CRI (Causal Reconstruction Index) | The engine’s measure of how well cause–effect structures are preserved through time.
TSI (Temporal Stability Index) | Persistence of coherence patterns; how “memory-like” a system behaves over iterations.


<hr>
<h2>🔹 Future Directions</h2>
<ul>
<li>
<p>Extend phase pipeline toward <strong>Phase 40+</strong>, integrating feedback from prior outputs.</p>
</li>
<li>
<p>Implement real-time coherence visualization dashboard.</p>
</li>
<li>
<p>Add GPU acceleration for recursive field computations.</p>
</li>
<li>
<p>Develop a hybrid symbolic-numerical interpreter for direct RDTT simulations.</p>
</li>
</ul>
<blockquote>
<p>“When code becomes myth, experiment becomes memory.”</p>
</blockquote>
<hr>
<h2>🔹 Reference Snippets</h2>
<p><strong>Normalize and analyze data quickly:</strong></p>
<pre><code class="language-python">df = pd.read_csv("data/metrics.csv")
df = df.apply(pd.to_numeric, errors="coerce")
df['phi_norm'] = (df['coherence'] - df['coherence'].mean()) / df['coherence'].std()
</code></pre>
<p><strong>Compute coherence drift:</strong></p>
<pre><code class="language-python">import numpy as np
drift = np.gradient(df['phi_norm'])
stability = 1 - np.var(drift)
print("TSI:", stability)
</code></pre>
<p><strong>Simple PowerShell summary script:</strong></p>
<pre><code class="language-powershell">Get-ChildItem data -Filter "phase*_summary.csv" |
ForEach-Object {
    $name = $_.BaseName
    $line = (Get-Content $_ | Select-String "Index").ToString()
    Write-Host "$name : $line"
}
</code></pre>
<hr>
<h2>🔹 Final Note</h2>
<p>MythEngine stands at the intersection of <strong>code, computation, and cognition</strong>.<br>
It doesn’t seek to prove metaphysics — only to reveal that information, left alone, tends toward meaning.</p>
<blockquote>
<p>“What began as math, returns as myth —<br>
and what began as myth, resolves as computation.”</p>
</blockquote>
<hr>
