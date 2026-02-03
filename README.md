# Deep Learning for Perception - Semester Project

A comprehensive machine learning project exploring two distinct applications of deep learning: waste object detection and Urdu poetry generation.

## 📁 Project Structure

This repository contains two main projects:

### 1. [Waste Object Detection & Segmentation](./Waste_Object_Detection_YOLO)
**Object Detection using YOLO**
- Implements YOLOv8 and YOLOv11 for detecting and segmenting waste objects in images
- Uses pretrained checkpoints for inference and visualization
- Includes dataset loading, model evaluation, and segmentation visualization

**Key Technologies:** PyTorch, YOLO, OpenCV, Ultralytics

### 2. [Urdu Poetry Text Generation](./Urdu_Poetry_Generation)
**Comparative Analysis of Deep Learning Models**
- Compares RNN, LSTM, and Transformer architectures for Urdu poetry generation
- Tests multiple optimization algorithms (Adam, RMSprop, SGD)
- Provides comprehensive performance analysis and visualization

**Key Technologies:** PyTorch, Transformers, LSTM, Hugging Face Datasets

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip (Python package manager)
- NVIDIA CUDA 11.8+ (optional, for GPU acceleration)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/dl-perception-project.git
   cd dl-perception-project
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## 📂 Project Details

For detailed information about each project, see:

- **[Waste_Object_Detection_YOLO/README.md](./Waste_Object_Detection_YOLO/README.md)** - Detailed setup and usage for object detection
- **[Urdu_Poetry_Generation/README.md](./Urdu_Poetry_Generation/README.md)** - Detailed setup and usage for poetry generation

---

## 📋 Requirements

All dependencies are listed in the respective `requirements.txt` files in each folder:
- [Waste_Object_Detection_YOLO/requirements.txt](./Waste_Object_Detection_YOLO) (if exists)
- [Urdu_Poetry_Generation/requirements.txt](./Urdu_Poetry_Generation/requirements.txt)

### Core Libraries
- **PyTorch** - Deep learning framework
- **Ultralytics** - YOLO implementation
- **OpenCV** - Image processing
- **Transformers** - Hugging Face transformers library
- **Jupyter/JupyterLab** - Interactive notebooks

---

## 📊 Results & Documentation

Detailed reports and findings are available in each project folder:
- Project reports contain comprehensive analysis, methodology, and results
- Visualization outputs demonstrate model performance

---

## 🤝 Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on how to contribute to this project.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

---

## 📝 Notes

- **Model Checkpoints:** Large model files (*.pt) are not included in the repository. Please download them or retrain models as needed.
- **Datasets:** External datasets are referenced from Hugging Face. Ensure you have appropriate permissions before use.
- **GPU Support:** While CPU execution is supported, GPU acceleration is recommended for optimal performance.

---

## 👥 Authors

Created as a semester project for Deep Learning for Perception course.

