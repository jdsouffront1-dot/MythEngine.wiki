
<p>This document provides a <strong>concise yet comprehensive reference</strong> for developers extending or maintaining the MythEngine system.<br>
It standardizes naming conventions, code organization, and procedural flow so that new phases, analytical modules, or visualization scripts can be added coherently without breaking continuity.</p>
<hr>
<h2>🔹 Repository Structure</h2>
<pre><code>mythengine/
│
├── data/                          # Dynamic datasets (inputs, summaries, outputs)
│   ├── metrics.csv
│   ├── phase##_summary.csv
│   ├── phase##_equilibrium.csv
│   └── phase##_temporal_field.png
│
├── phases/                        # Core computational scripts
│   ├── phase14_bridge_fix.py
│   ├── phase20_ontological.py
│   ├── phase25_recursive_equilibrium_fixed.py
│   ├── phase29_causal_reconstruction.py
│   └── phase30_temporal_stability.py
│
├── logs/                          # Optional runtime or diagnostic logs
│
├── notebooks/                     # Interactive experiment notebooks (optional)
│
├── docs/                          # Wiki exports, papers, visualizations
│
├── README.md
└── requirements.txt
</code></pre>
<hr>
<h2>🔹 File Naming Convention</h2>

Type | Format | Example | Notes
-- | -- | -- | --
Phase scripts | phase##_name.py | phase30_temporal_stability.py | Increment sequentially; descriptive, lowercase.
PowerShell runners | phase##.ps1 | phase25.ps1 | Wraps Python execution with log output.
Data outputs | phase##_summary.csv | phase25_summary.csv | Always written to /data.
Visualizations | phase##_*.png | phase30_temporal_field.png | One per phase minimum.


<hr>
<h2>🔹 Developer Ethos</h2>
<blockquote>
<p>“Precision over performance.<br>
Coherence over complexity.”</p>
</blockquote>
<p>MythEngine is not about speed, but <strong>clarity of transformation</strong>.<br>
Every equation added should deepen understanding of how informational systems stabilize, drift, and regenerate meaning.</p>
