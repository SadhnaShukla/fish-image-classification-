# 🐟 Fish Classification Streamlit App

This project is a **Streamlit web application** that classifies images of fish into different categories using a **Convolutional Neural Network (CNN)** trained with Keras.

---

## 🚀 Features

✅ Upload an image of a fish (.jpg or .png)  
✅ Predict the fish category with high accuracy (~97%)  
✅ See prediction confidence probabilities  
✅ Simple, user-friendly interface  

---

## 📂 Project Structure

```
fish_app/
├── app.py                   # Streamlit application code
├── cnn_fish_model.h5        # Trained CNN model
├── requirements.txt         # Python dependencies
├── Fish_CNN_Training.ipynb  # Jupyter Notebook used for training
```

---

## ⚙️ Installation & Setup

1️⃣ **Clone or download this folder** to your computer.

2️⃣ *(Optional)* **Create and activate a virtual environment**:

- **Windows:**
  ```bash
  python -m venv venv
  venv\Scripts\activate
  ```

3️⃣ **Install dependencies:**

```bash
pip install -r requirements.txt
```

4️⃣ **Run the Streamlit app:**

```bash
streamlit run app.py
```

5️⃣ **Open the app in your browser:**

The app will automatically open at:

```
http://localhost:8501
```

If not, copy and paste this URL manually.

---

## 🧠 Model Details

- **Architecture:** Convolutional Neural Network (CNN)
- **Layers:** 
  - 2 Convolution + MaxPooling layers
  - Dense layers with Dropout
  - Softmax output for multi-class classification
- **Test Accuracy:** ~97%

---

## ✨ How to Use

1️⃣ **Launch the app** as described above.  
2️⃣ **Upload an image** of a fish.  
3️⃣ Click **"Predict"**.  
4️⃣ See the **predicted class** and **confidence score** displayed instantly.

---

## 📋 Requirements

- Python 3.8 or higher
- TensorFlow
- Keras
- Streamlit
- Pillow

All required packages are listed in `requirements.txt`.

---

## 📝 License

This project is created for **educational purposes**. You are free to modify or extend it as needed.

---

⭐ **Tip:**  
For presentation, show:
- `app.py` source code  
- The `cnn_fish_model.h5` file as the trained model  
- Your training notebook `Fish_CNN_Training.ipynb`  
- Live demo of prediction results