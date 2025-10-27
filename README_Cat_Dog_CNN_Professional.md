# Cat and Dog Image Classification using CNN (Convolutional Neural Network)

## Project Overview
This project implements a deep learning model using Convolutional Neural Networks (CNN) to classify images of cats and dogs. The dataset used for this project was obtained from Kaggle’s “Dogs vs Cats” dataset, containing thousands of labeled images. The model learns to automatically extract spatial features from image data and distinguish between the two classes with high accuracy.

## Dataset
- **Source:** [Kaggle - Dogs vs Cats Dataset](https://www.kaggle.com/c/dogs-vs-cats)
- **Training Set:** 25,000 images (12,500 cats and 12,500 dogs)
- **Testing Set:** 12,500 images
- **Preprocessing:** Resized to 128x128 pixels, normalization, and data augmentation (rotation, flipping, zooming).

## Model Architecture
1. **Input Layer:** 128x128x3 RGB images  
2. **Convolutional Layers:** Extract spatial and local features using 3x3 kernels  
3. **Activation Function:** ReLU (Rectified Linear Unit) - f(x) = max(0, x)  
4. **Pooling Layers:** Reduce spatial dimension using MaxPooling2D  
5. **Fully Connected Layer:** Dense layers to combine extracted features  
6. **Output Layer:** Sigmoid activation for binary classification (Cat or Dog)  

### Mathematical Explanation
- **ReLU:** f(x) = max(0, x)  
- **Sigmoid:** σ(x) = 1 / (1 + e^(-x))  
- **Binary Cross-Entropy Loss:** L = -[y log(p) + (1 - y) log(1 - p)]  
- **Optimizer (Adam):** Adaptive Moment Estimation combining RMSprop and Momentum.

## Model Training & Evaluation
- **Optimizer:** Adam  
- **Loss Function:** Binary Crossentropy  
- **Batch Size:** 32  
- **Epochs:** 25  
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score  
- **Train/Test Split:** 80/20  

The trained CNN model achieved high accuracy in distinguishing between cat and dog images. The loss and accuracy curves indicated good convergence and minimal overfitting.

## Results & Discussion
The CNN demonstrated excellent feature extraction capabilities. The model correctly identified cat and dog images even under various orientations and lighting conditions. Data augmentation improved robustness and reduced bias toward specific image types.

## Conclusion
This project showcases the effectiveness of CNNs in solving binary image classification problems. By using convolutional layers and nonlinear activation functions, the model can learn hierarchical features directly from raw pixel data.

## Author
**Elavarasi Chinnadurai**  
Department of Agriculture Engineering  
Passionate about AI, Deep Learning, and Image Processing
