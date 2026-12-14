# AppleNetV1: Apple Leaf Disease Detection and Prescription

A lightweight, explainable CNN for apple leaf disease diagnosis, with a bilingual (English and Bengali) decision-support web application for farmers.

Master's thesis project, Institute of Information Technology (IIT), Jahangirnagar University. Supervisor: Md. Mahmudur Rahman.

![AppleNetV1 pipeline](AppleNetV1_Pipeline_Flowchart.png)

## Highlights

- **Compact custom CNN**: four convolutional blocks, designed for fast CPU inference.
- **99.33% test accuracy** with **9.6 ms per image** on CPU.
- **Out-of-domain background class** (`Not_Apple_Leaf`) to reduce false positives when users photograph weeds or other foliage.
- **Explainability**: Grad-CAM and Grad-CAM++ heat maps to check that predictions rely on lesions, not background.
- **Apple Doctor AI**: a Streamlit web app that returns the diagnosis and treatment advice in Bengali.

## Dataset

13,470 images in 7 classes, split 80/10/10 (train/validation/test, stratified):

| Source | Content |
|---|---|
| PlantVillage (Hughes and Salathé, 2015) | Laboratory images, uniform background |
| Mendeley Apple Leaf Disease Dataset (Chauhan, 2020) | Orchard images with natural backgrounds and lighting |
| Curated background foliage | 1,915 non-apple leaves (weeds, citrus, tomato, forest leaves) |

Classes: Alternaria, Apple Mosaic, Apple Scab, Black Rot, Cedar Apple Rust, Healthy, Not_Apple_Leaf.

The images are not included in this repository; download them from the original sources.

## Results

| Model | Test accuracy | CPU latency (ms/image) |
|---|---|---|
| ResNet50 | 99.78% | 44.0 |
| EfficientNetB0 | 99.70% | 20.7 |
| DenseNet121 | 99.41% | 51.0 |
| **AppleNetV1 (ours)** | **99.33%** | **9.6** |
| MobileNetV2 | 99.26% | 17.7 |

AppleNetV1 stays within half a percentage point of the most accurate baseline while running 4–5 times faster than ResNet50 and DenseNet121. VGG-16 and VGG-19 were also benchmarked; see `paper.pdf` for full results.

![Confusion matrix](confusion_matrix.png)

## Known limitation

The test set is a random split of the same pooled sources used for training. It does not measure how the model performs on images from a new source, device or region. Cross-source evaluation is planned future work.

## Installation and usage

```bash
git clone https://github.com/Syed-Mominul-Islam/Apple-Leaf-Disease-Detection-and-Prescription.git
cd Apple-Leaf-Disease-Detection-and-Prescription
pip install -r requirements.txt
streamlit run src/app.py
```

Replace `src/app.py` with the name of the Streamlit app file in `src/` if it differs.

## Citation

> S. M. Islam, T. R. Sobur, N. Khatun. AppleNetV1: An Optimized Convolutional Neural Network with Multilingual Decision Support and Dual Explainable AI for Automated Apple Leaf Pathology Diagnosis. Manuscript in preparation, 2026.

## Contact

Syed Mominul Islam: mominulbu56@gmail.com | [mominul.space](https://mominul.space/)
