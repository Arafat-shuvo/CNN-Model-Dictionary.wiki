<h1><span>Glossary</span></h1><p><span>A comprehensive A–Z reference of terminology used in Convolutional Neural Networks (CNNs), Deep Learning, Computer Vision, Object Detection, Image Classification, and Medical Image Analysis.</span></p><p><span>This glossary is designed to help readers understand technical concepts, architectural components, training techniques, evaluation metrics, and mathematical terms used throughout the CNN Model Dictionary.</span></p><div><hr></div><h2><span>A</span></h2>
Term | Definition
-- | --
Activation Function | A mathematical function applied to a neuron's output to introduce non-linearity into a neural network.
Adam | An adaptive optimization algorithm that combines momentum and RMSprop-like gradient scaling.
AdamW | An Adam-based optimizer that decouples weight decay from gradient-based updates.
Anchor Box | A predefined bounding box used by certain object detection models to predict object locations and sizes.
Attention Mechanism | A technique that allows a model to focus on the most relevant features or regions of an input.
Average Pooling | A pooling operation that calculates the average value within a local region.
Augmentation | Techniques used to create modified training samples, such as rotation, flipping, cropping, and brightness adjustment.

<div><hr></div><p><strong><span>Contribution:</span></strong><span> Contributions are welcome. If you find a missing term, an incorrect definition, or an opportunity to improve an explanation, feel free to suggest an update.</span></p># Glossary

A comprehensive A–Z reference of terminology used in Convolutional Neural Networks (CNNs), Deep Learning, Computer Vision, Object Detection, Image Classification, and Medical Image Analysis.

This glossary is designed to help readers understand technical concepts, architectural components, training techniques, evaluation metrics, and mathematical terms used throughout the CNN Model Dictionary.

---

## A

| Term | Definition |
|---|---|
| Activation Function | A mathematical function applied to a neuron's output to introduce non-linearity into a neural network. |
| Adam | An adaptive optimization algorithm that combines momentum and RMSprop-like gradient scaling. |
| AdamW | An Adam-based optimizer that decouples weight decay from gradient-based updates. |
| Anchor Box | A predefined bounding box used by certain object detection models to predict object locations and sizes. |
| Attention Mechanism | A technique that allows a model to focus on the most relevant features or regions of an input. |
| Average Pooling | A pooling operation that calculates the average value within a local region. |
| Augmentation | Techniques used to create modified training samples, such as rotation, flipping, cropping, and brightness adjustment. |

## B

| Term | Definition |
|---|---|
| Backpropagation | The algorithm used to calculate gradients of the loss function with respect to model parameters. |
| Batch | A subset of training samples processed together during one training iteration. |
| Batch Normalization | A normalization technique that stabilizes and accelerates neural network training. |
| Batch Size | The number of samples processed in one training iteration. |
| Bias | A learnable parameter that shifts a neuron's output independently of its input. |
| Binary Cross-Entropy | A loss function commonly used for binary classification tasks. |
| Bounding Box | A rectangular region representing the location of an object in an image. |

## C

| Term | Definition |
|---|---|
| CNN (Convolutional Neural Network) | A neural network architecture designed to learn spatial features from grid-like data, particularly images. |
| Channel | One feature dimension of a feature map. For example, an RGB image has three channels. |
| Classification | The task of assigning an input image to one or more predefined categories. |
| Convolution | An operation that applies a learnable filter to an input to extract local patterns and features. |
| Convolutional Layer | A neural network layer that performs convolution using learnable filters. |
| Confusion Matrix | A table that summarizes correct and incorrect classification predictions. |
| Cross-Entropy Loss | A loss function that measures the difference between predicted probability distributions and target labels. |

## D

| Term | Definition |
|---|---|
| Data Leakage | A situation where information from validation or test data improperly influences model training. |
| Data Augmentation | The process of generating diverse training examples through transformations. |
| Decoder | A network component that transforms extracted features into an output representation, such as a segmentation map. |
| Deep Learning | A subfield of machine learning that uses neural networks with multiple layers to learn complex representations. |
| Dense Connection | A connection pattern where a layer receives feature maps from multiple preceding layers, as used in DenseNet. |
| Depthwise Convolution | A convolution operation performed independently on each input channel. |
| Dice Coefficient | A similarity metric commonly used to evaluate overlap between predicted and ground-truth segmentation regions. |
| Dropout | A regularization technique that randomly disables selected neurons during training. |

## E

| Term | Definition |
|---|---|
| Early Stopping | A technique that stops training when validation performance stops improving. |
| Encoder | A network component that extracts increasingly abstract features from input data. |
| Epoch | One complete pass through the entire training dataset. |
| Evaluation | The process of measuring model performance using validation or test data. |
| EfficientNet | A family of CNN architectures that scales network depth, width, and resolution in a balanced manner. |

## F

