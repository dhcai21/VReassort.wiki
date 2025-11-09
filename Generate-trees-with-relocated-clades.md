<html><head></head><body><h1>🧬 generate_reassort_tree.py</h1>
<p>A Python tool to generate <strong>reassorted phylogenetic trees</strong> from a reference tree using <a href="http://etetoolkit.org/">ETE3</a>.<br>
Supports <strong>single runs</strong> and <strong>batch runs (via TSV)</strong> with automatic logging for reproducibility.</p>
<hr>
<h2>🚀 Usage</h2>
<h3>Single run</h3>
<pre><code class="language-bash">python generate_reassort_tree.py \
  -tree input.treefile \
  -num_reassort 3 \
  -times 5 \
  -min_size 1 -max_size 5 \
  -min_dist 0.2 -max_dist 0.5 \
  -output test_run \
  -start 1
</code></pre>
<h3>Batch run (TSV)</h3>
<p>Create <code>params.tsv</code>:</p>
<pre><code class="language-tsv">tree	num_reassort	start	times	min_size	max_size	min_dist	max_dist	output
input.treefile	3	1	5	1	5	0.0	0.2	test
input.treefile	5	6	5	1	5	0.2	0.5	test
</code></pre>
<p>Run:</p>
<pre><code class="language-bash">python generate_reassort_tree.py --tsv params.tsv
</code></pre>
<hr>
<h2>📂 Output</h2>
<p>Each replicate tree is stored in <code>sample&lt;index&gt;</code> under the output folder.</p>
<pre><code>output/
 ├── sample1/
 │   ├── ref_tree.nwk
 │   ├── reassort_tree.nwk
 │   ├── reassort_leaves.txt
 │   ├── reassort_distance.txt
 │   └── reassort_detail.txt
</code></pre>
<p>Logs of all runs are appended to <code>run_summary.tsv</code>.</p>
<hr>
<h2>⚙️ Key Parameters</h2>

Option | Description
-- | --
-tree | Input reference tree (.nwk / .treefile)
-num_reassort | Number of reassortments per tree
-times | Number of replicate trees
-min_size / -max_size | Clade size range for reassortment
-min_dist / -max_dist | Normalized distance thresholds (0–1)
-output | Output directory
-start | Starting sample index (default 1)
--tsv | Run multiple jobs from TSV file

---

## 🚀 Usage

### Single run
```bash
python generate_reassort_tree.py \
  -tree input.treefile \
  -num_reassort 3 \
  -times 5 \
  -min_size 1 -max_size 5 \
  -min_dist 0.2 -max_dist 0.5 \
  -output test_run \
  -start 1
```

### Batch run (TSV)
Create `params.tsv`:
```tsv
tree	num_reassort	start	times	min_size	max_size	min_dist	max_dist	output
input.treefile	3	1	3	1	5	0.2	0.5	runA
input.treefile	5	10	2	2	6	0.3	0.6	runB
```
Run:
```bash
python generate_reassort_tree.py --tsv params.tsv
```

---

## 📂 Output

Each replicate tree is stored in `sample<index>` under the output folder.

```
output/
 ├── sample1/
 │   ├── ref_tree.nwk
 │   ├── reassort_tree.nwk
 │   ├── reassort_leaves.txt
 │   ├── reassort_distance.txt
 │   └── reassort_detail.txt
```

Logs of all runs are appended to `run_summary.tsv`.

---

## ⚙️ Key Parameters

| Option | Description |
|---------|-------------|
| `-tree` | Input reference tree (.nwk / .treefile) |
| `-num_reassort` | Number of reassortments per tree |
| `-times` | Number of replicate trees |
| `-min_size` / `-max_size` | Clade size range for reassortment |
| `-min_dist` / `-max_dist` | Normalized distance thresholds (0–1) |
| `-output` | Output directory |
| `-start` | Starting sample index (default 1) |
| `--tsv` | Run multiple jobs from TSV file |

---
