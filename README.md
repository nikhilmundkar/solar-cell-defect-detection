# solar-cell-defect-detection

Classifies solar cell images as lower or higher defect probability,
to help decide which cells to inspect first.

## Dataset
[ELPV dataset](https://github.com/zae-bayern/elpv-dataset): 2,624 solar cell
images (mono and poly). Cells with defect probability >= 0.5 are labelled
"higher defect". Data is licensed CC BY-NC-SA 4.0 (non-commercial).

## Approach
- MobileNetV2 (ImageNet weights, frozen), 160x160 input
- 70/15/15 stratified train/validation/test split
- Early stopping and a Gradio demo app

## Test results (394 images)
| Metric | Score |
|---|---|
| Accuracy | 85.3% |
| ROC AUC | 0.90 |
| Precision (higher defect) | 0.87 |
| Recall (higher defect) | 0.63 |

## Limitations
The model misses about 37% of higher-defect cells, so it should not
replace manual inspection.

## How to run
Open the notebook in Google Colab, upload `elpv-dataset-master.zip`
when prompted, and run the last full training cell and the cells after it.

## Future work
Fine-tune MobileNetV2, use class weights and tune the decision threshold
to improve recall.
