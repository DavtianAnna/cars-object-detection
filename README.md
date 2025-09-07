# 🚗 Car Object Detection using CNN  

This repository presents a deep learning approach for **car object detection** using **Convolutional Neural Networks (CNNs)**.  
The project covers **data preprocessing, annotation parsing, model training, and evaluation** with Python and widely used ML libraries.  

---

## 📂 Dataset  

We use the **[Cars Object Detection Dataset](https://www.kaggle.com/datasets/boulahchichenadir/cars-object-detection)** from Kaggle.  
It contains images of cars with corresponding **XML annotations** (bounding box coordinates).  

Dataset structure:  
- 📁 `train/` — training images + XML annotations  
- 📁 `test/` — testing images  

---

## 🛠️ Libraries & Purpose  

- **NumPy** → Efficient numerical operations  
- **Matplotlib** → Visualization of images & training curves  
- **OpenCV (cv2)** → Image loading, resizing, color conversion  
- **TensorFlow / Keras** → Model building & training  
- **Warnings** → Cleaner logs (suppress runtime warnings)  
- **Regex (re)** → Parsing XML annotation files  

---

## ⚙️ Methodology  

1. 🖼️ **Data Preprocessing**  
   - Parse XML files to extract bounding box coordinates  
   - Resize images to **128×128**  
   - Convert to **RGB**  
   - Normalize pixel values  

2. 🧩 **Model Architecture**  
   - Convolutional Layers (Conv2D) → feature extraction  
   - MaxPooling → dimensionality reduction  
   - Flatten → vector representation  
   - Dense Layers → regression of bounding box coordinates  
   - Output → `[xmin, ymin, xmax, ymax]`  

3. 📚 **Training**  
   - Optimizer: **Adam**  
   - Loss: **Mean Squared Error (MSE)**  
   - Metric: validation loss  

4. 📊 **Evaluation**  
   - Training vs validation loss monitoring  
   - Bounding box visualization on test images  

---

## 🏆 Results  

- Model successfully learns to predict bounding box coordinates for cars  
- Training/validation curves show learning progress  
- Predicted bounding boxes can be visualized with `matplotlib`  

---

## ▶️ Usage  

⬇️ Clone the repo:
   ```bash
   git clone https://github.com/DavtianAnna/cars-object-detection-cnn.git
   cd cars-object-detection-cnn
