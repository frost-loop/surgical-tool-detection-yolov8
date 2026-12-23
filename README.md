# Surgical Tool Detection with YOLOv8

Real-time object detection model (YOLOv8n) trained to detect surgical instruments (**Forceps**, **Mayo Scissors**, and **Needle Holder**) using transfer learning in Google Colab (T4 GPU).

## Dataset
- **Source:** [Surgical Instruments reduced (Roboflow Universe)](https://universe.roboflow.com/surgical-handover/surgical-instruments-reduced-t1geh/dataset/2)
- **Classes (3):** `Forceps`, `Mayo Scissors`, `Needle Holder`
- **Split:** 1,313 training images / 375 validation images / 187 test images

## Results (25 Epochs)
| Metric | Score |
| :--- | :--- |
| **mAP@50** | 0.997 |
| **mAP@50-95** | 0.649 |
| **Precision** | 0.997 |
| **Recall** | 0.997 |
| **Inference Speed** | ~4.2 ms/image (T4 GPU) |

## Training & Evaluation Graphs
<img width="2050" height="962" alt="results" src="https://github.com/user-attachments/assets/6464a965-8737-4683-9d93-8305a9ab1943" />
<img width="938" height="938" alt="confusion_matrix_normalized" src="https://github.com/user-attachments/assets/7e5dd963-4df5-4795-8b33-2ae85e1e6477" />


## Sample Predictions
<img width="940" height="676" alt="image" src="https://github.com/user-attachments/assets/a68db5a3-14bd-4a71-a53c-80c1368a02d4" />
<img width="920" height="649" alt="image" src="https://github.com/user-attachments/assets/d977175a-c2b2-4bf6-848a-2eb68fdc72d6" />
<img width="868" height="657" alt="image" src="https://github.com/user-attachments/assets/3caf14e7-f955-4dc5-837d-788eaa1051df" />



## How to Run
1. Click the **Open in Colab** badge at the top of `surgical_tool_detection_yolov8.ipynb`.
2. Switch the runtime to **T4 GPU** (`Runtime → Change runtime type`).
3. Replace `"YOUR_ROBOFLOW_API_KEY"` with your free key from Roboflow Universe and run all cells.

