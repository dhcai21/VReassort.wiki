# generate_reassort_tree.py

A Python script to generate **reassorted phylogenetic trees** from a reference tree using [ETE3](http://etetoolkit.org/).  
[ETE3](http://etetoolkit.org/) is a Python framework for the analysis and visualization of phylogenetic trees.  
Supports **single runs** and **batch runs (via CSV)**.

---

## Usage

### Single Run

```bash
python generate_reassort_tree.py \
  -tree input.treefile \
  -num_reassort 3 \
  -repeats 5 \
  -min_size 1 -max_size 5 \
  -min_dist 0.2 -max_dist 0.5 \
  -output test_run \
  -start 1
```

### Batch Run (CSV)

Prepare a CSV file named `simulation/test_para.csv`:

```
tree	num_reassort	start	repeats	min_size	max_size	min_dist	max_dist	output
input.treefile	3	1	5	1	5	0.0	0.2	test
input.treefile	5	6	5	1	5	0.2	0.5	test
```

Run the batch mode:

```bash
python src/simulation.py --csv simulation/test_para.csv
```

---

## Output

Each replicate tree is stored in `sample<index>` under the specified output folder.

```
output/
 ├── sample1/
 │   ├── ref_tree.nwk
 │   ├── reassort_tree.nwk
 │   ├── reassort_leaves.txt
 │   ├── reassort_distance.txt
 │   └── reassort_detail.txt
```

---

## Arguments

| Option | Description |
|---------|-------------|
| `-tree` | Input reference tree (`.nwk` / `.treefile`). |
| `-num_reassort` | Number of reassortments per tree. |
| `-repeats` | Number of replicate trees to generate. |
| `-min_size` / `-max_size` | Range of clade sizes for reassortment. |
| `-min_dist` / `-max_dist` | Normalized moving distance thresholds (0–1). |
| `-output` | Output directory. |
| `-start` | Starting sample index (default `1`). |
| `--csv` | Run multiple jobs from parameter CSV file. |

---

## Extended Help

This script can also be invoked through the simulation module (as part of the larger pipeline).

```bash
python src/simulation.py -h
```

```
usage: simulation.py [-h] [-csv CSV] [-threads THREADS] [-tree TREE] [-num_reassort NUM_REASSORT]
                     [-repeats REPEATS] [-min_size MIN_SIZE] [-max_size MAX_SIZE]
                     [-min_dist MIN_DIST] [-max_dist MAX_DIST]
                     [-output OUTPUT] [-start START] [-model MODEL]
                     [-length LENGTH] [-do_msa] [-do_tree]

Generate reassorted trees or simulated sequences based on provided parameters or CSV input.

optional arguments:
  -h, --help            show this help message and exit
  -csv CSV, --csv CSV   Path to a CSV file listing multiple parameter sets (applies to both tree and sequence modes).
  -threads THREADS, --threads THREADS
                        Number of threads for sequence tools (default: 4)

Tree parameters:
  Parameters controlling reassortment and tree generation

  -tree TREE, --tree TREE
                        Path to the input reference tree (.nwk file)
  -num_reassort NUM_REASSORT, --num_reassort NUM_REASSORT
                        (default: 3) Number of reassortments per tree
  -repeats REPEATS, --repeats REPEATS
                        (default: 3) Number of random replicate trees to generate
  -min_size MIN_SIZE, --min_size MIN_SIZE
                        (default: 10) Minimum clade size to be relocated
  -max_size MAX_SIZE, --max_size MAX_SIZE
                        (default: 10) Maximum clade size to be relocated
  -min_dist MIN_DIST, --min_dist MIN_DIST
                        (0–1, default: 0) Minimum distance threshold for relocation
  -max_dist MAX_DIST, --max_dist MAX_DIST
                        (0–1, default: 1) Maximum distance threshold for relocation
  -output OUTPUT, --output OUTPUT
                        Main output folder for generated trees
  -start START, --start START
                        (default: 1) Starting index for sample numbering

Sequence parameters:
  Parameters controlling sequence simulation and processing

  -model MODEL, --model MODEL
                        Substitution model (default: GTR+F+I+G4)
  -length LENGTH, --length LENGTH
                        Sequence length to simulate (default: 1500)
  -do_msa, --do_msa     Perform MAFFT alignment step
  -do_tree, --do_tree   Perform FastTreeMP tree building step from simulated sequences
```

---

## Example Workflow

```bash
# Generate reassorted trees from a reference tree
python generate_reassort_tree.py -tree input.treefile -num_reassort 3 -repeats 10 -output results -start 1

# Or run multiple simulations via CSV
python generate_reassort_tree.py --csv simulation/test_para.csv
```