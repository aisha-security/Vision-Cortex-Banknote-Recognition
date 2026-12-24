# Vision Cortex — Offline Iraqi Banknote Recognition for the Visually Impaired

**Note on Source Code & Dataset:** The source code, trained model weights (`best.pt`), and custom currency dataset are kept in a private repository due to academic guidelines and dataset licensing/privacy consideration. This showcase documents the system architecture, real-world data engineering, mobile integration, and evaluation benchmarks. Happy to walk through the implementation details during technical interviews.

## Overview
> *"Becoming a reliable vision for those without."*

Vision Cortex is an offline, real-time computer vision system built to help visually impaired individuals independently identify Iraqi Dinar (IQD) denominations. Combining a two-stage **YOLOv8s** object detection (`1280×1280` resolution) + **CNN** validation pipeline, a **multilingual voice feedback engine (Kurdish, Arabic, and English)**, and a companion **Flutter mobile prototype**, the system is designed for reliable, accessible, real-world use without requiring an internet connection.

## Key Capabilities

* **100% Offline Inference (Desktop + Dual-Mode Android Companion):** Runs natively as a standalone desktop application (launched via CMD using the laptop's GPU with automatic CPU fallback) alongside a Flutter Android companion supporting both standalone on-device inference (phone NPU) and local-network offloading to the laptop for higher FPS, with zero cloud APIs.
* **Confusion-Free Single-Bill Logic:** Enforces a strict single-bill detection constraint on screen to prevent overlapping bounding boxes and conflicting audio readouts.
* **Multilingual Audio Accessibility:** Delivers clear, real-time spoken denomination feedback in Kurdish, Arabic, and English.
* **Companion Mobile Prototype (Flutter):** Packaged the detection pipeline and voice feedback into a cross-platform Flutter interface for hands-on usability testing.

## System Architecture

### Training & Deployment Pipeline
```text
[ Custom Annotated Dataset (2,100 Real Images) ]
                      │
                      ▼
[ YOLOv8s Training on Google Colab (1280×1280, No Augmentation) ]
                      │
                      ▼
           [ Exported best.pt Weights ]
                      │
                      ▼
[ Live Camera Input (Desktop / Flutter Mobile Prototype) ]
                      │
                      ▼
    [ Two-Stage Detection & Validation Pipeline ]
      ├──► [ Visual Display: Bounding Box + Denomination Label ]
      └──► [ Multilingual TTS Audio Output (KU / AR / EN) ]
```
## Iterative Data Engineering

During initial testing, empirical error analysis revealed classification blind spots between denominations with similar color palettes and wear patterns under low or angled lighting. Rather than relying on synthetic data augmentation (which distorted authentic banknote color profiles), we solved these blind spots through **targeted real-world data collection**:
* **Initial Dataset:** 1,400 manually annotated images across Iraqi banknote denominations.
* **Targeted Real-World Expansion:** Systematically collected and annotated **700 additional edge-case samples** (angled views, natural shadows, folded/worn notes) to reach 2,100 total images, balancing class representation and eliminating blind spots.
* **No Synthetic Augmentation:** Trained directly on authentic, unaugmented images to preserve true color fidelity and prevent false positives between similarly colored denominations.

## Model Experiments & Real-World Evaluation

We ran four structured training experiments across model architectures (`YOLOv8n` vs. `YOLOv8s`), input resolutions (`640×640` vs. `1280×1280`), and augmentation strategies to find the most reliable configuration for live deployment:

| Exp | Model | Resolution | Augmentation | mAP@0.5 | Key Finding |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | YOLOv8n | 640×640 | Default | **0.959** | Strong validation baseline and best nano score, but struggled under live camera motion and lighting shifts |
| **2** | YOLOv8n | 640×640 | None + Oversampling | 0.930 | Oversampling hurt generalization, confirmed synthetic manipulation degraded performance |
| **3** | YOLOv8s | 640×640 | None | 0.958 | Higher model capacity, but no real-world gain over nano at `640×640` |
| **4 (Selected)** | **YOLOv8s** | **1280×1280** | **None** | **0.955** | **Selected as Final Model ✓** Higher resolution eliminated misclassifications on tricky `5K`/`10K` notes in live tests |

### Why Experiment 4 Won Over Higher Static mAP Scores
On paper, Experiments 1 (`0.959`) and 3 (`0.958`) posted slightly higher aggregate `mAP@0.5` scores on static validation splits. However, when evaluated inside the live two-stage detection pipeline under real-world camera motion, shifting lighting, and cluttered backgrounds:
* **Static mAP masked live flaws:** Experiment 1 achieved near-perfect scores on certain denominations in static testing yet repeatedly misclassified notes during live camera movement.
* **Resolution + Authentic Color Fidelity:** Increasing input resolution to **1280×1280** without synthetic color/geometric augmentations preserved fine denomination details and color profiles, resolving confusion between similar notes (`5,000` and `10,000` IQD) and delivering near-zero errors in real-world use.


## Demo & Validation Visuals

### Real-World Edge-Case Detection (Desktop Application)
Tested live under challenging conditions where static-benchmark models struggled. Although the screenshot reflects a single moment in time, the confidence percentage dynamically fluctuates under extreme conditions, occasionally dipping in stability, but never misclassifying one denomination as another.

| Folded / Creased Banknote | Low-Light / Dark Environment |
| :---: | :---: |
| ![Folded Detection](assets/demo_folded.png) | ![Low-Light Detection](assets/demo_dark.png) |
| **Backlit Ceiling Light & Light Streak** | **Same-Color / Camouflage Background** |
| ![Glare Detection](assets/demo_glare.png) | ![Same-Color Background](assets/demo_background.png) |

### Training Evaluation & Confusion Matrix
<p align="center">
  <img src="assets/confusion_matrix_normalized.png" alt="Normalized Confusion Matrix" width="600">
</p>

## Tech Stack

* **Computer Vision & Deep Learning:** Python, YOLOv8s (Ultralytics), OpenCV, PyTorch, Google Colab
* **Data Engineering:** Custom Dataset Curation, Manual Bounding-Box Annotation ([Annotation Tool - LabelImg]), Empirical Error Analysis
* **Accessibility & Prototyping:** Multilingual TTS Audio Synthesis (standard TTS for English & Arabic + [Kurdish TTS](https://www.kurdishtts.com/)), Hardware-Adaptive Execution (GPU / CPU Fallback), Flutter (Android Companion App)


## Contributors

Co-developed as a Computer Science Capstone Project at **Salahaddin University – Erbil**:
* **Aisha Bakhtyar Maghdeed** — [GitHub](https://github.com/aisha-security
) | [LinkedIn](https://www.linkedin.com/in/aisha-bakhtyar-30939932a)
* **Deedan Rashad Fouad** — [GitHub](https://github.com/D99danRashad) | [LinkedIn](https://www.linkedin.com/in/deedan-rashad-5a1820364)
