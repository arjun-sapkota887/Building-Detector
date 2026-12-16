# Historical Building Detection and Change Analysis in Prince Edward Island Using Classical Computer Vision and YOLO11n

**Authors:** Arjun Sapkota, Sohail Shrestha, Siddhartha Gautam  
**Institution:** University of Prince Edward Island  
**Course:** MCS 3950 — Computer Vision  
**Project Option:** 8 — Building Identification  
**Study Sites:** Cardigan Farms, Pownal, Kensington, O'Leary, and West Summerside, Prince Edward Island  
**Repository:** https://github.com/UPEI-CS/upei-mcs3950-f2026-computer-vision-group-project-group-5  
**Commit this report describes:** `19d0ba92c966d82e6a877bc53970d2321494b941`

---

## Abstract

This project compares classical computer vision with a fine-tuned YOLO11n model for detecting buildings in historical aerial photographs from five Prince Edward Island locations. Both approaches were evaluated on 256 independent image tiles using manually annotated bounding boxes. YOLO11n achieved an F1 score of 0.651, compared with 0.064 for classical computer vision. YOLO11n performed substantially worse on 1935 imagery than on 1968 imagery. Spatial matching identified 433 candidate correspondences among 609 deduplicated 1935 building annotations within 40 pixels. The remaining 176 unmatched annotations represent potential historical changes requiring further verification, not confirmed demolitions.

## 1. Introduction

*Written by: Arjun Sapkota*

Historical aerial photographs provide useful information about how buildings, farms, and settlements have changed over time. In Prince Edward Island (PEI), comparing photographs from different years can help identify changes in rural landscapes and developed areas. However, manually identifying buildings across large aerial photographs is time-consuming, and automated detection is difficult because of variations in image quality, shadows, vegetation, and building appearance.

This project examines historical aerial photographs from 1935 and 1968 across five PEI study sites. Our main research question is: **How reliably can classical computer vision and YOLO11n detect buildings in historical aerial imagery, and can spatial matching identify potential building disappearances between 1935 and 1968?**

We compare two fundamentally different approaches. The first uses traditional image-processing and geometric techniques to generate candidate building regions. The second uses YOLO11n, a deep-learning object detector fine-tuned on manually annotated historical photographs.

Our main contributions are the implementation and comparison of these approaches on the same independent test dataset, an evaluation of how detection performance changes between 1935 and 1968, and an exploratory historical-change analysis using spatial correspondence between manually annotated buildings.

## 2. Related Work

*Written by: Sohail Shrestha*

Our project builds on the computer vision techniques taught in MCS 3950. For the classical approach, we used image filtering, Laplacian of Gaussian (LoG), Canny edge detection, Hough line detection, Harris corner detection, and morphological operations covered in the course lectures and labs [1]. We combined these techniques to identify rectangular regions that could represent building rooftops in historical aerial photographs.

For the deep-learning approach, we followed the object-detection concepts introduced in Lecture 15 and the YOLO implementation covered in Assignment Lab 9 [2]. We adapted the lab procedure by creating our own building annotations, preparing geographically separated training, validation, and test datasets, and fine-tuning a pretrained YOLO11n model.

We used the Ultralytics library [3] to train and run YOLO11n. While the course examples demonstrate general object detection, our implementation focuses on relatively small buildings in historical grayscale aerial photographs.

Our work extends these course exercises by comparing classical computer vision and YOLO11n on the same independent test dataset and investigating possible historical changes using spatial matching.

## 3. Dataset and Preprocessing

*Written by: Siddhartha Gautam*

The project uses historical aerial photographs from the Building Identification dataset provided through the course and associated with UPEI's GeoREACH Lab [4]. We examined five PEI locations: Cardigan Farms, Pownal, Kensington, O'Leary, and West Summerside.

Each study site contains grayscale aerial photographs from 1935 and 1968. The images are 5000 × 5000 pixels, with a nominal stored pixel spacing of approximately 0.5 metres. Each image therefore represents approximately 2.5 km × 2.5 km, or 625 hectares, assuming the stated pixel spacing corresponds to the ground sampling distance. The two historical images for each location are approximately aligned, although small positional differences remain. The 1935 photographs generally contain softer image detail than the 1968 photographs.

### Image tiling and annotations

