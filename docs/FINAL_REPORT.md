# Historical Building Detection and Change Analysis in Prince Edward Island Using Classical Computer Vision and YOLO11n

**Authors:** Arjun Sapkota, Sohail Shrestha, Siddhartha Gautam  
**Institution:** University of Prince Edward Island  
**Course:** MCS 3950 — Computer Vision  
**Project option:** 5 — Building Identification  
**Study area:** Cardigan Farms, Pownal, Kensington, O'Leary, and West Summerside, Prince Edward Island  
**Image years:** 1935 and 1968  
**Repository:** https://github.com/UPEI-CS/upei-mcs3950-f2026-computer-vision-group-project-group-5  
**Commit this report describes:** `COMMIT_HASH_TO_ADD`

---

## Abstract

This project compares classical computer vision with a fine-tuned YOLO11n model for detecting buildings in historical aerial photographs from five Prince Edward Island locations. Both methods were evaluated on 256 geographically independent image tiles using manually annotated bounding boxes. YOLO11n achieved an F1 score of 0.651, compared with 0.064 for the classical detector. YOLO11n performed substantially worse on 1935 imagery than on 1968 imagery. Spatial matching of 609 deduplicated 1935 building annotations identified 433 candidate correspondences in 1968 within 40 pixels. The remaining 176 unmatched annotations represent possible changes requiring further verification, not confirmed demolitions.

## 1. Introduction

*Written by: Arjun Sapkota*

Historical aerial photographs provide valuable information about how landscapes and settlements have changed over time. In Prince Edward Island (PEI), photographs from different historical periods can be used to investigate changes in agricultural properties, rural buildings, and developed areas. However, manually identifying individual structures across large aerial photographs is time-consuming, and automated detection is challenging because of variations in image quality, contrast, shadows, and building appearance.

This project investigates the identification of buildings in aerial photographs from 1935 and 1968 across five PEI study sites. Our main research question is: **How reliably can classical computer vision and YOLO11n detect buildings in historical aerial imagery, and can spatial correspondence between annotated buildings reveal potential disappearances over time?**

We compare two fundamentally different detection approaches. The first uses traditional image-processing techniques, including edge detection, corner detection, line detection, and geometric filtering. The second uses YOLO11n, a deep-learning object detector fine-tuned on manually annotated historical images.

Our contributions are threefold. First, we developed and evaluated both methods on the same geographically independent test dataset. Second, we measured how detection performance differs between the 1935 and 1968 photographs. Third, we investigated historical building correspondence through duplicate removal, one-to-one spatial matching, and visual examination of selected locations.

The study demonstrates both the potential of automated building detection and the limitations of interpreting historical changes from imperfect imagery.
