# 5054241014 Instance Segmentation

Instance segmentation experiment comparing **YOLO11n-seg**, **Mask R-CNN (ResNet-50 FPN)**, and **Mask2Former (Swin-Tiny)** under **pretrained** vs **random initialization** (NRP digit 4).

**Author:** Jonathan Anderson Manurung  
**NRP:** 5054241014  
**Class:** N

## Overview

This project evaluates how pretrained weights affect instance segmentation mask AP across three architecture families:

- **YOLO11n-seg** — one-stage CNN
- **Mask R-CNN ResNet-50 FPN** — two-stage CNN
- **Mask2Former Swin-Tiny** — transformer-based segmentation

Six runs total (3 architectures × 2 initialization conditions), each trained for **20 epochs** at **512×512** with **seed 42**.

## Datasets

| Dataset | Split / Size | Use |
|---|---:|---|
| Panoptic Indoor Segmentation v5 | 397 train, 166 valid, 359 official test; 74 canonical classes | Training, validation, official evaluation |
| Personal COCO indoor dataset | 40 photos, 356 instances, 42 active classes | External evaluation only (not used for training) |

The personal dataset is included as `Independent Objects in Photos.v1-40-annotated-photos-for-coco-export.coco/`.

## Experiment Setup

- **Notebook:** `5054241014_Instance_Segmentation.ipynb`
- **Experiment tag:** `e20_img512_common_coco`
- **Compute:** Google Colab, NVIDIA Tesla T4 (14.6 GB VRAM), CUDA, AMP enabled
- **Evaluation:** `pycocotools` COCOeval, mask AP @ IoU 0.50:0.05:0.95, AP50, AP75, `maxDets=100`
- **Execution:** 3 Colab sessions on **2026-11-23** due to Colab time limits  
  - Run 1: completed YOLO11n-seg (pretrained + scratch)  
  - Run 2: completed Mask R-CNN and Mask2Former (pretrained + scratch), with retrain/fix until done  
  - Run 3: uploaded-image inference and evaluation

## Key Results (Official Test, COCOeval)

| Model | Init | Mask mAP (%) | AP50 (%) | AP75 (%) |
|---|---|---:|---:|---:|
| YOLO11n-seg | Pretrained | 8.3400 | 13.5000 | 8.6000 |
| YOLO11n-seg | Scratch | 0.0000 | 0.0000 | 0.0000 |
| Mask R-CNN | Pretrained | 6.1100 | 10.7000 | 5.9000 |
| Mask R-CNN | Scratch | 0.4700 | 1.1000 | 0.5000 |
| Mask2Former | Pretrained | 4.2892 | 6.8111 | 4.3093 |
| Mask2Former | Scratch | 4.2288 | 7.0711 | 4.2571 |

> Values are from notebook COCOeval outputs. Some CSV artifacts in `3/` were produced by earlier TorchMetrics evaluations; they are kept as provenance/conflict artifacts and are not mixed into the main results.

## Repository Structure

```text
.
├── 1/                                      # Run 1 output artifacts
├── 2/                                      # Run 2 output artifacts (includes drive-download batches)
├── 3/                                      # Merged canonical artifacts used by notebook/report
│   ├── ambiguous/                          # Unresolved/conflicting artifacts kept separate
│   ├── evaluation_cache/                   # Mask2Former evaluation cache
│   ├── five_failure_cases/                 # Failure-case diagnostics (provenance caveat)
│   ├── logbook.csv                         # 3-session execution log
│   └── MERGE_MANIFEST.md                   # Merge provenance and conflict notes
├── Independent Objects in Photos.v1-40-annotated-photos-for-coco-export.coco/
├── 5054241014_Instance_Segmentation.ipynb
├── 5054241014_Instance_Segmentation_Report.docx
├── 5054241014_Instance_Segmentation_Report.pdf
└── README.md
```

## How to Run

1. Open `5054241014_Instance_Segmentation.ipynb` in Google Colab (GPU runtime recommended).
2. Configure dataset paths/checkpoints as needed for your Drive/environment.
3. Run training/evaluation cells in order. The notebook expects the `e20_img512_common_coco` experiment layout.
4. Review outputs in the configured output directory and compare with merged artifacts in `3/`.

## Notes / Caveats

- **Source priority:** Notebook outputs are primary; `3/` artifacts supplement logs/metadata/cache. Conflicts are documented in `3/MERGE_MANIFEST.md`.
- **Metric evaluator:** Main report uses `pycocotools` COCOeval; older TorchMetrics CSVs are not mixed into main tables.
- **Mask2Former timing:** Notebook cell 41 timing takes precedence over older timing files where conflicting.
- **Failure-case diagnostics:** `3/five_failure_cases/` includes INT8 engine diagnostics with a different model/provenance than the canonical 6-run set; treat as diagnostic only.
- **Ambiguous logs:** `3/ambiguous/training_log (1).csv` and `(2).csv` are kept separate due to unconfirmed identity/format differences.

## Reports

- [`5054241014_Instance_Segmentation_Report.pdf`](./5054241014_Instance_Segmentation_Report.pdf)
- [`5054241014_Instance_Segmentation_Report.docx`](./5054241014_Instance_Segmentation_Report.docx)