We divided each original image into 640 × 640-pixel tiles. Each site and year produced 64 tiles, resulting in 640 image tiles across the five sites and two historical years.

The final row and column overlap neighboring tiles because 5000 is not divisible by 640. This ensures the original photographs are fully covered without discarding the image boundaries.

Buildings were manually annotated using bounding boxes around recognizable rooftops. The annotations were saved in JSON files, with empty lists representing tiles where no building was annotated.

The combined annotation files contained 616 building boxes for 1935 and 1,192 for 1968 before duplicate removal.

### Training, validation, and testing

To reduce geographic data leakage, we separated the dataset by geographic tile locations. Tiles from the same location in 1935 and 1968 were assigned to the same split.

| Dataset split | Image tiles | Building boxes |
|---|---:|---:|
| Training | 274 | 902 |
| Validation | 40 | 103 |
| Independent test | 256 | 614 |

An additional 70 images were excluded as a geographic buffer. The independent test images came from O'Leary and West Summerside, while the training and validation data were drawn from the other three sites.

The original imagery was not modified or overwritten. All generated tiles, annotations, and trained model weights were stored in Google Drive.

## 4. Methods

*Written by: Arjun Sapkota*

Our methodology consists of image preparation, classical building detection, YOLO11n training, independent evaluation, and historical building matching.

### 4.1 Classical computer vision

The classical approach was developed in `notebooks/02_classical_mthd.ipynb` and evaluated in `notebooks/04_model_comparison.ipynb`.

We experimented with contrast normalization, Gaussian and bilateral filtering, and CLAHE to improve the visibility of rooftops. We also investigated Laplacian of Gaussian (LoG) responses, thresholding, and morphological operations to separate potential building regions from the background.

The final classical candidate-detection approach combined LoG-based processing, Canny edge detection, probabilistic Hough line detection, Harris corner detection, and morphological grouping. Candidate bounding boxes were generated using geometric information.

The objective was to identify rooftop-like regions without requiring a trained neural network. However, roads, field boundaries, vegetation, and shadows frequently produced similar image features. The classical pipeline was used as a fixed experimental baseline rather than an extensively optimized detector.

### 4.2 YOLO11n building detection

The second approach used YOLO11n through the Ultralytics library [3]. The implementation is documented in `notebooks/03_yolo.ipynb`.

We started with pretrained YOLO11n weights and fine-tuned the model using our manually annotated building images. All buildings were assigned one object class, `building`, without distinguishing farmhouses, barns, or smaller outbuildings.

The Version 2 model used the following principal training settings:

| Parameter | Value |
|---|---|
| Model | YOLO11n |
| Training epochs | 50 |
| Image size | 640 × 640 |
| Batch size | 4 |
| Random seed | 0 |
| Training device | NVIDIA Tesla T4 GPU |

The model was trained using images from both historical years. After training, we evaluated multiple prediction-confidence thresholds on the validation dataset. A confidence threshold of 0.10 achieved the highest tested validation F1 score of 0.500 and was selected for independent testing.

The trained model was saved in Google Drive for subsequent evaluation.

### 4.3 Model evaluation

Both approaches were evaluated using the same 256 independent test tiles and manually annotated ground-truth boxes.

We measured prediction accuracy using Intersection over Union (IoU), which compares the overlapping area of a predicted bounding box with its corresponding ground-truth box.

A detection was considered correct when IoU was at least 0.50. We used one-to-one matching so that each ground-truth building could be matched to at most one prediction.

We calculated precision, recall, and F1 score from true positives (TP), false positives (FP), and false negatives (FN).

Precision measures how many predicted buildings were correct, while recall measures how many annotated buildings were detected. F1 combines precision and recall into one score.

The same evaluation procedure was applied to both methods to ensure a consistent comparison.

### 4.4 Historical building matching

After evaluating the detectors, we investigated possible historical building changes using the manually annotated building boxes rather than YOLO predictions. This was necessary because YOLO performed poorly on the 1935 imagery.

We converted bounding boxes from tile coordinates into positions within the original 5000 × 5000 images. We then identified overlapping annotations caused by image tiling and removed duplicate building boxes.

Finally, we matched buildings between 1935 and 1968 using one-to-one spatial correspondence based on bounding-box centre distances. We tested matching thresholds of 10, 20, and 40 pixels to examine how sensitive the results were to positional differences.

