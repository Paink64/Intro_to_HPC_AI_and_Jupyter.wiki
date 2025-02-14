# **🚀 Intro to HPC AI & Jupyter**  

Welcome to the **Intro to HPC AI & Jupyter** project! This guide will help you understand how to use **High-Performance Computing (HPC)** with **AI** and **Jupyter**, while leveraging **Docker** for a reproducible environment.

---

## **📚 Table of Contents**
1. [Introduction](#introduction)  
2. [Getting Started](#getting-started)  
3. [High-Performance Computing (HPC)](#high-performance-computing-hpc)  
4. [Jupyter for AI & HPC](#jupyter-for-ai--hpc)  
5. [Docker Setup](#docker-setup)  
6. [Running AI on HPC](#running-ai-on-hpc)  
7. [Benchmarks & Performance Tuning](#benchmarks--performance-tuning)  
8. [Troubleshooting & FAQs](#troubleshooting--faqs)  
9. [Contributing](#contributing)  

---

## **1️⃣ Introduction**
High-Performance Computing (HPC) allows **AI workloads** to run at **scale** across multiple GPUs and nodes. Jupyter provides an interactive interface, and Docker ensures a **portable, reproducible** setup.

**Tech Stack**  
- **Languages**: Python, CUDA, MPI  
- **AI Frameworks**: PyTorch, TensorFlow  
- **HPC Tools**: Slurm, OpenMPI, NVIDIA Nsight  
- **Containers**: Docker, Docker Compose  

---

## **2️⃣ Getting Started**
### **📌 Prerequisites**
Ensure you have the following installed:
- **Python 3.8+**  
- **Docker** & **Docker Compose**  
- **NVIDIA Drivers** (for GPU support)  

### **🛠️ Installation**
Clone the repository:  
```bash
git clone https://github.com/your-repo/intro-to-hpc-ai.git
cd intro-to-hpc-ai
```
Install dependencies:  
```bash
pip install -r requirements.txt
```
Start Jupyter:
```bash
jupyter lab
```

---

## **3️⃣ High-Performance Computing (HPC)**
### **🔹 What is HPC?**
HPC enables AI models to **train faster** using **parallel computing** and **GPU acceleration**.

**Key Concepts:**  
👉 **Parallel Processing** – Running tasks simultaneously  
👉 **MPI (Message Passing Interface)** – Distributes workloads across nodes  
👉 **GPU Acceleration** – Uses CUDA for faster AI training  

### **🚀 Running Jobs on an HPC Cluster**
Check available GPUs:
```bash
nvidia-smi
```
Submit a Slurm job:
```bash
sbatch job_script.sh
```
Example `job_script.sh`:
```bash
#!/bin/bash
#SBATCH --gpus=1
python train.py
```

---

## **4️⃣ Jupyter for AI & HPC**
### **👒 Why Use Jupyter?**
Jupyter makes **interactive AI development** easy on HPC clusters.

### **🚀 Running Jupyter on a Remote HPC Cluster**
1. **Start Jupyter:**
   ```bash
   jupyter lab --no-browser --port=8888
   ```
2. **Create an SSH tunnel:**
   ```bash
   ssh -L 8888:localhost:8888 user@hpc-cluster
   ```
3. Open `http://localhost:8888` in your browser.

---

## **5️⃣ Docker Setup**
### **🐳 Why Docker?**
- **Portability** – Works on any system  
- **Reproducibility** – Same setup everywhere  
- **GPU Support** – Works with NVIDIA GPUs  

### **📦 Building & Running Docker Containers**
Build the Docker image:
```bash
docker build -t hpc-ai-jupyter .
```
Run the container:
```bash
docker run -it --rm -p 8888:8888 hpc-ai-jupyter
```

---

## **6️⃣ Running AI on HPC**
### **🔥 AI Workloads on HPC**
- **Distributed Training** – Scaling models across GPUs  
- **Model Optimization** – Using mixed precision for efficiency  
- **Inference at Scale** – Running large models efficiently  

### **🚀 Example: PyTorch Distributed Training**
```python
import torch
import torch.distributed as dist
dist.init_process_group("nccl")
```

---

## **7️⃣ Benchmarks & Performance Tuning**
### **📊 Key Performance Metrics**
- **Throughput** – Samples processed per second  
- **GPU Utilization** – Monitored with `nvidia-smi`  
- **Scalability** – Performance across multiple nodes  

### **🛠️ Profiling Tools**
- **NVIDIA Nsight** – GPU profiling  
- **Intel VTune** – CPU profiling  

---

## **8️⃣ Troubleshooting & FAQs**
### **🔧 Common Issues**
❌ **Jupyter Not Accessible?**  
✔️ Check SSH tunnel setup  

❌ **GPU Not Detected?**  
✔️ Run `nvidia-smi` to check drivers  

---

## **9️⃣ Contributing**
### **🤝 How to Contribute**
✅ **Report Issues** – Help improve the project  
✅ **Submit Pull Requests** – Improve code/docs  
✅ **Share Your Workflows** – Contribute best practices  

---

🎯 **That's it! Now you’re ready to explore HPC, AI & Jupyter with Docker!** 🚀  
