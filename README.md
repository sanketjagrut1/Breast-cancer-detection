

# 🩺 Breast Cancer Detection Using Deep Learning (EfficientNetB7)

## 📌 Project Overview
This project focuses on automated **Breast Cancer Classification** using deep learning techniques. The model is built using **EfficientNetB7** architecture with transfer learning to achieve high accuracy in identifying whether the tumor is *benign or malignant*. The system includes training visualization, evaluation metrics, and result interpretation through graphs.

---

## 🚀 Key Features
- Image classification using **EfficientNetB7**
- Transfer learning with frozen & fine-tuned layers
- Overfitting mitigation using **Dropout**, **BatchNormalization**, **Data Augmentation**
- Performance evaluation using **accuracy, loss curves, confusion matrix**
- GPU accelerated training capability
- Model saving and inference support

---

## 📂 Project Structure
```

📁 Breast-Cancer-Detection
│── 📄 model.ipynb / model.py
│── 📄 requirements.txt
│── 📄 README.md
│── 📁 dataset/
│── 📁 saved_model/
│── 📁 results/

````

---

## 🛠 Technologies & Libraries
| Category | Tools Used |
|----------|------------|
| Framework | TensorFlow, Keras |
| Visualization | Matplotlib |
| Preprocessing | ImageDataGenerator |
| Evaluation | Confusion Matrix, Accuracy Graphs |

---

## 🔧 Model Architecture Summary
- **EfficientNetB7 (Pretrained on ImageNet)**
- Global Average Pooling Layer
- Dense Layer (ReLU)
- Dropout
- Output Layer (Softmax / Sigmoid depending on dataset)

---

## 📊 Training & Evaluation
During training, the following metrics were monitored:

- Training vs Validation Accuracy
- Training vs Validation Loss
- Confusion Matrix for classification performance

Graphs of model performance are available in `results/` folder.

---

## 📥 Dataset
- Public Breast Cancer Image Dataset
- Data augmented using:
  - Rotation
  - Zoom
  - Horizontal Flip
  - Brightness adjustments

---

## 🧪 How to Run
```bash
pip install -r requirements.txt
````

### Train the model

```bash
python model.py
```

### Or open Jupyter Notebook

```bash
jupyter notebook model.ipynb
```

---

## 💾 Saving & Loading Model

```python
model.save('saved_model/best_model.h5')
loaded_model = tf.keras.models.load_model('saved_model/best_model.h5')
```

---

## 📈 Result Visualization

* Accuracy vs Loss curves
* Confusion Matrix
* Sample predictions

---

## 📦 Future Enhancements

* Deploy model as a **web app** (Flask / Streamlit)
* Integrate **Grad-CAM heatmaps**
* Mobile / Edge deployment using TensorFlow Lite

---

## 👨‍💻 Project Team

| Name                | Role                            |
| ------------------- | ------------------------------- |
| **Sanket Jagrut**   | Team Lead / Model Development   |
| **Prajwal Painter** | Data Preprocessing & Evaluation |
| **Pratik Katte**    | Visualization & Documentation   |

---

## 📜 License

This project is for academic and research purposes only.