## 5. Experiments and Results

*Written by: Sohail Shrestha.*

### 5.1 Classical CV versus YOLO11n

Our first experiment compared the ability of both approaches to identify buildings in geographically independent test images.

The test dataset contained 256 image tiles and 614 manually annotated building boxes. Both methods were evaluated at IoU ≥ 0.50.

**Table 1. Independent test performance for Classical CV and YOLO11n.**

| Metric | Classical CV | YOLO11n |
|---|---:|---:|
| True positives | 67 | 387 |
| False positives | 1,404 | 188 |
| False negatives | 547 | 227 |
| Precision | 0.046 | 0.673 |
| Recall | 0.109 | 0.630 |
| F1 score | 0.064 | 0.651 |

![Figure 1. Classical CV and YOLO11n performance on 256 independent test images. YOLO11n achieved substantially higher precision, recall, and F1.](figures/classical_vs_yolo_test_metrics.png)

YOLO11n substantially outperformed the classical approach. The classical method produced many false positives, particularly where roads, vegetation, and field boundaries resembled rooftop features. YOLO11n identified more annotated buildings while producing fewer incorrect detections.

### 5.2 Detection performance across historical years

Our second experiment examined whether the acquisition year affected detection performance.

**Table 2. F1 scores for each historical year.**

| Method | 1935 F1 | 1968 F1 |
|---|---:|---:|
| Classical CV | 0.036 | 0.076 |
| YOLO11n | 0.092 | 0.720 |

![Figure 2. Building-detection F1 scores by historical year. Both methods performed worse on 1935 imagery, with a particularly large reduction for YOLO11n.](figures/detection_f1_by_year.png)

YOLO11n performed considerably better on 1968 photographs than on 1935 photographs. Its recall decreased from 0.768 in 1968 to 0.051 in 1935, indicating that many older buildings were missed.

The difference is consistent with the softer appearance of the 1935 imagery and suggests that image quality and historical domain differences strongly affect detection reliability.

### 5.3 Historical building correspondence

Our third experiment investigated which manually annotated 1935 buildings had nearby annotated counterparts in 1968.

After removing duplicate annotations from overlapping tiles, we obtained 609 unique annotated building boxes from 1935 and 1,168 from 1968.

One-to-one spatial matching produced the following results:

| Maximum centre distance | Candidate matches | Unmatched 1935 boxes |
|---|---:|---:|
| 10 pixels | 212 | 397 |
| 20 pixels | 355 | 254 |
| 40 pixels | 433 | 176 |

![Figure 3. Candidate historical building correspondences at a 40-pixel distance threshold across the five PEI sites. Unmatched annotations are not confirmed demolitions.](figures/historical_building_correspondence.png)

The results were highly sensitive to the matching threshold. Increasing the maximum distance from 10 to 40 pixels increased the number of candidate matches from 212 to 433.

At the 40-pixel threshold, 176 of the 609 deduplicated 1935 annotations remained unmatched. These cannot automatically be considered demolished buildings because some differences may result from image misalignment, missing annotations, or changes in rooftop appearance.

### 5.4 Visual inspection of possible disappearances

We visually examined 14 selected locations where 1935 building annotations lacked matches within 40 pixels.

Four examples were classified as strong possible-disappearance candidates, two as possible disappearances, two as possible changes or misalignment, and six as uncertain.

For example, at West Summerside, a recognizable rectangular rooftop was visible in a 1935 photograph, while the corresponding location in the 1968 photograph appeared substantially different.

These observations support the possibility of historical building changes but do not establish a verified demolition count. The selected examples were not a random sample, so their classifications cannot be generalized to all unmatched annotations.

## 6. Discussion

*Written by: Siddhartha Gautam*

Our results demonstrate that YOLO11n was substantially more reliable than the classical pipeline for detecting buildings in the independent test images. The learned detector achieved an overall F1 score of 0.651, compared with 0.064 for the classical approach.

The classical method struggled because roads, vegetation, shadows, and field boundaries frequently produced edge and geometric features similar to buildings. Although combining multiple classical techniques helped generate candidate regions, these features were not sufficiently distinctive to identify rooftops reliably. The classical detector was also not extensively optimized for the final evaluation tiles.

