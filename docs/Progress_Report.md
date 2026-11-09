
# MCS 3950 — Project Progress Report

**Team:** Arjun Sapkota, Sohail Shrestha, Siddhartha Gautam  
**Project option:** Option 8 — Building Identification  
**Image set / study site:** Five PEI sites; initial experiments on West Summerside  
**Repository:** https://github.com/UPEI-CS/upei-mcs3950-f2026-computer-vision-group-project-group-5

---

## 1. Research question

Across five Prince Edward Island sites, how many farmhouses and outbuildings present in 1935 had disappeared by 1968? We compare a classical computer vision pipeline with the Segment Anything Model (SAM) to evaluate building detection accuracy and identify where each approach fails. Following proposal feedback, we will distinguish farmhouses and outbuildings where possible, label ambiguous structures as uncertain, and evaluate both approaches against independent manual annotations using precision, recall, F1-score, IoU, and count error. The research question remains unchanged, but our initial experiments focus on a West Summerside crop before extending detection to all five sites.


## 2. What we have built so far

Our current implementation focuses on the classical computer vision
approach. We explored all five study sites and developed an experimental
building-detection pipeline using a 200 × 200 pixel crop from West
Summerside.

| Step | What it does | Method / tool | Status |
|---|---|---|---|
| 1 | Load and inspect historical imagery | OpenCV, NumPy, Matplotlib | Completed for five sites |
| 2 | Extract corresponding 1935/1968 crops | NumPy array slicing | Completed |
| 3 | Reduce noise and improve contrast | Gaussian/bilateral filters, CLAHE | Tested |
| 4 | Detect and connect candidate boundaries | LoG, zero-crossings, morphology | Tested; fragmented edges |
| 5 | Segment and filter candidate regions | Otsu, adaptive thresholding, contour geometry | Tested; unreliable detections |
| 6 | Segment buildings with deep learning | SAM | Not started |
| 7 | Evaluate detections and historical loss | Manual labels, F1, IoU, count error, spatial matching | Not started |

The implemented experiments are documented in
`notebooks/02_classical_mthd.ipynb`. The deep-learning comparison and
quantitative evaluation are the next development stages.



## 3. Results to date

Initial experiments on the West Summerside crop show that
preprocessing choices strongly influence the detected boundaries.
With LoG smoothing at sigma = 1.5 and a zero-crossing threshold
of 5, edge pixels represented 5.12% of the 1935 crop and
12.94% of the 1968 crop. The sharper 1968 imagery produced
more detected edges under identical parameters.

We also tested adaptive thresholding followed by geometric
filtering on the 1968 crop. Of 91 segmented contours, only two
passed the area, aspect-ratio, and rectangularity constraints.
Visual inspection showed that neither correctly isolated the
main building rooftop.

![Geometric filtering on the 1968 West Summerside crop](../results/west_summerside_geometric_filtering.png)

**Figure 1.** Original 1968 West Summerside crop (left),
adaptive threshold mask (centre), and filtered candidates
(green boxes, right). Two of 91 contours passed the geometric
filters, but the main rooftop was missed. Produced by
`notebooks/02_classical_mthd.ipynb`, Experiment 10.

These results are preliminary and based on visual inspection,
not annotated ground truth. Building-level precision, recall,
F1-score, IoU, and count error have not yet been measured.



## 4. Problems and dead ends

**1. Fragmented LoG edges:** LoG detected boundaries around
buildings, roads, and vegetation rather than buildings alone.
At lower smoothing scales, the edge maps became noisy;
at higher scales, useful building details disappeared.
Morphological closing connected some edges but also merged
unrelated regions.

**2. Unreliable building segmentation:** Global and adaptive
thresholding often combined rooftops with surrounding
features. Filtering contours by area, aspect ratio, and
rectangularity removed many false candidates but also
missed the main rooftop. We will investigate alternative
segmentation strategies and evaluate them against manual
building annotations.

**3. Differences between historical images:** The 1935
imagery is softer than 1968, making smaller structures
and rooftop boundaries harder to identify. CLAHE improved
local contrast but did not restore missing spatial detail.
We will account for these differences when comparing
methods and matching buildings across years.



## 5. Plan to the posters

| Task | Responsible | Deadline |
|---|---|---|
| Create independent farmhouse/outbuilding annotations across selected tiles | All members | Nov 15 |
| Improve classical detection and test on additional sites | Arjun | Nov 20 |
| Implement SAM mask generation and geometric filtering | Sohail / Siddhartha (proposed) | Nov 23 |
| Compare methods using precision, recall, F1, IoU, and count error | All members | Nov 29 |
| Match 1935 and 1968 building detections and verify apparent losses | All members | Dec 2 |
| Prepare poster, figures, and presentation | All members | Dec 4 |

We will use independently annotated buildings as ground truth
and apply consistent evaluation criteria to both methods.
If time is limited, we will prioritize three representative
sites rather than report unverified results from all five.


## 6. Who did what

- **Arjun Sapkota:** Developed and evaluated classical CV experiments, including LoG, morphology, thresholding, geometric filtering, and CLAHE; documented findings and generated Figure 1.
- **Sohail Shrestha:** Created explore_data notebook and classical_mthd noteboook. Loaded the images from the drive. And set up the environment for classical method exploration.
- **Siddhartha Gautam:** Loaded and uploaded the images of the two different years and five different sites. Tried cropping the image to certain pixels for pre-processing.



## 7. Repository status

The repository contains `notebooks/01_explore_data.ipynb`
for dataset exploration and `notebooks/02_classical_mthd.ipynb`
for preliminary classical CV experiments. Both use Google Colab
and require the course imagery in Google Drive.
Experiment 10 of the classical notebook generates Figure 1.

The classical experiments run, but reliable building detection,
SAM implementation, independent evaluation, and historical
building matching are unfinished. The README documents the
required setup, dataset paths, current limitations, and AI use.
The original aerial imagery is excluded from the repository.
