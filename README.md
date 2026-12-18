Small Object Detection Using YOLOv8 - Baseline vs Fine-Tuned Model
===================================================================

DATASET
- VisDrone2019-DET (https://github.com/VisDrone/VisDrone-Dataset, Kaggle mirror: banuprasadb/visdrone-dataset)
- Classes (10): pedestrian, people, bicycle, car, van, truck, tricycle, awning-tricycle, bus, motor
- Splits used (train for training, val for model selection, test-dev ONLY for final evaluation):
split  images  objects  objects/image  small (<32^2) %  medium %  large (>=96^2) %
train    6471   343204           53.0             60.5      34.0               5.5
  val     548    38759           70.7             68.6      28.7               2.8
 test    1610    75102           46.6             67.7      29.1               3.2
- Demo video: VisDrone2019-VID-val sequence uav0000268_05773_v (official VID val set, Kaggle mirror mtu2006/visdrone-val).
  Not used for training or model selection.

PREPROCESSING
- VisDrone annotations converted to YOLO format (class x_center y_center width height, normalised).
- 'ignored regions' (score 0) and 'others' (category 11) removed; boxes clipped to image borders.
- Baseline (COCO) vs fine-tuned comparison done in a common label space:
  person = pedestrian+people, bicycle, car = car+van, truck, bus, motor (COCO motorcycle).
  Tricycle / awning-tricycle have no COCO class and are excluded from the common comparison.
- The fine-tuned model is additionally evaluated on all 10 VisDrone classes (Ultralytics validator).

TRAINING CONFIGURATION (outputs/training_config.yaml, full args: outputs/training_args_full.yaml)
model: yolov8n.pt
data: E:\umt\7th semester\Computer vision\programming assignment 2\datasets\VisDrone\visdrone.yaml
epochs: 50
imgsz: 640
batch: 16
lr0: 0.01
optimizer: SGD
momentum: 0.937
weight_decay: 0.0005
patience: 20
seed: 42
deterministic: true
workers: 4
fraction: 1.0
pretrained: true

EVALUATION
- Same architecture (yolov8n.pt), same image size (640), same 1610 test images for both models.
- Predictions with conf=0.001, NMS IoU=0.7, max_det=500; P/R at the max-F1 confidence; mAP via Ultralytics ap_per_class.
- TP/FP/FN and size-based recall at conf>=0.25, IoU 0.5. Small < 32x32 px, large >= 96x96 px.
- Speed: batch 1, 200 test images, after 10 warm-up images.

ENVIRONMENT
- OS: Windows-11-10.0.26300-SP0
- Python: 3.14.6
- PyTorch: 2.14.1+cu130
- Ultralytics: 8.4.244
- OpenCV: 5.1.0
- NumPy: 2.3.4
- Device: NVIDIA GeForce RTX 4070 Laptop GPU
- Random seed: 42 (deterministic=True)

REQUIRED LIBRARIES
ultralytics, torch, torchvision, numpy, pandas, matplotlib, opencv-python, pyyaml, pillow, tqdm

HOW TO REPRODUCE
1. Create/activate an Anaconda environment with the libraries above and open the notebook with that kernel.
2. Run all cells in order. VisDrone2019-DET is downloaded automatically into datasets/VisDrone
   (or extract the Kaggle version there); VisDrone2019-VID-val is downloaded for the demo.
3. Fine-tuning writes runs/finetune (skipped if a finished run exists); best weights -> outputs/weights/best.pt.
4. Tables -> outputs/tables, figures -> outputs/figures, demo video -> outputs/demo.

RESULTS (test set, common classes)
                         Baseline (pretrained)  Fine-tuned (VisDrone)  Difference
Precision                               0.2514                 0.5014      0.2500
Recall                                  0.0734                 0.3380      0.2646
mAP@0.5                                 0.0614                 0.3220      0.2606
mAP@0.5:0.95                            0.0322                 0.1787      0.1465
GT objects                          73973.0000             73973.0000      0.0000
TP                                   5154.0000             30662.0000  25508.0000
FP                                   1787.0000             12305.0000  10518.0000
FN                                  68819.0000             43311.0000 -25508.0000
Recall small objects                    0.0133                 0.2632      0.2499
Recall medium objects                   0.1723                 0.7276      0.5553
Recall large objects                    0.3436                 0.8111      0.4675
Inference time (ms)                     7.8910                 6.9272     -0.9638
Total time / image (ms)                10.5198                 9.1521     -1.3678
FPS                                    95.0587               109.2651     14.2064
