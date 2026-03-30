# A No-Reference Framework for Evaluating Diagnostic Visual Quality in Colonoscopy Videos

## Project Information

**Title:** A No-Reference Framework for Evaluating Diagnostic Visual Quality in Colonoscopy Videos  
**Submitted by:**

- Vineeth U (3122225001160)
- Vishal K (3122225001161)

**Degree:** Bachelor of Engineering in Computer Science and Engineering  
**Institution:** Sri Sivasubramaniya Nadar College of Engineering (SSNCE)  
**Affiliation:** Anna University  
**Year:** April 2026

**Supervisor:**  
Dr. Poreddy Ajay Kumar Reddy, Assistant Professor, CSE

---

## Abstract

Colonoscopy videos often suffer from distortions such as poor illumination, motion blur, occlusions, and specular reflections. These distortions reduce diagnostic visibility and can lead to missed clinical findings.

This project proposes a **two-stage no-reference Colonoscopic Video Quality Assessment (CVQA) framework**:

1. **Spatial Feature Extraction**
   - Uses Discrete Haar Wavelet Transform (DHWT)
   - Applies Singular Value Decomposition (SVD) on wavelet subbands

2. **Deep Feature Extraction**
   - Uses MobileNetV3-Small
   - Performs temporal frame subsampling

Both features are fused and passed through a **two-layer MLP regressor** to predict video quality.

The model shows strong correlation with subjective clinical scores on the MAC-VQA dataset.

---

## a. Dataset Source

**Primary Dataset (Used for Training/Testing):**  
MAC-VQA Dataset (as referenced in the thesis)

**Custom Dataset:**  
https://www.kaggle.com/datasets/vineethu/colonoscopic-videos

### Dataset Description

- ~1000 colonoscopy videos
- Duration: 9–11 seconds
- Frame rate: 30 fps
- Includes distortions such as:
  - Motion instability
  - Specular reflections
  - Fluid occlusions
  - Illumination issues

Each video is annotated with:

- Brightness
- Stability
- Temporal-spatial visibility
- Specular reflection
- Utility
- Overall quality (MOS)

---

## b. Software and Hardware Requirements

### Software Requirements

- Python 3.8
- Ubuntu 20.04 (recommended)

### Libraries Used

- PyTorch (Deep Learning)
- OpenCV (Video Processing)
- NumPy (Numerical computation)
- SciPy (SVD computation)
- PyWavelets (DHWT)
- Scikit-learn (Evaluation)
- Matplotlib (Visualization)

Install dependencies:

```bash
pip install -r requirements.txt
```

---

### Hardware Requirements

#### Minimum

- CPU: Intel i5
- RAM: 8 GB

#### Recommended (as used in experiments)

- CPU: Intel i7
- RAM: 16 GB
- GPU: NVIDIA GPU with CUDA support

---

## c. Instructions to Execute the Source Code

### Step 1: Clone Repository

```bash
git clone https://github.com/vineeth33/no-reference-colonoscopic-vqa.git
cd no-reference-colonoscopic-vqa
```

---

### Step 2: Download Dataset

Download from:
https://www.kaggle.com/datasets/vineethu/colonoscopic-videos

Extract and place in:

```
project_root/
│── data/
│   ├── videos/
│   ├── labels/
```

---

### Step 3: Configure Paths

Update paths in config or scripts:

```python
DATASET_PATH = "data/videos"
LABEL_PATH = "data/labels"
```

---

### Step 4: Run the Project

#### Train Model

```bash
python train.py
```

#### Evaluate Model

```bash
python test.py
```

#### Inference

```bash
python inference.py
```

---

## Methodology Overview

### 1. Spatial Feature Extraction

- Apply DHWT to each frame
- Decompose into subbands: LL, LH, HL, HH
- Apply SVD:
  - Extract U, D, V matrices
- Perform pooling → 768-D feature vector

### 2. Deep Feature Extraction

- Uniformly sample frames (Ts = 8)
- Use MobileNetV3-Small
- Extract 1024-D features
- Reduce to 512-D embedding

### 3. Feature Fusion

- Concatenate:
  ```
  [SVD features (768) + CNN features (512)]
  ```

### 4. Quality Prediction

- Two-layer MLP regressor
- Loss: Mean Squared Error (MSE)

---

## Performance Metrics

Evaluated using:

- **SRCC (Spearman Rank Correlation)**
- **PLCC (Pearson Linear Correlation)**
- **RMSE (Root Mean Square Error)**

The model outperforms traditional and deep VQA methods including:

- VIDEVAL
- TLVQM
- VSFA
- FAST-VQA
- DARNet

---

## Research Contributions

- Introduces **no-reference CVQA framework**
- Combines:
  - Wavelet + SVD (structural features)
  - CNN (perceptual features)
- Achieves strong correlation with clinical scores
- Designed for **real-time clinical deployment**

---

## Publication

**Under Review:**  
Vineeth U, Vishal K, Poreddy Ajay Kumar Reddy  
“A No Reference Framework For Evaluating Diagnostic Visual Quality In Colonoscopy Videos”  
IEEE ICIP 2026

---

## Social Impact

- Improves diagnostic reliability in colonoscopy
- Helps detect poor-quality video segments
- Reduces missed lesions
- Supports real-time clinical decision-making

---

## Sustainability

- Uses lightweight MobileNetV3 (efficient)
- Reduces need for repeated procedures
- Suitable for low-resource clinical setups

---

## Repository

GitHub:  
https://github.com/vineeth33/no-reference-colonoscopic-vqa

---

## Acknowledgment

This work was carried out at:  
Sri Sivasubramaniya Nadar College of Engineering

With support from:

- Faculty and research mentors
- IIITDM Kancheepuram (computational resources)
- IndiaAI Initiative (MeitY, Government of India)
