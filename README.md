
# Detecting Rural Building Loss in PEI Aerial Imagery

**Team:** Arjun Sapkota, Sohail Shrestha, Siddhartha Gautam  
**Project option:** 8 — Building Identification

**Research question:** Across five Prince Edward Island study sites, how reliably can classical computer vision and YOLO11n identify buildings in historical aerial photographs from 1935 and 1968? Can spatial matching of manually annotated buildings reveal potential historical building disappearances?

---

## Status

**Completed — Building detection, independent evaluation, and exploratory historical-change analysis**

The project investigates historical building identification in aerial photographs from five Prince Edward Island locations: Cardigan Farms, Pownal, Kensington, O'Leary, and West Summerside.

### Completed work

- Explored and prepared aerial imagery from 1935 and 1968.
- Divided the original 5000 × 5000 images into 640 × 640 tiles.
- Created manually annotated building bounding boxes for both historical years.
- Developed a classical computer vision building-candidate detector using Laplacian of Gaussian (LoG), Canny edges, Hough lines, Harris corners, and morphological processing.
- Fine-tuned a pretrained YOLO11n building detector using images from both historical years.
- Evaluated both approaches on the same 256 geographically independent test images using precision, recall, and F1 score at IoU ≥ 0.50.
- Converted historical building annotations into full-image coordinates and removed duplicate boxes caused by overlapping tiles.
- Investigated potential building persistence and disappearance using one-to-one spatial matching between 1935 and 1968 annotations.
- Generated quantitative comparison figures and historical aerial-image examples for the research poster.

### Main results

| Metric | Classical CV | YOLO11n |
|---|---:|---:|
| Precision | 0.046 | 0.673 |
| Recall | 0.109 | 0.630 |
| F1 score | 0.064 | 0.651 |

YOLO11n substantially outperformed the classical detector on the independent test set. However, YOLO11n's F1 score was much lower for 1935 imagery (0.092) than for 1968 imagery (0.720).

After deduplication, the manual annotations contained 609 building boxes from 1935 and 1,168 from 1968. At a 40-pixel centre-distance threshold, 433 of the 1935 boxes had candidate one-to-one correspondences in 1968, while 176 remained unmatched.

**Important limitation:** Unmatched annotations are not confirmed demolitions. Differences in image quality, registration, annotation completeness, and building appearance affect historical matching. Visual inspection identified potential disappearances, but a verified disappearance total was not established.

### Project notebooks

| Notebook | Purpose |
|---|---|
| `01_explore_data.ipynb` | Explore historical imagery and study sites |
| `02_classical_mthd.ipynb` | Classical building-detection experiments |
| `03_yolo.ipynb` | YOLO11n training, validation, and independent testing |
| `04_model_comparison.ipynb` | Fair model comparison and historical building-change analysis |

The project initially proposed using the Segment Anything Model (SAM), but the implemented deep-learning approach is YOLO11n. The original proposal and progress report are retained to document the project's development.

**Last updated:** December 2026

## How to run this

### What you need

The project uses Python 3 and was developed primarily in Google Colab. The main dependencies are OpenCV, NumPy, pandas, Matplotlib, SciPy, scikit-image, PyTorch, and Ultralytics YOLO.

**Recommended environment:** Google Colab with a GPU runtime for YOLO training. A CPU runtime is sufficient for data exploration, classical CV experiments, and most analysis steps.

**To run the project:**

1. Open the notebooks from the `notebooks/` directory in Google Colab.
2. Mount Google Drive and ensure the original imagery and generated tile datasets are accessible.
3. Install any missing dependencies using `requirements.txt` or the installation cells provided in the notebooks.
4. Run the notebooks in numerical order, following their setup instructions.
5. For YOLO evaluation, use the trained model weights stored in Google Drive. Retraining is only necessary if the weights are unavailable or the experiment is being repeated from scratch.

For a local Python environment, install dependencies with:

```bash
pip install -r requirements.txt
```

**Note:** The notebooks use Google Colab-specific paths. Running them locally requires adapting Google Drive mounting and file paths.

### What data it expects

The analysis uses historical grayscale aerial images from five PEI
sites: `cardigan_farms`, `pownal`, `west_summerside`, `oleary`,
and `kensington`.

Each site contains 1935 and 1968 images (5000 × 5000 pixels,
0.5 m stored pixel spacing). The 1935 imagery has softer effective
detail than the 1968 imagery.

