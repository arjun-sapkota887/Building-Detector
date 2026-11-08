
# Detecting Rural Building Loss in PEI Aerial Imagery

**Team:** Arjun Sapkota, Sohail Shrestha, Siddhartha Gautam  
**Project option:** 8 — Building Identification

**Research question:** Across five PEI sites, how many farmhouses and outbuildings present in 1935 had disappeared by 1968? We will compare a classical computer vision pipeline with the Segment Anything Model (SAM) to determine which approach more reliably detects buildings and where each method fails.

---

## Status

**In progress — Classical computer vision experiments**

- Loaded and explored the 1935 and 1968 aerial images from five PEI study sites.
- Selected a West Summerside farmstead for initial experiments.
- Tested contrast enhancement, Gaussian and bilateral filtering, and CLAHE.
- Implemented LoG edge detection, morphological closing, and contour analysis.
- Compared Otsu and adaptive thresholding with geometric filtering.
- Generated a preliminary building-candidate detection figure.
- Initial results show that buildings are difficult to isolate reliably from roads, vegetation, and shadows.

**Current limitations:** The classical pipeline is experimental and does not yet provide reliable building counts. Ground-truth evaluation, SAM segmentation, and historical building matching remain to be implemented.

Last updated: 2026-11-08

---

## How to run this

> This section is graded. A reader who has never seen your project should be
> able to reproduce your figures from it.


### What you need

The project currently uses Python, OpenCV, NumPy, Matplotlib,
and Google Colab.

**Recommended environment:** Google Colab (Python 3).

1. Open the notebook from the repository in Google Colab.
2. Connect your Google Drive containing the Building Identification dataset.
3. Run the notebook cells from top to bottom.

Google Colab already includes the main libraries used in our current
experiments. A standard CPU runtime is sufficient for the classical
computer vision notebooks. GPU requirements for SAM will be documented
when that method is implemented.

For local Python environments, install dependencies using:

```bash
pip install -r requirements.txt
```

The current notebooks are configured for Google Colab. Running them
locally requires changing the dataset path and removing or adapting
the Google Drive mounting code.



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


### The pipeline, end to end

The current implementation uses Jupyter notebooks in Google Colab.

**1. Explore the dataset**

Notebook: `notebooks/01_explore_data.ipynb`

- Mount Google Drive and locate the dataset.
- Load the 1935 and 1968 aerial images.
- Check image dimensions and compare the five study sites.

**2. Experiment with classical building detection**

Notebook: `notebooks/02_classical_mthd.ipynb`

- Select an aligned 200 × 200 pixel crop from West Summerside.
- Compare normalization, Gaussian smoothing, and bilateral filtering.
- Apply Laplacian of Gaussian (LoG) edge detection.
- Experiment with edge thresholds and smoothing scales.
- Test morphological closing and analyze contours.
- Compare global Otsu and adaptive thresholding.
- Filter candidate regions using area, aspect ratio, and rectangularity.
- Examine rooftop details and test CLAHE contrast enhancement.

**3. Save the preliminary result**

Run Experiment 10 in `02_classical_mthd.ipynb`.

The experiment saves:

`results/west_summerside_geometric_filtering.png`

Note: When run in Colab, this figure is saved relative to
the notebook's current working directory. It must be copied
into the repository's `results/` folder separately.

**Current limitations**

The classical pipeline is experimental. It does not yet produce
validated building counts. SAM-based detection, manual ground-truth
evaluation, and 1935–1968 building matching are planned.

### Which script produces which figure

| Figure / table | Produced by | Description |
|---|---|---|
| Figure 1 — Geometric filtering | `notebooks/02_classical_mthd.ipynb`, Experiment 10 | Adaptive thresholding and geometric filtering on the 1968 West Summerside crop |

**Figure 1: Preliminary geometric filtering result**

![Preliminary geometric filtering result](results/west_summerside_geometric_filtering.png)

Adaptive thresholding generated 91 contours in the 1968 crop.
Two passed the geometric filters, but neither correctly isolated
the main rooftop. This demonstrates the limitations of
brightness-based building segmentation.


## Repository layout

```
data/           imagery — NOT committed, see below
notebooks/      exploration and figure generation
src/            the pipeline: code that runs start to finish
results/        small output artefacts (numbers, plots) that the report uses
docs/           proposal, progress report, final report
```

<Adjust this to match what you actually do. An accurate three-line layout beats
an aspirational ten-line one.>

---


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

| Milestone | Due | Done |
|---|---|---|
| Team formation & project ranking | Fri Sept 25 | [x] |
| Project proposal (1 page) | Mon Oct 5 | [x] |
| Initial data exploration | Nov 2026 | [x] |
| Preliminary classical CV experiments | Nov 2026 | [x] |
| Progress report (2–3 pages + repo link) | Mon Nov 9 | [x] |
| Manual ground-truth annotation and evaluation | In progress | [ ] |
| SAM-based building detection | Planned | [ ] |
| Poster session — Day 1 | Mon Dec 7 | [ ] |
| Poster session — Day 2 | Wed Dec 9 | [ ] |
| Final report (6–8 pp, IEEE format) | Wed Dec 16 | [ ] |
| Repository development history | Wed Dec 16 | [ ] |

---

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


| Tool | Used for | Where it shows up |
|---|---|---|
| ChatGPT | Explaining classical computer vision concepts, assisting with experimental Python code, troubleshooting, and interpreting results | `notebooks/02_classical_mthd.ipynb` |
| ChatGPT | Assisting with notebook documentation, README wording, and progress report preparation | `notebooks/02_classical_mthd.ipynb`, `README.md`, `docs/progress_report.md` |
