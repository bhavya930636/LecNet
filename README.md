Here’s a detailed and structured README for your project to use on GitHub: 

---

# Case Citation Graph Dataset

## Project Workflow

### Dataset Structure: `ogbl_newscprecedent`

The `ogbl_newscprecedent` folder contains the following:

1. **`mapping/`**
   - `nodeidx2caseid.csv.gz`: Node-to-case ID mappings.

2. **`raw/`**
   - `node_year.csv.gz`: Node publication years.
   - `node_features.csv.gz`: Doc2Vec embeddings from `RFC_doc2vec.ipynb`.
   - `edge.csv.gz`: Citation edges (source → target).
   - `RAW/`: Original legal documents.
3. Generate Doc2Vec embeddings using `RFC_doc2vec.ipynb` and save as `node_features.csv.gz`.

### **Baseline Models**
1. Modify `ogb/ogb/make_master_file.py` to include a column for your dataset in `master_new.csv`.
   - Dataset Name: `ogbl-newscprecedent`.
   - Dataset Path: `final/dataset`.

2. Navigate to the `final` folder:
   - Run `n2v` to generate `embedding.pt`.
   - Execute `mlp-my-dataset-n2v.ipynb` with `use_node_embedding = true`.

3. Run all `_____-my-dataset.ipynb` notebooks for baseline models and record the results.

#### **Environment**
Run these notebooks in Jupyter with the `final` folder as the working environment.

---

### **Graph-Based Models**
1. Update `dataset_pyg.py` to adapt it for your dataset.
   - Instructions are included in the script.

2. Modify `___-my-dataset.ipynb` to suit the dataset requirements.

3. Train various models with the following configurations:

| Model                 | Epochs | 
|-----------------------|--------|
| **MLP**               | 100   |
| **GraphSAINT**        | 300    | 
| **Matrix Factorization** | 200    | 
| **Cluster GCN**       | 150    | 
| **GCN & GraphSAGE**   | 50     | Use `gnn.ipynb` and set `use_sage = false` for GCN.