**Expected Google Drive structure:**

```text
MyDrive/
└── building_identification/
    ├── SETS.txt
    ├── cardigan_farms/
    │   ├── 1935.png
    │   ├── 1968.png
    │   ├── 2020_context.png
    │   └── info.txt
    ├── pownal/
    ├── west_summerside/
    ├── oleary/
    └── kensington/
```

The notebooks use:

```python
DATA = Path("/content/drive/MyDrive/building_identification")
```

If the dataset is stored elsewhere, update this path before running.

The 2020 images are for orientation only and are not used in the
historical detection experiments.

The imagery is not committed to GitHub because redistribution is restricted.
See the [Data](#data) section for details.

### Generated tiles, annotations, and model outputs

The main detection and evaluation experiments use a separate Google Drive directory:

```text
MyDrive/
└── building_identification_tiles/
    ├── 1935/
    ├── 1968/
    ├── labels_1935_combined.json
    ├── labels_1968_combined.json
    ├── yolo_data_v2/
    │   ├── images/
    │   │   ├── train/
    │   │   ├── val/
    │   │   └── test/
    │   ├── labels/
    │   │   ├── train/
    │   │   ├── val/
    │   │   └── test/
    │   └── data.yaml
    ├── yolo_runs/
    │   └── buildings_v2/
    │       └── weights/
    │           └── best.pt
    └── evaluation_v2/
```

The original aerial photographs are 5000 × 5000 pixels. Each site and historical year is divided into an 8 × 8 grid of 640 × 640 tiles, giving 640 tiles across the five sites and two years.

The combined JSON files contain manually annotated building bounding boxes. The `yolo_data_v2/` directory contains the spatially separated training, validation, and independent test datasets.

Model weights and large image datasets are stored outside GitHub because of storage and imagery redistribution constraints. The notebooks use these files to reproduce the reported results.

The `evaluation_v2/` directory contains per-tile evaluation tables, summary metrics, and figures used in the final analysis.


### The pipeline, end to end

The project consists of four main Jupyter notebooks developed in Google Colab. Together, they cover data exploration, building detection, quantitative evaluation, and historical-change analysis.

#### 1. Explore historical aerial imagery

**Notebook:** `notebooks/01_explore_data.ipynb`

- Mount Google Drive and load the historical aerial photographs.
- Examine the 1935 and 1968 images from five Prince Edward Island study sites.
- Inspect image dimensions, contrast, spatial alignment, and differences in building visibility.
- Prepare for subsequent building-detection experiments.

#### 2. Develop the classical computer vision detector

**Notebook:** `notebooks/02_classical_mthd.ipynb`

The classical approach was developed through several experiments, including:

- Gaussian and bilateral filtering, contrast enhancement, and CLAHE.
- Laplacian of Gaussian (LoG) edge detection and zero-crossing analysis.
- Global and adaptive thresholding with geometric filtering.
- Canny edge detection, probabilistic Hough lines, and Harris corner detection.
- Morphological grouping to generate candidate building bounding boxes.

The final classical candidate detector was applied to 640 × 640 image tiles. It represents a fixed, experimental baseline rather than an optimized building detector.

#### 3. Train and evaluate YOLO11n

**Notebook:** `notebooks/03_yolo.ipynb`

A pretrained YOLO11n model was fine-tuned for building detection using manually annotated 1935 and 1968 aerial-image tiles.

The Version 2 dataset uses geographically separated training, validation, and independent testing locations.

| Split | Images | Annotated boxes |
|---|---:|---:|
| Training | 274 | 902 |
| Validation | 40 | 103 |
| Independent test | 256 | 614 |

An additional 70 images were excluded as a geographic buffer between training and validation locations.

The model was trained for 50 epochs using a 640-pixel input size and a batch size of 4. A prediction confidence threshold of 0.10 was selected using the validation set.

The trained model weights are stored in Google Drive at:

`building_identification_tiles/yolo_runs/buildings_v2/weights/best.pt`

#### 4. Compare methods and investigate historical changes

**Notebook:** `notebooks/04_model_comparison.ipynb`

This notebook compares both approaches using the same independent test images.

The evaluation uses one-to-one matching between predicted and manually annotated bounding boxes at an Intersection over Union (IoU) threshold of 0.50.

**Independent test results:**

| Metric | Classical CV | YOLO11n |
|---|---:|---:|
| Precision | 0.046 | 0.673 |
| Recall | 0.109 | 0.630 |
| F1 score | 0.064 | 0.651 |

**Performance by historical year:**

| Year | Classical CV F1 | YOLO11n F1 |
|---|---:|---:|
| 1935 | 0.036 | 0.092 |
| 1968 | 0.076 | 0.720 |

The notebook also investigates possible historical building changes by:

1. Converting tile-level annotations to coordinates within the original 5000 × 5000 images.
2. Identifying and removing duplicate annotations caused by overlapping tiles.
3. Performing one-to-one spatial matching between 1935 and 1968 building annotations.
4. Comparing matching results at distance thresholds of 10, 20, and 40 pixels.
5. Visually reviewing selected unmatched buildings.

After deduplication, 609 annotated building boxes remained for 1935 and 1,168 for 1968.

At a 40-pixel threshold, 433 of the 1935 annotations had candidate matches in 1968, while 176 remained unmatched.

These unmatched annotations are **not confirmed building disappearances**, because historical image misalignment, annotation incompleteness, and differences in image quality can affect spatial correspondence.

### Which notebook produces each result?

| Figure or result | Notebook | Output |
|---|---|---|
| Preliminary geometric filtering | `02_classical_mthd.ipynb` | `results/west_summerside_geometric_filtering.png` |
| Classical CV vs YOLO11n performance | `04_model_comparison.ipynb` | `evaluation_v2/classical_vs_yolo_test_metrics.png` |
| Detection F1 by historical year | `04_model_comparison.ipynb` | `evaluation_v2/detection_f1_by_year.png` |
| Historical building correspondence | `04_model_comparison.ipynb` | `evaluation_v2/historical_building_correspondence.png` |
| Possible historical building disappearance example | `04_model_comparison.ipynb` | `evaluation_v2/historical_disappearance_example.png` |

The `evaluation_v2/` outputs are generated in Google Drive under `building_identification_tiles/`. Selected figures are also included in the final report.

### Reproducibility and limitations

- The original historical imagery is excluded from GitHub because of redistribution restrictions.
- The original image tiles, annotations, and trained YOLO weights must be available in Google Drive to reproduce the complete analysis.
- YOLO11n was trained using both historical years, but performance was substantially weaker on the 1935 imagery.
- The classical detector was developed experimentally and was not extensively tuned for the final 640 × 640 evaluation tiles.
- Spatial correspondence depends on the matching threshold and does not independently verify building survival or demolition.
- Historical-change conclusions require additional image registration and systematic manual verification.


## Repository layout

The repository is organized into notebooks, documentation, and selected results.

```text
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_explore_data.ipynb
│   ├── 02_classical_mthd.ipynb
│   ├── 03_yolo.ipynb
│   └── 04_model_comparison.ipynb
├── results/
│   └── west_summerside_geometric_filtering.png
└── docs/
    ├── Progress_Report.md
    ├── Project Proposal.pdf
    ├── FINAL_REPORT.md
    └── figures/
```

**Notebooks:** Contain the experimental implementation, model training, independent evaluation, and historical-change analysis.

**Results:** Contains selected figures generated by the experiments.

**Documentation:** Contains the project proposal, progress report, and final written report.

The original aerial imagery, generated image tiles, annotation files, and trained YOLO weights are stored outside the repository in Google Drive.

The final report figures are stored in `docs/figures/` and are referenced from `docs/FINAL_REPORT.md`.


## Data

The project uses the **Building Identification dataset** provided
through the course's Google Drive.

The dataset contains historical aerial imagery from five PEI sites:

- `cardigan_farms`
- `pownal`
- `west_summerside`
- `oleary`
- `kensington`

Each site contains:

| File | Purpose |
|---|---|
| `1935.png` | Historical aerial image from 1935 |
| `1968.png` | Historical aerial image from 1968 |
| `2020_context.png` | Modern reference image for orientation only |
| `info.txt` | Site information |

### Access and availability

The aerial imagery is not committed to this repository because
redistribution is restricted.

To reproduce the experiments, obtain the Building Identification
dataset from the course materials and place it in the Google Drive
folder described in [What data it expects](#what-data-it-expects).

### Image characteristics

- Historical images are 5000 × 5000 pixels.
- Stored pixel spacing is approximately 0.5 metres.
- The 1935 images have softer effective spatial resolution than 1968.
- Although the historical images are approximately aligned, small
  spatial offsets remain between years.
- Shadows, vegetation, roads, and image artifacts can interfere
  with building detection.

### Preprocessing performed in our experiments

For the initial West Summerside experiments, we:

1. Extracted corresponding 200 × 200 pixel regions from the
   1935 and 1968 images.
2. Compared intensity normalization and smoothing methods.
3. Tested LoG edge detection, thresholding, and morphology.
4. Applied geometric filtering to candidate regions.
5. Investigated CLAHE contrast enhancement on smaller rooftop crops.

The original imagery is not modified or overwritten.
Preprocessing is performed on images loaded into the notebook.


## Milestones

| Milestone | Status |
|---|---|
| Team formation and project selection | Completed |
| Project proposal | Completed |
| Initial data exploration | Completed |
| Preliminary classical CV experiments | Completed |
| Progress report | Completed |
| Manual building annotations | Completed |
| YOLO11n training and validation | Completed |
| Independent Classical CV vs YOLO evaluation | Completed |
| Historical annotation matching and visual review | Completed |
| Research poster and presentation | Completed |
| Final written report | In progress | Completed |
| Final repository review and submission | Completed |

The project evolved from an initial proposal involving Classical CV and the Segment Anything Model (SAM) to a completed comparison between Classical CV and YOLO11n. The original proposal and progress report are preserved to document this development.

The historical-change analysis is complete as an exploratory investigation. A verified count of demolished buildings was not established.

## How this repository is graded

<!-- Leave this section in place. It is here so nobody can say they didn't know. -->

The repository is worth **10% of the project mark** and is graded on *how the
work developed*, not only on what it ends up containing. A repository whose
entire history is one commit made the night before the deadline scores poorly
no matter how good the final code is.

| Expectation | What it means |
|---|---|
| Sustained activity | Commits spread across the project period, not bunched at the end |
| Meaningful commit messages | `fix registration drift on 1958 tiles` — not `update`, `stuff`, `asdf` |
| Visible iteration | Things tried, failed, changed. Dead ends are expected — delete them in a later commit rather than hiding that they happened |
| All members contributing | Every member has commits under their own identity |
| Working state at milestones | It runs at the progress report checkpoint, or the README says plainly what does not |
| Reproducibility | The "How to run this" section above, filled in properly |

**Before your first commit:** set your Git identity, or your work will be
credited to somebody else.

```bash
git config user.name  "Your Name"
git config user.email "your@email.com"
```

If you pair-program, say so in the commit message (`co-authored with ...`) so
the history reflects what actually happened.

---

## Use of generative AI

AI use is permitted throughout this project, for code and for prose. **What is
required is disclosure.** Undisclosed use is academic dishonesty; disclosed use
is not.

Keep notes here as you go — Appendix A of the final report asks for this, and
reconstructing it in December from memory is miserable.

AI tools were used during this project to support programming, debugging, documentation, and interpretation of experimental results. All reported quantitative results were obtained from our own historical imagery, manual annotations, and executed experimental notebooks.

### AI tools and contributions

| Tool | Purpose | Where used |
|---|---|---|
| ChatGPT | Explaining computer vision concepts, generating and refining experimental code, and troubleshooting errors | `02_classical_mthd.ipynb`, `03_yolo.ipynb`, `04_model_comparison.ipynb` |
| ChatGPT | Assisting with README documentation, report structure, and technical writing | `README.md`, `docs/FINAL_REPORT.md` |
| Claude | Assisting with the development of tools and supporting code for image-tile annotation | Building annotation workflow |

### Example of an AI-generated error

During the visual inspection of historical building annotations in `04_model_comparison.ipynb`, ChatGPT suggested code that referenced a variable named `DATA` without defining it in the active notebook.

Running the code produced:

```text
NameError: name 'DATA' is not defined
```

We identified the problem by examining the traceback and checking the dataset path used in `01_explore_data.ipynb`.

The code was corrected by explicitly defining the original image directory:

```python
from pathlib import Path
DATA = Path("/content/drive/MyDrive/building_identification")
```

After correcting the path, the historical-image comparison could be executed.

### Verification and limitations

AI-generated suggestions were inspected, executed, and revised during development. We evaluated detector performance using our manually annotated dataset and recorded the observed results.

We also distinguished candidate historical building correspondences from confirmed disappearances, because automated matching alone cannot establish whether a building was demolished.

AI tools assisted the development process but were not treated as independent sources of experimental evidence.