| Term | Definition |
|---|---|
| F1-Score | The harmonic mean of precision and recall. |
| False Negative (FN) | A positive instance incorrectly predicted as negative. |
| False Positive (FP) | A negative instance incorrectly predicted as positive. |
| Feature Extraction | The process of identifying meaningful patterns and representations from input data. |
| Feature Map | The output produced by a convolutional or other feature-processing layer. |
| Fine-Tuning | The process of further training a pretrained model on a target dataset. |
| FLOPs | Floating-point operations used as a measure of computational complexity. |
| Forward Propagation | The process of passing input data through a network to generate predictions. |
| Fully Connected Layer | A layer in which each neuron connects to every neuron in the previous layer. |

## G

| Term | Definition |
|---|---|
| Global Average Pooling | A pooling operation that averages each feature map across its entire spatial dimensions. |
| Gradient | A mathematical quantity representing the rate and direction of change of a function. |
| Gradient Descent | An optimization method that updates model parameters to minimize a loss function. |
| Ground Truth | The reference labels or annotations used to evaluate model predictions. |
| Grouped Convolution | A convolution operation that divides input channels into groups and processes them separately. |

## H

| Term | Definition |
|---|---|
| Hard Example Mining | A training strategy that gives greater attention to difficult or incorrectly predicted examples. |
| Hidden Layer | A neural network layer located between the input and output layers. |
| Hyperparameter | A configuration value set before or during training, such as learning rate or batch size. |
| Hyperparameter Optimization | The process of searching for effective hyperparameter configurations. |

## I

| Term | Definition |
|---|---|
| Image Classification | The task of predicting the category of an input image. |
| Image Segmentation | The process of assigning a class label to individual pixels or voxels. |
| Inception Module | A CNN building block that processes features through multiple parallel convolutional paths. |
| Instance Normalization | A normalization technique that normalizes individual samples and channels. |
| Intersection over Union (IoU) | A metric measuring the overlap between predicted and ground-truth regions. |

## J

| Term | Definition |
|---|---|
| Jaccard Index | Another name for Intersection over Union (IoU), measuring set overlap. |

## K

| Term | Definition |
|---|---|
| Kernel | A learnable filter used in convolution operations. |
| Kernel Size | The spatial dimensions of a convolutional filter, such as 3×3 or 5×5. |
| K-Fold Cross-Validation | A validation method that divides data into K subsets and repeatedly trains and evaluates using different splits. |

## L

| Term | Definition |
|---|---|
| Layer | A computational component of a neural network. |
| Learning Rate | A hyperparameter controlling the magnitude of parameter updates during optimization. |
| Learning Rate Scheduler | A technique that changes the learning rate during training. |
| Leaky ReLU | An activation function that allows a small negative output for negative inputs. |
| Logits | Raw model outputs before applying a probability transformation such as Softmax. |
| Loss Function | A mathematical function that measures the difference between predictions and target values. |

## M

| Term | Definition |
|---|---|
| mAP (Mean Average Precision) | An object detection evaluation metric calculated by averaging Average Precision across classes. |
| Max Pooling | A pooling operation that selects the maximum value within a local region. |
| Mean Squared Error (MSE) | A regression loss function that calculates the average squared prediction error. |
| Medical Image Segmentation | The process of identifying anatomical structures or pathological regions in medical images. |
| MobileNet | A family of lightweight CNN architectures designed for computationally efficient inference. |
| Model Parameters | Learnable values, such as weights and biases, optimized during training. |
| Momentum | An optimization technique that uses previous gradients to smooth parameter updates. |

## N

| Term | Definition |
|---|---|
| Negative Sample | A training example that does not belong to the target positive class. |
| Neural Network | A computational model composed of interconnected artificial neurons. |
| Non-Maximum Suppression (NMS) | A technique used in object detection to remove highly overlapping duplicate predictions. |
| Normalization | A process of adjusting data or feature distributions to improve training stability. |

## O

| Term | Definition |
|---|---|
| Object Detection | The task of identifying objects and predicting their bounding boxes in an image. |
| Optimizer | An algorithm responsible for updating model parameters to minimize the loss function. |
| Overfitting | A condition where a model performs well on training data but poorly on unseen data. |

## P

| Term | Definition |
|---|---|
| Padding | Additional values added around input boundaries during convolution or pooling. |
| Parameters | Trainable weights and biases within a neural network. |
| Precision | The proportion of predicted positive instances that are actually positive. |
| Pretrained Model | A model that has already been trained on a dataset before being adapted to another task. |
| Pooling | An operation that reduces the spatial dimensions of feature maps. |
| Post-processing | Operations applied to model predictions to improve or refine the final output. |

## Q

| Term | Definition |
|---|---|
| Quantization | A model optimization technique that represents weights and activations using lower numerical precision. |

## R

