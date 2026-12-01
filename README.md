# Construction_Helmet_Detection-
Dataset: https://universe.roboflow.com/roboflow-universe-projects/personal-protective-equipment-combined-model/dataset/8

- Trained and compared 3 YOLOv8 configurations to detect Hardhat / NO-Hardhat on a 44K-image dataset, using weighted sampling to handle class imbalance.
- Best model (YOLOv8s) reached mAP@0.5 of 0.904 and mAP@0.5:0.95 of 0.559 on the test set; exported to ONNX with near-identical accuracy (mAP difference <0.005)
