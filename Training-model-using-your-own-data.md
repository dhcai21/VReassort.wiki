# 🧬 Model Training Workflow

This page describes how to train the **VReassort model** using simulated data. The training workflow consists of **three main steps**:

1. Simulate training data  
2. Generate training features  
3. Train the neural network model  

---

## 🚀 Step 1: Simulate Training Data

The first step prepares the sequence and phylogenetic tree data used for model training.

```bash
python src/simulation.py -csv simulation/train_para_example.csv -do_msa -do_tree
```



### Arguments

| Argument | Description |
|-----------|-------------|
| `-csv simulation/train_para_example.csv` | Input CSV file specifying simulation parameters. |
| `-do_msa` | Perform multiple sequence alignment. |
| `-do_tree` | Generate phylogenetic trees for the simulated sequences. |

The file `simulation/train_para_example.csv` records all simulation parameter settings used for generating the synthetic training dataset.

`simulation/train_para_setting.csv` records the simulation settings of one phylogenetic tree in this work. You may refer to this one when generating your data.

After this step, the simulated data (including alignments and tree files) will be stored under the `simulation/train/` directory.

---

## 🧩 Step 2: Generate Feature Data

Once the simulation data are prepared, extract feature vectors required for model training.

```bash
python src/feature_training.py --main_folder simulation/train --output simulation/train_feature.csv
```

You should put all your simulation data to the main folder "simulation/train". For example:
```
train/
├── train1/
│   ├── sample1/
│   ├── sample2/
│   ├── sample3/
│   ├── sample4/
│   ├── sample5/
│   ├── sample6/
│   ├── sample7/
│   ├── sample8/
│   ├── sample9/
│   └── sample10/
└── train2/
```


To view all options:

```bash
python src/feature_training.py -h
```

### Usage

```
usage: feature_training.py [-h] --main_folder MAIN_FOLDER [--output OUTPUT] [--thread THREAD] [--n_thres N_THRES]
                           [--b_thres1 B_THRES1] [--b_thres2 B_THRES2] [--vec_size VEC_SIZE] [--times TIMES]
```

### Description

This script processes subfolders of simulated data and generates a **training feature table** in CSV format.

### Key Arguments

| Argument | Default | Description |
|-----------|----------|-------------|
| `--main_folder` | — | Path to the main simulation folder (`main_folder/subfolder/samplex/seg1.treefile`). |
| `--output` | `train_feature.csv` | Output CSV file name for the generated features. |
| `--thread` | — | Number of threads for parallel processing. |
| `--n_thres` | `20` | Minimum normalization cap boundary. |
| `--b_thres1` | `0.0003` | Lower branch collapsing threshold. |
| `--b_thres2` | `0.001` | Upper branch collapsing threshold. |
| `--vec_size` | `40` | Feature vector size (input dimension for model). |
| `--times` | `5` | Ratio of negative to positive strains (1:5). |

This step generates a file named `simulation/train_feature.csv`, which will be used as input for model training.

---

## 🧠 Step 3: Train the Model

With features ready, train the neural network model.

```bash
python src/model_training.py --feature simulation/train_feature.csv --output simulation/trained.pt
```

To view all options:

```bash
python src/model_training.py -h
```

### Usage

```
usage: model_training.py [-h] --feature FEATURE [--output OUTPUT] [--input_size INPUT_SIZE]
                         [--h1_dim H1_DIM] [--h2_dim H2_DIM]
                         [--cnn_size CNN_SIZE] [--cnn_step CNN_STEP]
                         [--epochs EPOCHS] [--batch_size BATCH_SIZE]
                         [--lr LR] [--seed SEED] [--n_thres N_THRES]
                         [--theta THETA] [--B B] [--vec_size VEC_SIZE]
```

### Key Arguments

| Argument | Default | Description |
|-----------|----------|-------------|
| `--feature` | — | Path to the feature file (e.g., `train_feature.csv`). |
| `--output` | `trained.pt` | Path to save the trained PyTorch model. |
| `--input_size` | `40` | Input feature dimension. |
| `--h1_dim` | `128` | Number of hidden units in the first fully connected layer. |
| `--h2_dim` | `32` | Number of hidden units in the second fully connected layer. |
| `--cnn_size` | `5` | Kernel size for CNN layers. |
| `--cnn_step` | `1` | Stride size for CNN layers. |
| `--epochs` | `100` | Number of training epochs. |
| `--batch_size` | `64` | Mini-batch size. |
| `--lr` | `0.001` | Learning rate. |
| `--seed` | `21` | Random seed for reproducibility. |
| `--n_thres` | `20` | Minimum normalization threshold. |
| `--theta` | `0.01` | Branch-length distance threshold for increment calculation. |
| `--B` | `5` | Balance factor for the branch-length distance component. |
| `--vec_size` | `40` | Feature vector size. |

The resulting model (`trained.pt`) can then be used for **reassortment detection** or other downstream analyses.

---

## ✅ Summary of the Full Workflow

```bash
# 1. Simulate training data
python src/simulation.py -csv simulation/train_para_example.csv -do_msa -do_tree

# 2. Generate features for training
python src/feature_training.py --main_folder simulation/train --output simulation/train_feature.csv

# 3. Train the neural network model
python src/model_training.py --feature simulation/train_feature.csv --output simulation/trained.pt
```

---

## 📂 Output Structure Example

## 📂 Output Structure Example

```
simulation/
├── train_para_example.csv
├── train/
│   ├── train1/
│   │   ├── sample1/
│   │   │   ├── seg1.treefile
│   │   │   ├── seg2.treefile
│   │   │   └── ...
│   │   ├── sample2/
│   │   ├── sample3/
│   │   ├── ...
│   │   └── sample10/
│   └── train2/
│       ├── sample1/
│       ├── sample2/
│       ├── sample3/
│       └── ...
├── train_feature.csv
└── trained.pt
```

Each `sample` folder contains segment tree files (e.g., `seg1.treefile`, `seg2.treefile`, etc.) generated during the simulation step.  

When running feature extraction, set the `--main_folder` argument to the root folder containing all training batches (e.g., `simulation/train`).