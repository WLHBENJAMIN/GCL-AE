# Data

Inputs and results of the GCL-AE study of Nanjing's inner city (Old Town and Hexi New Town). This folder holds every shapefile and every metric table of the study: 86 shapefile layers, 30 CSV tables and 20 PNG plots.

All layers are ESRI shapefiles (`.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`) in WGS 84 / UTM zone 50N (EPSG:32650). Shapefile field names are cut to 10 characters, so `Slenderness` is stored as `Slendernes`, for example.

The notebooks in [`../notebooks`](../notebooks) read these files by relative path; see the main [README](../README.md#running-the-notebooks) for the order in which they run.

## Input layers

| File | Records | Content |
|---|---:|---|
| `nj_buildings.shp` | 36,903 buildings | Footprints with height (`Elevation`), number of floors (`Level`), footprint area and perimeter (`Shape_Area`, `Shape_Leng`), building ID (`ID_bd`), block ID (`ID_bk`), area of the building's block (`Shape_Ar_1`), and the building's footprint area ratio and building area ratio relative to its block (`GCR_bd`, `FAR_bd`) |
| `nj_buildings_features.shp` | 36,903 buildings | The same buildings with the footprint morphometrics added by `Building_Geometrical_feature.ipynb` |
| `nj_blocks.shp` | 1,303 blocks | Block ID, area, perimeter, FAR and GCR |
| `nj_block_features.shp` | 1,303 blocks | Block shape metrics, land use, POI statistics, street-network centrality and distance to the nearest metro station |

1,243 of the 1,303 blocks contain buildings; the other 60 get a zero graph embedding.

### Building features used as graph nodes

`Model_GCL.ipynb` uses 12 fields of `nj_buildings_features.shp`, matching Table 1 of the paper:

| Field | Feature |
|---|---|
| `Elevation` | Height |
| `Shape_Area` | Footprint area |
| `Shape_Leng` | Footprint perimeter |
| `GCR_bd` | Footprint area ratio (`Shape_Area` / `Shape_Ar_1`) |
| `FAR_bd` | Building area ratio (`Shape_Area` · `Elevation` / 3 / `Shape_Ar_1`) |
| `Mean_radiu` | Mean radius |
| `SBRO` | Orientation of the smallest bounding rectangle |
| `Complexity` | Complexity (area / perimeter) |
| `IPQ_circul` | IPQ circularity |
| `Fractality` | Fractality |
| `Elongation` | Elongation |
| `Slendernes` | Slenderness |

The layer also holds further shape metrics that the model does not use (`LC_length`, `LCO`, `Weighted o`, `Max_circul`, `Gibbs_comp`, `Concavity`, `Exchange_i`, `Eccentrici`).

### Block features

The five block features of the autoencoder are `Shape_Leng`, `Shape_Area`, `FAR`, `GCR` (from `nj_blocks.shp`) and the number of buildings in the block. `nj_block_features.shp` adds:

| Fields | Content |
|---|---|
| `Land_use` | EULUC-China 2.0 level-II land-use code, used as the reference label for Purity, NMI and ARI (for example 101 residential, 201 business office, 202 commercial service, 301 industrial; 0 where no category is given) |
| `num_*`, `TF_*`, `dens_*`, `total_pois`, `dens_total` | POI counts, TF values and densities for 14 categories: sports, healthcare, finance, shopping, life services, companies, catering, government, residential, accommodation, scenic spots, science, transport and infrastructure |
| `aBtw*`, `aCls*` | Street-network betweenness and closeness at radii 600, 1200, 2400 and 4800 m and n |
| `Dist_Metro` | Distance to the nearest metro station |
| `Mean_radiu` … `Eccentrici` | Shape metrics of the block polygon |

The function-prediction test (`Evaluation_2.ipynb`) uses 20 of these fields: the 14 `dens_*` category densities and `aBtw600_Me`, `aBtw2400_M`, `aBtw_N_Mea`, `aCls_600_M`, `aCls_2400_`, `aCls_N_Mea`.

## Cluster results

Every cluster layer holds one record per block (1,303). The layers of GCL-AE and of Baselines 2–5 have the fields `ID`, `Shape_Leng`, `Shape_Area`, `FAR`, `GCR`, `Building_C` (number of buildings), the 32 values of the graph embedding (`Embedding_`, `Embeddin_1` … `Embeddin31`) and the cluster label `Cluster`. The Spacemate layer has `ID`, `Shape_Area`, `Shape_Leng`, `FAR`, `GCR`, `Cluster`, and each block's cosine similarity (`similarity`) and Euclidean distance (`euclidean_`) to the mean FAR and GCR of its cluster.

| File | In the paper | Clustering input |
|---|---|---|
| `GCL_RS<seed>/nj_blk_Cluster_test_rs<seed>r22p<p>k13` | GCL-AE (`p07`); calibration points of Fig. 6 (`p01` = 0.1 … `p09` = 0.9) | Embedding of GCL model `<seed>` + block features, autoencoder with seed 22 and fusion ratio *p*, *k* = 13 |
| `nj_blk_Cluster_test_b1` | Baseline 1 (Spacemate) | FAR, GCR |
| `nj_blk_Cluster_test_b2` | Baseline 2 | Five block features |
| `GCL_RS<seed>/nj_blk_Cluster_test_b3` | Baseline 3; *p* = 0 in Fig. 6 | Graph embedding only |
| `GCL_RS<seed>/nj_blk_Cluster_test_b4` | Baseline 4; *p* = 1.0 in Fig. 6 | Block features only |
| `GCL_RS<seed>/nj_blk_Cluster_test_b5` | Baseline 5 | PCA (95% of variance) instead of the autoencoder |

Baselines 1 and 2 do not depend on the GCL model, so they are stored once at the top of this folder. In `nj_blk_Cluster_test_b2` the embedding fields are those of the seed-32 model; they are not part of the Baseline 2 input.

## Per-seed folders

`GCL_RS02` … `GCL_RS92` hold the results for the GCL model trained with seed 2, 12, …, 92 (`../checkpoints/GCL_RS<seed>.pth`). Besides the cluster layers above, each folder contains:

| File | Content |
|---|---|
| `GCL_RS<seed>_1.csv` | Purity, NMI and ARI (rows) of GCL-AE at *p* = 0.7 (`Model`) and of Baselines 1–5 (`Baseline 1` … `Baseline 5`), with `Difference i` = `Model` − `Baseline i`. Written by `Evaluation_1_1.ipynb`; used for Fig. 7 |
| `GCL_RS<seed>_1p.csv` | The same metrics along the fusion ratio: `Model` is *p* = 0 (Baseline 3), and `Baseline 0` … `Baseline 5` are *p* = 0.1, 0.3, 0.5, 0.7, 0.9 and 1.0 (Baseline 4). Written by `Evaluation_1_2.ipynb`; used for Fig. 6 |
| `GCL_RS<seed>_2.csv` | Random-forest function prediction for `Your Model` (GCL-AE) and `Baseline 1` … `Baseline 5`: `Accuracy`, macro-averaged `Precision`, `Recall` and `F1`, and their standard deviations across the five folds (`Acc_std`, `Pre_std`, `Rec_std`, `F1_std`). Written by `Evaluation_2.ipynb`; used for Fig. 8 |
| `GCL_loss.png` | Training, validation and test loss of the GCL model over the 100 epochs |
| `R22K13R*.png` | Map of 13 block clusters (`Spatial Cluster Distribution`) saved while this seed was processed |

The first column of each CSV file is the row index written by pandas.

## Files outside this folder

| Folder | Files | Content |
|---|---|---|
| `../checkpoints` | `GCL_RS<seed>.pth` | Weights (`state_dict`) of the ten trained GCL models, saved on the CPU |
| `../embeddings` | `block_E_bld_RS<seed>.csv` | One row per block that contains buildings (1,243): `Block_ID` (as printed by PyTorch, for example `tensor([1])`), `Building_Count`, `Cluster` (K-means with *k* = 13 on these embeddings, used only for inspection), `Embedding_0` … `Embedding_31` and the block `ID` |
| `../embeddings` | `SAE_encoded_features_RS32_p07.csv` | The 10-dimensional autoencoder codes (`Feature_0` … `Feature_9`) of all 1,303 blocks for seed 32 and *p* = 0.7, with the block `ID`; written by `Model_SAE_EmbeddingSpace.ipynb` |

## Sources and attribution

- **Building footprints and heights:** Gaode Map, verified and corrected by hand.
- **Blocks:** delineated by the street network of OpenStreetMap. © OpenStreetMap contributors, available under the [Open Database License](https://opendatacommons.org/licenses/odbl/).
- **Land use:** EULUC-China 2.0: Essential Urban Land Use Categories map across China for 2022 (Li and Chen, 2025), <https://zenodo.org/records/15180905>.

The data are shared so that the results can be reproduced. Check the terms of the original sources before reusing them.
