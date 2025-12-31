
# 🎨 Monet Style Transfer with CycleGAN

## 📌 Project Overview

This project implements a **CycleGAN** to perform **unpaired image-to-image translation**, transforming real-world landscape photographs into **Monet-style paintings**.

The model is trained on the **GAN Getting Started (Monet) dataset** from Kaggle, using **Generative Adversarial Networks (GANs)** with cycle-consistency and identity losses to learn stylistic transformation without paired data.

The primary goal is to generate **high-quality, stylistically accurate images** while avoiding memorization, evaluated through **Memorization-informed Fréchet Inception Distance (MiFID)**.

---

## 🧠 Problem Statement

- **Input:** Real-world RGB photographs `(256 × 256 × 3)`
- **Output:** Monet-style paintings
- **Training Setup:** Unpaired dataset (unsupervised)
- **Challenge:** Preserve scene structure while learning artistic style

---

## 📂 Dataset

**Source:** Kaggle Competition – *GAN Getting Started*

- Monet paintings: ~300 images
- Real photographs: ~7,000 images
- No explicit pairing between domains

Directory structure:
```
monet_jpg/
photo_jpg/
```

---

## 🏗️ Model Architecture

### CycleGAN Components

| Component | Description |
|---------|-------------|
| Generator G | Photo → Monet |
| Generator F | Monet → Photo |
| Discriminator X | Monet domain |
| Discriminator Y | Photo domain |

### Generators
- U-Net based (Pix2Pix)
- Instance Normalization
- Output range: `[-1, 1]`

### Discriminators
- PatchGAN classifiers

---

## 🔧 Loss Functions

- **Adversarial Loss**
- **Cycle Consistency Loss**
- **Identity Loss**

Total objective:
```
L = L_GAN + λ L_cycle + L_identity
```

---

## ⚙️ Training Configuration

| Parameter | Value |
|--------|-------|
| Image size | 256 × 256 |
| Batch size | 1 |
| Optimizer | Adam |
| Learning rate | 2e-4 |
| β₁ | 0.5 |
| Cycle loss weight (λ) | 10 |
| Epochs | 20 |

---

## 🚀 Usage (Google Colab)

1. Open **Google Colab**
2. Enable GPU
3. Run the single-cell notebook
4. Upload `kaggle.json` when prompted

The notebook automatically:
- Downloads the dataset
- Builds the CycleGAN
- Trains the model
- Generates Monet-style images

---

## 🖼️ Results

✔️ Monet-like brush strokes  
✔️ Vibrant color palettes  
✔️ Preserved scene structure  

**Limitations**
- Loss of fine details in complex scenes
- Occasional artifacts

---

## 📈 Future Improvements

- ResNet-based generators
- More training epochs
- Data augmentation
- MiFID evaluation during training

---

## 🛠️ Technologies

- Python
- TensorFlow 2.x
- TensorFlow Addons
- Pix2Pix / CycleGAN
- Google Colab
- Kaggle

---

## 👤 Author

**Carlos Acuña Ocampo**  
PhD in Robotics & Advanced Manufacturing  
Machine Learning & Computer Vision  
Tecnológico de Monterrey

---

## 📄 License

Educational and research use only.