| Term | Definition |
|---|---|
| Recall | The proportion of actual positive instances correctly identified by a model. |
| Receptive Field | The region of the input that influences a particular neuron or feature-map location. |
| Rectified Linear Unit (ReLU) | An activation function defined as max(0, x). |
| Regularization | Techniques used to reduce overfitting and improve generalization. |
| Residual Connection | A shortcut connection that adds an earlier feature representation to a later layer's output. |
| ResNet | A CNN architecture that uses residual connections to facilitate the training of deep networks. |
| R-CNN | A family of object detection architectures based on region proposals and CNN feature extraction. |
| ROC-AUC | The area under the Receiver Operating Characteristic curve, measuring classification discrimination. |

## S

| Term | Definition |
|---|---|
| Semantic Segmentation | The process of assigning a semantic class to every pixel in an image. |
| Sensitivity | Another name for recall or true positive rate. |
| Sigmoid | An activation function that maps values into the range 0 to 1. |
| Skip Connection | A connection that bypasses one or more network layers to transfer earlier features. |
| Softmax | A function that converts logits into a probability distribution across classes. |
| Specificity | The proportion of actual negative instances correctly identified. |
| Stride | The number of pixels by which a convolutional or pooling filter moves across an input. |
| Supervised Learning | A learning approach that uses labeled training data. |

## T

| Term | Definition |
|---|---|
| Test Set | A dataset reserved for final evaluation of model performance. |
| Transfer Learning | Reusing knowledge learned by a pretrained model for a different but related task. |
| Training Set | The dataset used to optimize model parameters. |
| True Negative (TN) | A negative instance correctly predicted as negative. |
| True Positive (TP) | A positive instance correctly predicted as positive. |
| Transformer | A neural network architecture based on attention mechanisms. |

## U

| Term | Definition |
|---|---|
| Underfitting | A condition where a model fails to learn the underlying patterns in the training data. |
| U-Net | An encoder-decoder CNN architecture with skip connections, widely used for image segmentation. |
| Upsampling | Increasing the spatial resolution of a feature map. |

## V

| Term | Definition |
|---|---|
| Validation Set | A dataset used to monitor model performance and tune hyperparameters during development. |
| Variance | A measure of how much model predictions or learned parameters change across different training datasets. |
| Voxel | A three-dimensional equivalent of a pixel, representing a volume element in 3D medical imaging. |
| VGG | A family of CNN architectures known for using repeated small convolutional filters. |

## W

| Term | Definition |
|---|---|
| Weight | A learnable parameter that determines the strength of a connection in a neural network. |
| Weight Decay | A regularization technique that discourages excessively large model weights. |
| Weighted Loss | A loss function that assigns different importance to different classes or samples. |

## X

| Term | Definition |
|---|---|
| Xception | A CNN architecture based on depthwise separable convolutions. |

## Y

| Term | Definition |
|---|---|
| YOLO (You Only Look Once) | A family of real-time object detection models that predict object locations and classes in a unified framework. |

## Z

| Term | Definition |
|---|---|
| Zero Padding | Adding zeros around an input's boundaries before applying convolution. |
| Zero-Shot Learning | A learning approach where a model predicts classes or handles tasks without receiving task-specific labeled training examples. |

---

# Important Mathematical Notations

The following mathematical notations frequently appear in CNN architecture descriptions and research papers.

| Symbol | Meaning |
|---|---|
| W | Weight matrix or filter weights |
| b | Bias |
| x | Input data |
| y | Ground-truth output |
| ŷ | Predicted output |
| f(x) | Function applied to input x |
| L | Loss function |
| η | Learning rate |
| ∇ | Gradient operator |
| σ | Sigmoid function or standard deviation, depending on context |
| C | Number of channels or classes, depending on context |
| H | Height |
| W | Width |
| D | Depth |
| K | Kernel size or number of folds, depending on context |
| N | Number of samples |
| TP | True Positive |
| TN | True Negative |
| FP | False Positive |
| FN | False Negative |

# Common Evaluation Formulas

### Accuracy

\[
Accuracy = \frac{TP+TN}{TP+TN+FP+FN}
\]

### Precision

\[
Precision = \frac{TP}{TP+FP}
\]

### Recall / Sensitivity

\[
Recall = \frac{TP}{TP+FN}
\]

### Specificity

\[
Specificity = \frac{TN}{TN+FP}
\]

### F1-Score

\[
F1 = 2 \times \frac{Precision \times Recall}{Precision+Recall}
\]

### Intersection over Union (IoU)

\[
IoU = \frac{|A \cap B|}{|A \cup B|}
\]

### Dice Coefficient

\[
Dice = \frac{2|A \cap B|}{|A|+|B|}
\]

Where:

- A = Predicted region
- B = Ground-truth region

---

# Navigation

| Previous Page | Current Page | Next Page |
|---|---|---|
| [[Training-and-Evaluation](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Training-and-Evaluation)](Training-and-Evaluation) | **Glossary** | [[References](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/References)](References) |

---

**Contribution:** Contributions are welcome. If you find a missing term, an incorrect definition, or an opportunity to improve an explanation, feel free to suggest an update.