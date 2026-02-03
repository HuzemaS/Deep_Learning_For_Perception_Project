# Waste Object Detection and Segmentation

Project repository for experimentation with object detection and segmentation on waste/recycling images. The main notebook is `Waste_Object_Detection_and_Segmentation.ipynb` and pretrained model checkpoints are in the `Checkpoints/` directory.

## Project Structure

- `Waste_Object_Detection_and_Segmentation.ipynb` : Main exploration and demo notebook (training, inference, visualization).
- `Checkpoints/` : Saved model weights
  - `yolo11n.pt`  
  - `yolov8n.pt`

## Requirements

Recommended Python environment:

- Python 3.8+  
- Jupyter or JupyterLab  
- PyTorch (matching your CUDA or CPU setup)  
- `ultralytics` (for YOLOv8), `opencv-python`, `numpy`, `matplotlib`  

Example pip install (CPU):

```
pip install jupyterlab torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
pip install ultralytics opencv-python numpy matplotlib scikit-image
```

Adjust the PyTorch install line to match your CUDA version if needed (see https://pytorch.org).

## Quick Start

1. Open the notebook `Waste_Object_Detection_and_Segmentation.ipynb` in Jupyter or VS Code.
2. Install dependencies (see Requirements) and restart the notebook kernel.
3. Run cells in order. The notebook includes sections for:
   - Loading datasets and sample images
   - Loading a pretrained YOLO model from `Checkpoints/`
   - Running inference and visualizing detections/segmentations

Example to load a YOLOv8 model inside the notebook:

```python
from ultralytics import YOLO
model = YOLO('Checkpoints/yolov8n.pt')
results = model.predict('path/to/image.jpg', imgsz=640)
```

## Checkpoints

The `Checkpoints` folder contains example weights used for inference in the notebook. If you train your own models, save them to this folder and update notebook paths as needed.

## Training

The notebook demonstrates inference and basic evaluation. For full training you can use `ultralytics` training commands or YOLOv8 CLI — dataset should be in YOLO or COCO format. Typical dataset layout (YOLOv8):

```
dataset/
  images/
    train/
    val/
  labels/
    train/
    val/
```

Then run (example):

```
yolo task=detect mode=train model=yolov8n.pt data=path/to/data.yaml epochs=50 imgsz=640
```

## Notes & Tips

- If GPU is available, ensure PyTorch with CUDA is installed for faster training/inference.  
- Use small image sizes (`imgsz=640` or less) for faster experimentation.  
- If models are large or inference memory is an issue, try the `yolov8n` (nano) variant.

## Next Steps

- Modify the notebook to point to your dataset and run training/inference.  
- Save any new checkpoints to `Checkpoints/` and record hyperparameters used.

## License & Contact

This repository is for experimentation. Add a license file if you plan to publish. For questions, contact the project owner.

---
Generated README for quick onboarding — update as you add code and data.
