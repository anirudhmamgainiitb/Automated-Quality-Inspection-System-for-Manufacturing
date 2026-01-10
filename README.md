### Process

Dataset Preparation
A fabric defect dataset was sourced from Roboflow and exported in YOLOv8 format. The dataset contains annotated images for three defect classes: Hole, Knot, and Stain. Non-defective samples are represented by images with empty annotations.

Model Selection
YOLOv8s was selected due to its balance between accuracy and computational efficiency, making it suitable for small datasets and fine-grained defect detection.

Transfer Learning and Fine-Tuning
The model was initialized with COCO-pretrained weights and fully fine-tuned on the fabric defect dataset. Strong data augmentation was applied to improve generalization and robustness to lighting and texture variations.

Training Strategy
Training was performed using AdamW optimization with early stopping based on validation performance. Model checkpoints were saved during training, and the best-performing model on the validation set (best.pt) was selected for inference.

Inference Pipeline
During inference, the trained model predicts bounding boxes and class labels for fabric defects. If one or more defects are detected, bounding boxes are drawn around the defect regions.

Defective vs Non-Defective Decision Logic
A rule-based decision mechanism is applied:

If at least one defect is detected, the fabric is classified as Defective.

If no defects are detected, the fabric is classified as Non-Defective.

Output Generation
Annotated images are generated for all test samples. For non-defective samples, a full-image bounding box is drawn and labeled as “No Defects” to clearly indicate defect-free fabric

### Results 

<figure>
    <img src="outputs_detections_valid/a00019_jpg.rf.f745893e78973e5edac0aec60ec639b3.jpg" width="400">
    <figcaption>Defective Fabric: Hole detected</figcaption>
</figure>

<figure>
    <img src="outputs_detections/a00006_jpg.rf.bfe3e8909e21160b7a59c19841a4e63b.jpg" width="400">
    <figcaption>Defective Fabric: Knot detected</figcaption>
</figure>

<figure>
    <img src="outputs_detections_valid/15_jpg.rf.e3c318f975772c2a43f246e9e6674ccb.jpg" width="400">
    <figcaption>Defective Fabric: Stain detected</figcaption>
</figure>

<figure>
    <img src="outputs_detections_valid/a00102_jpg.rf.aca104e0cab825e876736a3a7f86f67c.jpg" width="400">
    <figcaption>Non defective</figcaption>
</figure>