YOLO11n provided much stronger overall performance, but its results differed considerably between historical years. The very low recall on the 1935 images suggests that a detector trained on mixed historical imagery may still struggle when older photographs have lower effective resolution and different visual characteristics.

This difference is especially important for historical-change analysis. Comparing raw YOLO building counts between years could create the false impression that many buildings appeared or disappeared simply because detection performance changed.

Spatial matching of manual annotations offered a more appropriate exploratory approach, but the results remained sensitive to distance thresholds and image alignment. Even a building without a nearby 1968 annotation cannot be considered demolished without visual verification.

The major limitations of our study include historical image quality, potential annotation errors, imperfect registration, and limited manual verification of possible changes.

Future improvements could include better image registration, more training examples from 1935, additional annotation-quality checks, and systematic visual review of all unmatched structures.

## 7. Conclusions

*Written by: Arjun Sapkota.*

This project compared classical computer vision with YOLO11n for identifying buildings in historical aerial photographs from five Prince Edward Island sites.

YOLO11n achieved substantially better independent-test performance, with an F1 score of 0.651 compared with 0.064 for the classical detector. However, its performance was much weaker on 1935 imagery, demonstrating the challenges of applying automated building detection across different historical image conditions.

Spatial matching identified 433 candidate correspondences among 609 deduplicated 1935 building annotations within 40 pixels, while 176 remained unmatched. Visual inspection revealed possible historical building disappearances, but a verified demolition total could not be established.

Overall, the project demonstrates the advantages of deep-learning detection while highlighting the importance of image quality, accurate annotations, and spatial alignment when studying historical landscape changes.

---

## Statement of Review

**Pending review and approval by all three team members.**

*All three members have read the whole report and agree that it describes our own work accurately.*

**Arjun Sapkota —  approved**  
**Sohail Shrestha — approved**  
**Siddhartha Gautam — approved**

---

## References

[1] MCS 3950 Computer Vision, “Spatial Filtering, Edge Detection, Segmentation, and Feature Detection,” course lecture and lab materials, University of Prince Edward Island, Fall 2026.

[2] MCS 3950 Computer Vision, “L15: Object Detection” and “AL9: YOLO Object Detection,” course materials, University of Prince Edward Island, Fall 2026.

[3] Ultralytics, “YOLO11: Models, Benchmarks and Usage Examples.” [Online]. Available: https://docs.ultralytics.com/models/yolo11/

[4] GeoREACH Lab, University of Prince Edward Island, historical PEI aerial imagery provided through MCS 3950 course materials, 1935 and 1968. *Exact dataset citation to be confirmed from the course source.*

---

## Appendix A — Use of Generative AI

Generative AI tools were used during this project to assist with understanding computer vision concepts, writing and debugging Python code, interpreting experimental results, and preparing documentation.

### Tools and their contributions

**ChatGPT:** Used throughout the project to explain computer vision techniques, assist with notebook implementation, troubleshoot errors, develop visualizations, and help organize the README and final report.

**Claude:** Assisting with the development of tools and supporting code for image-tile annotation.

AI-assisted work was applied to the group's own historical imagery and manually annotated dataset. All reported experimental results were obtained from code executed in Google Colab rather than invented or estimated by AI.

### Example of an incorrect AI-generated suggestion

During the historical building-change analysis, ChatGPT generated a visual inspection cell for `04_model_comparison.ipynb` that referenced a variable named `DATA`.

However, that variable had not been defined in the active notebook, causing the following error:

```text
NameError: name 'DATA' is not defined
```

We identified the error by inspecting the traceback and checking the source-image path in `01_explore_data.ipynb`. We corrected the code by explicitly defining the image directory:

```python
from pathlib import Path
DATA = Path("/content/drive/MyDrive/building_identification")
```

The corrected code successfully loaded the original historical aerial photographs.

Another important limitation involved interpreting historical building matches. Spatial matching initially suggested that some buildings might have disappeared, but unmatched annotations do not establish actual demolition. We therefore used cautious terminology and visual inspection rather than reporting unverified building-loss totals.

### Verification of AI-assisted work

We checked AI-generated code by executing the notebook cells, reviewing errors, verifying dataset paths, comparing calculated results with saved outputs, and inspecting visualizations.

AI was used as an assistance tool rather than a replacement for experimental execution or independent verification. The team remains responsible for the correctness of the final report and the results it presents.
