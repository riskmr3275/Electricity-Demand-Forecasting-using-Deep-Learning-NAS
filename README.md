# 🚀 Island Transpeciation NAS for Time-Series Forecasting

## 📌 Overview
This project implements a **Neural Architecture Search (NAS)** system inspired by the research paper *Island Transpeciation*. It uses multiple optimization algorithms (islands) that co-evolve neural network architectures and share knowledge through a common representation.

---

## 🧠 Key Idea
- Multiple optimizers (islands) work together  
- Each island evolves solutions differently  
- Solutions are shared via **transpeciation (common genotype)**  
- Weak solutions are replaced with stronger ones  

---

## ⚙️ Algorithms Used
- **GA (Genetic Algorithm)** → Structure discovery  
- **PSO (Particle Swarm Optimization)** → Fine tuning  
- **DE (Differential Evolution)** → Exploration  
- **BO (Bayesian Optimization)** → Guided search  
- **RS (Random Search)** → Random exploration  

---

## 🔄 Transpeciation Concept
Different optimizers use different internal formats.  
To communicate, all solutions are converted into a **common format (genotype)**.

Internal → Genotype → Share → Convert Back

This enables cross-optimizer collaboration.

---

## 📊 Dataset
- Time-series data (5-minute intervals)
- ~8300 rows
- Features:
  - cpu_mean
  - mem_mean
  - hour
  - day

---

## 🔧 Feature Engineering
- Time-based features (hour, day)
- Sequence generation using sliding window (default: 12 steps)

---

## 🧬 Search Space
- RNN Types: LSTM, GRU, RNN  
- Layers: 1–3  
- Units: 32–256  
- Dropout: 0.0–0.5  
- Learning Rate: 1e-4 → 1e-2  
- Batch Size: 8–32  
- Bidirectional: True/False  
- BatchNorm / Noise: Optional  

---

## 🏗️ Model Architecture
- Sequential RNN-based model
- Optional:
  - Bidirectional layers
  - Batch Normalization
  - Gaussian Noise
- Output: CPU + Memory prediction

---

## 📈 Training Strategy
### During NAS
- Epochs: 2–10 (fast evaluation)

### Final Training
- Epochs: 50–100
- Use EarlyStopping

---

## 📉 Evaluation Metric
SMAPE (Symmetric Mean Absolute Percentage Error)  
Lower value = better model

---

## 🔄 Optimization Workflow
Initialize populations  
→ Apply optimization (GA, PSO, DE, BO, RS)  
→ Select best candidates  
→ Convert to genotype  
→ Exchange between islands  
→ Convert back  
→ Replace worst solutions  
→ Repeat  

---

## 🧪 Example Output
BEST MODEL:
- LSTM (Bidirectional)
- Units: 89
- Layers: 1
- Dropout: 0.44
- Learning Rate: 0.0023

SMAPE: 0.57

---

## 🚀 How to Run

Install dependencies:
pip install tensorflow pandas numpy scikit-learn

Run:
python main.py

---

## 📁 Project Structure
.
├── data/
│   └── client_0.csv
├── main.py
├── README.md

---

## ⚠️ Limitations
- Small dataset → overfitting risk  
- Single-step prediction  
- No parallel execution  

---

## 🔥 Future Improvements
- Multi-step forecasting  
- Parallel island execution  
- Surrogate models  
- Feature engineering (lag, rolling stats)  
- Multi-objective optimization  

---

## 🧠 Key Learnings
- Different optimizers explore differently  
- Sharing improves performance  
- Data quality is critical  
- Transpeciation enables collaboration  

---

## 👨‍💻 Author
Risu Gupta  
MCA @ MANIT Bhopal  

---

## ⭐ Support
If you like this project, give it a ⭐ on GitHub!
