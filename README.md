

# 🧠 GANs for Healthcare Data Augmentation with Explainable AI

<p align="center">
  <img src="assets/gan_xai_banner.png" alt="GAN + XAI Banner" width="700"/>
</p>

## 📌 Overview

This project evaluates **Generative Adversarial Networks (GANs) and their variants** for **healthcare data augmentation** across two domains:

* **ECG signals (time-series)**
* **X-ray images (medical imaging)**

It also integrates **saliency-based Explainable AI (XAI)** to improve interpretability, training stability, and feature relevance.

---

## 📂 Repository Structure

```
GAN/
│
├── ECG GAN/                  # GANs for ECG signals
│   ├── ECG_classical.ipynb
│   ├── ECG_VAE.ipynb
│   ├── ECG_wgan.ipynb
│
├── X-Rays GAN/               # GANs for Chest X-rays
│   ├── BiLSTMGAN.ipynb
│   ├── CLASSICALGAN.ipynb
│   ├── DCGAN.ipynb
│   ├── VAEDCGAN.ipynb
│   ├── WGAN.ipynb
│
├── GAN_Report.pdf            # Detailed project report
└── README.md                 # Documentation
```

---

## 🚀 GAN Variants Implemented

* **Classical GAN** – baseline model.
* **DCGAN** – convolution-based GAN for high-quality images.
* **WGAN** – improved stability using Wasserstein distance.
* **BiLSTM-DCGAN** – captures sequential dependencies in ECG.
* **VAE-GAN** – combines VAE + GAN for diverse and robust samples.

---

## 🛠️ Methodology

<p align="center">
  <img src="assets/architecture_diagram.png" alt="GAN Architecture" width="650"/>
</p>

1. **Data Sources**

   * NIH Chest X-ray dataset.
   * PhysioNet ECG dataset.

2. **Preprocessing**

   * **X-rays**: Resizing, normalization, noise removal.
   * **ECG**: Filtering, segmentation, normalization, time-series augmentation.

3. **Training Setup**

   * GANs trained on both datasets.
   * Saliency-based gradient modulation applied.

---

## 📊 Results

<p align="center">
  <img src="assets/results_samples.png" alt="GAN Results" width="700"/>
</p>

* **FID scores improved by up to 25%** with XAI-guided GANs.
* **BiLSTM-DCGAN** performed best for sequential ECG signals.
* **VAE-GAN** produced the most realistic X-ray augmentations.
* Saliency maps made models **interpretable**, showing *which features influenced decisions*.

---

## 🖼️ Example Outputs

* **X-ray GAN Results**

  <p align="center"><img src="assets/xray_samples.png" width="600"/></p>  

* **ECG Signal GAN Results**

  <p align="center"><img src="assets/ecg_samples.png" width="600"/></p>  

* **Saliency Maps**

  <p align="center"><img src="assets/saliency_maps.png" width="600"/></p>  

---

## 📈 Evaluation Metrics

* **Images:** FID, PSNR, SSIM.
* **ECG Signals:** RMSE, DTW, MAE.

---

## ⚙️ Tech Stack

* Python 3.10+
* PyTorch
* NumPy, Pandas
* Matplotlib / Seaborn
* OpenCV

---

## 📜 Report

For detailed methodology, results, and analysis, check the full report:
📄 [GAN\_Report.pdf](./GAN_Report.pdf)

---

## 🤝 Contribution

Feel free to fork, raise issues, or submit pull requests if you'd like to extend this work!

---


