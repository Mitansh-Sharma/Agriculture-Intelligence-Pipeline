# 🌱 Agriculture Intelligence Pipeline  
### Climate-Aware Plant Disease Diagnosis using CNNs, Climate Data, and Small Language Models

## Overview
Agriculture Intelligence Pipeline is an end-to-end AI system for **plant disease diagnosis, crop health assessment, and explainable agricultural recommendations**.

The project combines:

- **Computer Vision (CNN/ResNet18)** for plant disease detection from leaf imagery  
- **Climate Intelligence** using NASA POWER and environmental data  
- **Small Language Models (SLMs)** for explainable reasoning and actionable crop recommendations  
- **Multimodal Fusion** of visual and climate features for robust diagnosis  

Unlike traditional disease classifiers, this system not only predicts crop diseases but also explains **why** they occur under given climatic conditions and suggests interventions.

---

## 🚀 Features

### Plant Disease Detection
- Detects diseases from crop leaf images
- ResNet18-based visual encoder
- Supports multiple crop disease classes from PlantVillage dataset

### Climate-Aware Intelligence
Integrates:
- Temperature
- Humidity
- Rainfall
- Solar Radiation
- NDVI vegetation indices

via **NASA POWER API** to improve prediction robustness.

### Hybrid Multimodal Model
- CNN visual embeddings + climate embeddings
- Feature fusion architecture
- Disease classification with environmental context

### Explainable AI with SLMs
Uses **Phi-3 Mini / Small Language Model reasoning layer** to generate:
- Disease explanations
- Risk assessment
- Preventive recommendations
- Farmer-friendly insights

Example:
> “High humidity and sustained rainfall create favorable conditions for late blight development. Immediate fungicide intervention and drainage management are recommended.”

---

## 🏗 Architecture

Pipeline Workflow:

1. Leaf Image Acquisition  
2. Climate Data Collection  
3. Image Preprocessing & Augmentation  
4. Feature Extraction  
5. Multimodal Fusion Classification  
6. Explainable Reasoning using SLM  

### Hybrid Model
- Visual Encoder: ResNet18  
- Climate Encoder: MLP  
- Fusion Layer: Concatenated multimodal embeddings  
- Classification Head: Softmax disease prediction  
- Reasoning Layer: Small Language Model explanation engine

---

## Tech Stack

- Python
- PyTorch
- Transformers
- OpenCV
- NumPy / Pandas
- Matplotlib
- NASA POWER API
- Phi-3 Mini / SLM
- Jupyter Notebook

---

## 📂 Project Structure

```bash
Agriculture-Intelligence-Pipeline/
│
├── data/                     # Plant disease datasets
├── notebooks/
│   └── Agriculture_Intelligence_Pipeline.ipynb
├── models/
│   ├── resnet18_hybrid.pt
│   └── slm_reasoning/
├── climate_api/
├── utils/
├── results/
└── README.md
```

---

## Model Highlights
✅ Climate-aware disease diagnosis  
✅ Explainable AI recommendations  
✅ Lightweight deployment-ready architecture  
✅ Edge-device friendly design  
✅ Multimodal agriculture intelligence system

Performance:
- Accuracy: **97.13%**
- Weighted F1 Score: **0.97**

---

## Example Use Cases
- Smart crop disease monitoring  
- Precision agriculture advisory  
- Farmer decision support systems  
- Climate-resilient crop intelligence  
- Edge AI agriculture assistants  

---

## Installation

```bash
git clone https://github.com/yourusername/agriculture-intelligence-pipeline.git
cd agriculture-intelligence-pipeline

pip install -r requirements.txt
```

---

## Usage

Run notebook:

```bash
jupyter notebook Agriculture_Intelligence_Pipeline.ipynb
```

Workflow:
1. Upload/Input crop leaf image  
2. Fetch climate metadata  
3. Run disease prediction  
4. Generate explanation and recommendations

---

## Sample Output

```text
Disease Detected: Tomato Late Blight
Confidence: 99.1%

Climate Reasoning:
High humidity and rainfall favor fungal spread.
Risk level: High.

Recommendation:
- Apply fungicide treatment
- Improve field drainage
- Remove infected leaves immediately
```

---

## Research Contribution
This project explores the intersection of:

- Digital Agriculture  
- Explainable AI  
- Multimodal Learning  
- Climate-aware Crop Diagnostics  
- Small Language Models in Agriculture

It demonstrates how lightweight AI systems can provide both **accurate prediction and interpretable agricultural reasoning**.

---

## Future Improvements
- Satellite imagery integration  
- Regional crop advisory personalization  
- IoT sensor integration  
- Mobile deployment  
- Fine-tuned domain SLMs  
- Real-time farm assistant chatbot

---

## Citation
If using this work, please cite:

**Explainable and Efficient Plant Disease Diagnosis using CNN and Small Language Models (SLMs)**

---

## Authors
- Mitansh Sharma  
- Aadya Kanupriya  
- Arnav Chandwani  
- Dr. Abhinav Tomar

---

## License
MIT License
