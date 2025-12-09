<pre><code># 🧬 Model Training Workflow

This page describes how to train the **VReassort model** using simulated data. The training workflow consists of **three main steps**:

1. Simulate training data  
2. Generate training features  
3. Train the neural network model  

---

## 🚀 Step 1: Simulate Training Data

The first step prepares the sequence and phylogenetic tree data used for model training.

```bash
python src/simulation.py -csv simulation/train_para_example.csv -do_msa -do_tree
</code></pre>
<h3>Arguments</h3>

Argument | Description
-- | --
-csv simulation/train_para_example.csv | Input CSV file specifying simulation parameters.
-do_msa | Perform multiple sequence alignment.
-do_tree | Generate phylogenetic trees for the simulated sequences.


<p>The resulting model (<code>trained.pt</code>) can then be used for <strong>reassortment detection</strong> or other downstream analyses.</p>
<hr>
<h2>✅ Summary of the Full Workflow</h2>
<pre><code class="language-bash"># 1. Simulate training data
python src/simulation.py -csv simulation/train_para_example.csv -do_msa -do_tree

# 2. Generate features for training
python src/feature_training.py --main_folder simulation/train --output simulation/train_feature.csv

# 3. Train the neural network model
python src/model_training.py --feature simulation/train_feature.csv --output simulation/trained.pt
</code></pre>
<hr>
<h2>📂 Output Structure Example</h2>
<pre><code>simulation/
├── train_para_example.csv
├── train/
│   ├── sample_01/
│   │   ├── seg1.treefile
│   │   ├── seg2.treefile
│   │   └── ...
│   └── sample_02/
│       ├── seg1.treefile
│       └── seg2.treefile
└── train_feature.csv
trained.pt
</code></pre>
<pre><code></code></pre></body></html>