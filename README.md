# 🧵 Fashion-MNIST Classification with ANN (PyTorch)

A simple yet educational implementation of an **Artificial Neural Network (ANN)** to classify the [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) dataset using **PyTorch**.  
This version is trained on **only 6,000 images** for faster **CPU-based experimentation**.

---

## 📌 Project Highlights
- **Framework:** PyTorch
- **Dataset:** Fashion-MNIST (10 fashion categories)
- **Model Type:** Fully-connected ANN
- **Training:** 6,000 images (subset) on CPU
- **Focus:** Learning PyTorch fundamentals and the effect of reduced training data

---

## 📂 Dataset Info
Fashion-MNIST contains:
- **60,000 training images**
- **10,000 test images**
- Each image: **28×28 grayscale**
- Labels: T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot

---

##🚀 Future Improvements
Train on the full dataset for higher accuracy
Add GPU support
Experiment with Convolutional Neural Networks (CNNs)
Implement data augmentation


## 🛠 Installation & Usage

```bash
# Clone repository
git clone https://github.com/yourusername/ANN_Fashion_MNIST_PyTorch.git
cd ANN_Fashion_MNIST_PyTorch    

# Install dependencies
pip install -r requirements.txt

# Run training
python train.py
