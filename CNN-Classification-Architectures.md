<h1><span>CNN Classification Architectures</span></h1><h2><span>1. Introduction</span></h2><p><span>Image Classification is one of the fundamental tasks in Computer Vision. Its objective is to assign an input image to one or more predefined categories.</span></p><p><span>For example:</span></p><ul><li><p><span>Cat vs Dog Classification</span></p></li><li><p><span>Brain Tumor Classification</span></p></li><li><p><span>Pneumonia Detection</span></p></li><li><p><span>Plant Disease Classification</span></p></li><li><p><span>Object Recognition</span></p></li><li><p><span>Medical Image Classification</span></p></li></ul><p><span>Convolutional Neural Networks (CNNs) are widely used for image classification because they automatically learn hierarchical visual representations from image data.</span></p><p><span>This page explores major CNN classification architectures, their internal structures, design principles, advantages, limitations, and comparisons.</span></p><div><hr></div><h1><span>2. What Is Image Classification?</span></h1><p><span>Image classification is the process of predicting the category of an input image.</span></p><h3><span>General Classification Pipeline</span></h3><pre><code><span>Input Image
     |
     v
Preprocessing
     |
     v
CNN Feature Extraction
     |
     v
Feature Representation
     |
     v
Global Pooling / Flatten
     |
     v
Fully Connected Layer
     |
     v
Softmax / Sigmoid
     |
     v
Predicted Class</span></code></pre><h3><span>Mathematical Representation</span></h3><p><span>Let an input image be represented as:</span></p><p><code><span>X ∈ R^(H × W × C)</span></code></p><p><span>Where:</span></p><ul><li><p><span>H = Image height</span></p></li><li><p><span>W = Image width</span></p></li><li><p><span>C = Number of channels</span></p></li></ul><p><span>A CNN learns a mapping:</span></p><p><code><span>f(X; θ) = ŷ</span></code></p><p><span>Where:</span></p><ul><li><p><span>X = Input image</span></p></li><li><p><span>θ = Learnable model parameters</span></p></li><li><p><span>ŷ = Predicted class probabilities or scores</span></p></li></ul><p><span>For a multi-class classification problem, Softmax is commonly used:</span></p><p><code><span>P(y = i | X) = exp(z_i) / Σ exp(z_j)</span></code></p><p><span>Where </span><code><span>z_i</span></code><span> represents the logit for class i.</span></p><p><span>The predicted class is:</span></p><p><code><span>ŷ = argmax(P(y | X))</span></code></p><div><hr></div><h1><span>3. Basic Classification Architectures</span></h1><h2><span>3.1 LeNet-5</span></h2><h3><span>Introduction</span></h3><p><span>LeNet-5 is one of the earliest successful CNN architectures. It was developed by Yann LeCun and colleagues for handwritten digit recognition.</span></p><p><span>It established the foundation for modern convolutional neural networks.</span></p><h3><span>Architecture</span></h3><pre><code><span>Input: 32 × 32 × 1
        |
        v
C1: Conv 5×5, 6 Filters
        |
        v
S2: Average Pooling
        |
        v
C3: Conv 5×5, 16 Filters
        |
        v
S4: Average Pooling
        |
        v
C5: Conv 5×5, 120 Filters
        |
        v
F6: Fully Connected, 84
        |
        v
Output: 10 Classes</span></code></pre><h3><span>Main Components</span></h3><ul><li><p><span>Convolutional layers extract image features.</span></p></li><li><p><span>Average pooling reduces spatial dimensions.</span></p></li><li><p><span>Fully connected layers perform classification.</span></p></li><li><p><span>Original LeNet-5 used tanh activations and trainable subsampling.</span></p></li></ul><h3><span>Advantages</span></h3><ul><li><p><span>Simple architecture.</span></p></li><li><p><span>Low computational requirements.</span></p></li><li><p><span>Excellent for understanding CNN fundamentals.</span></p></li></ul><h3><span>Limitations</span></h3><ul><li><p><span>Limited feature extraction capacity for complex images.</span></p></li><li><p><span>Not designed for modern large-scale image datasets.</span></p></li></ul><div><hr></div><h2><span>3.2 AlexNet</span></h2><h3><span>Introduction</span></h3><p><span>AlexNet was introduced in 2012 and demonstrated the effectiveness of deep CNNs for large-scale image classification.</span></p><p><span>It played a major role in popularizing deep learning in Computer Vision.</span></p><h3><span>Architecture</span></h3><pre><code><span>Input: 227 × 227 × 3
        |
        v
Conv1: 96 Filters, 11×11, Stride 4
        |
        v
ReLU + Max Pooling
        |
        v
Conv2: 256 Filters, 5×5
        |
        v
ReLU + Max Pooling
        |
        v
Conv3: 384 Filters, 3×3
        |
        v
Conv4: 384 Filters, 3×3
        |
        v
Conv5: 256 Filters, 3×3
        |
        v
Max Pooling
        |
        v
FC1: 4096
        |
        v
FC2: 4096
        |
        v
FC3: 1000
        |
        v
Softmax</span></code></pre><h3><span>Important Features</span></h3><ul><li><p><span>ReLU activation.</span></p></li><li><p><span>Dropout regularization.</span></p></li><li><p><span>Max pooling.</span></p></li><li><p><span>Data augmentation.</span></p></li><li><p><span>GPU-based training.</span></p></li><li><p><span>Local Response Normalization in the original design.</span></p></li></ul><h3><span>Advantages</span></h3><ul><li><p><span>Demonstrated strong performance on ImageNet.</span></p></li><li><p><span>Introduced practical deep CNN training techniques.</span></p></li><li><p><span>Established a foundation for later architectures.</span></p></li></ul><h3><span>Limitations</span></h3><ul><li><p><span>Large parameter count.</span></p></li><li><p><span>High memory consumption.</span></p></li><li><p><span>Expensive fully connected layers.</span></p></li></ul><div><hr></div><h2><span>3.3 ZFNet</span></h2><h3><span>Introduction</span></h3><p><span>ZFNet was introduced as an improvement over AlexNet.</span></p><p><span>It focused on understanding and improving the internal behavior of CNNs through visualization techniques.</span></p><h3><span>Main Contributions</span></h3><ul><li><p><span>Improved early convolution filter sizes and strides.</span></p></li><li><p><span>Used feature visualization to understand learned representations.</span></p></li><li><p><span>Helped explain how CNN layers learn hierarchical features.</span></p></li></ul><h3><span>Architecture Overview</span></h3><p><span>ZFNet follows a structure similar to AlexNet:</span></p><pre><code><span>Input Image
    |
    v
Convolution
    |
    v
Max Pooling
    |
    v
Convolution Blocks
    |
    v
Deeper Convolution Layers
    |
    v
Fully Connected Layers
    |
    v
Classification</span></code></pre><h3><span>Advantages</span></h3><ul><li><p><span>Improved feature extraction compared with the original AlexNet configuration.</span></p></li><li><p><span>Helped make CNN representations more interpretable.</span></p></li></ul><h3><span>Limitations</span></h3><ul><li><p><span>Retains many of AlexNet's computational limitations.</span></p></li><li><p><span>Does not introduce a fundamentally new connectivity pattern.</span></p></li></ul><div><hr></div><h1><span>4. VGG Classification Architectures</span></h1><h2><span>4.1 Introduction</span></h2><p><span>VGG architectures use repeated small convolution filters to construct deep CNNs.</span></p><p><span>The design is based on stacking 3 × 3 convolutions with ReLU activation and periodic max pooling.</span></p><h3><span>General VGG Structure</span></h3><pre><code><span>Input Image
    |
    v
Convolution Block 1
    |
    v
Max Pooling
    |
    v
Convolution Block 2
    |
    v
Max Pooling
    |
    v
Convolution Block 3
    |
    v
Max Pooling
    |
    v
Convolution Block 4
    |
    v
Max Pooling
    |
    v
Convolution Block 5
    |
    v
Max Pooling
    |
    v
Fully Connected Layers
    |
    v
Classification</span></code></pre><h2><span>4.2 VGG11</span></h2><ul><li><p><span>11 learnable weight layers.</span></p></li><li><p><span>Eight convolutional layers.</span></p></li><li><p><span>Three fully connected layers.</span></p></li><li><p><span>Relatively lightweight compared with deeper VGG variants.</span></p></li></ul><h2><span>4.3 VGG13</span></h2><ul><li><p><span>13 learnable weight layers.</span></p></li><li><p><span>Ten convolutional layers.</span></p></li><li><p><span>Three fully connected layers.</span></p></li><li><p><span>Uses additional convolutional depth compared with VGG11.</span></p></li></ul><h2><span>4.4 VGG16</span></h2><ul><li><p><span>16 learnable weight layers.</span></p></li><li><p><span>Thirteen convolutional layers.</span></p></li><li><p><span>Three fully connected layers.</span></p></li><li><p><span>Widely used as a pretrained feature extractor.</span></p></li></ul><h2><span>4.5 VGG19</span></h2><ul><li><p><span>19 learnable weight layers.</span></p></li><li><p><span>Sixteen convolutional layers.</span></p></li><li><p><span>Three fully connected layers.</span></p></li><li><p><span>Deeper feature extraction than VGG16.</span></p></li></ul><h3><span>VGG Comparison</span></h3>
Model | Conv Layers | FC Layers | Total Learnable Layers
-- | -- | -- | --
VGG11 | 8 | 3 | 11
VGG13 | 10 | 3 | 13
VGG16 | 13 | 3 | 16
VGG19 | 16 | 3 | 19

<p><span>These are starting recommendations, not universal rankings. Always evaluate candidate architectures on the target dataset and hardware.</span></p><div><hr></div><h1><span>15. Key Takeaways</span></h1><ul><li><p><span>CNN classification architectures evolved from simple sequential networks to complex and efficient designs.</span></p></li><li><p><span>VGG uses repeated small convolution filters.</span></p></li><li><p><span>Inception uses parallel branches for multi-scale feature extraction.</span></p></li><li><p><span>ResNet uses shortcut connections to support deep networks.</span></p></li><li><p><span>DenseNet encourages feature reuse through dense connectivity.</span></p></li><li><p><span>MobileNet and ShuffleNet focus on computational efficiency.</span></p></li><li><p><span>EfficientNet balances depth, width, and resolution.</span></p></li><li><p><span>ConvNeXt modernizes convolutional network design.</span></p></li><li><p><span>Transfer learning helps adapt pretrained models to smaller datasets.</span></p></li></ul><div><hr></div><h1><span>16. Research Papers</span></h1><ol start="1"><li><p><a href="https://ieeexplore.ieee.org/document/726791"><span>LeNet-5: Gradient-Based Learning Applied to Document Recognition</span></a></p></li><li><p><a href="https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks"><span>ImageNet Classification with Deep Convolutional Neural Networks</span></a></p></li><li><p><a href="https://arxiv.org/abs/1311.2901"><span>Visualizing and Understanding Convolutional Networks</span></a></p></li><li><p><a href="https://arxiv.org/abs/1409.1556"><span>Very Deep Convolutional Networks for Large-Scale Image Recognition</span></a></p></li><li><p><a href="https://arxiv.org/abs/1409.4842"><span>Going Deeper with Convolutions</span></a></p></li><li><p><a href="https://arxiv.org/abs/1512.03385"><span>Deep Residual Learning for Image Recognition</span></a></p></li><li><p><a href="https://arxiv.org/abs/1608.06993"><span>Densely Connected Convolutional Networks</span></a></p></li><li><p><a href="https://arxiv.org/abs/1704.04861"><span>MobileNets: Efficient Convolutional Neural Networks for Mobile Vision Applications</span></a></p></li><li><p><a href="https://arxiv.org/abs/1707.01083"><span>ShuffleNet: An Extremely Efficient Convolutional Neural Network for Mobile Devices</span></a></p></li><li><p><a href="https://arxiv.org/abs/1602.07360"><span>SqueezeNet: AlexNet-level Accuracy with 50x Fewer Parameters</span></a></p></li><li><p><a href="https://arxiv.org/abs/1905.11946"><span>EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks</span></a></p></li><li><p><a href="https://arxiv.org/abs/2201.03545"><span>A ConvNet for the 2020s</span></a></p></li></ol><div><hr></div><h1><span>17. Navigation</span></h1><ul><li><p><a href="Home"><span>Wiki Home</span></a></p></li><li><p><a href="CNN-Fundamentals"><span>CNN Fundamentals</span></a></p></li><li><p><a href="Architecture-Families"><span>Architecture Families</span></a></p></li><li><p><a href="Segmentation-Architectures"><span>Segmentation Architectures</span></a></p></li><li><p><a href="Object-Detection"><span>Object Detection</span></a></p></li><li><p><a href="Medical-Image-Analysis"><span>Medical Image Analysis</span></a></p></li><li><p><a href="Training-and-Evaluation"><span>Training and Evaluation</span></a></p></li><li><p><a href="Glossary"><span>Glossary</span></a></p></li><li><p><a href="References"><span>References</span></a></p></li></ul><div><hr></div><p><span>&lt;div align="center"&gt;</span></p><p><strong><span>CNN Model Dictionary</span></strong></p><p><em><span>Explore. Understand. Compare. Research.</span></em></p><p><span>&lt;/div&gt;</span></p># CNN Classification Architectures

## 1. Introduction

Image Classification is one of the fundamental tasks in Computer Vision. Its objective is to assign an input image to one or more predefined categories.

For example:
- Cat vs Dog Classification
- Brain Tumor Classification
- Pneumonia Detection
- Plant Disease Classification
- Object Recognition
- Medical Image Classification

Convolutional Neural Networks (CNNs) are widely used for image classification because they automatically learn hierarchical visual representations from image data.

This page explores major CNN classification architectures, their internal structures, design principles, advantages, limitations, and comparisons.

---

# 2. What Is Image Classification?

Image classification is the process of predicting the category of an input image.

### General Classification Pipeline

```text
Input Image
     |
     v
Preprocessing
     |
     v
CNN Feature Extraction
     |
     v
Feature Representation
     |
     v
Global Pooling / Flatten
     |
     v
Fully Connected Layer
     |
     v
Softmax / Sigmoid
     |
     v
Predicted Class
```

### Mathematical Representation

Let an input image be represented as:

`X ∈ R^(H × W × C)`

Where:

- H = Image height
- W = Image width
- C = Number of channels

A CNN learns a mapping:

`f(X; θ) = ŷ`

Where:

- X = Input image
- θ = Learnable model parameters
- ŷ = Predicted class probabilities or scores

For a multi-class classification problem, Softmax is commonly used:

`P(y = i | X) = exp(z_i) / Σ exp(z_j)`

Where `z_i` represents the logit for class i.

The predicted class is:

`ŷ = argmax(P(y | X))`

---

# 3. Basic Classification Architectures

## 3.1 LeNet-5

### Introduction

LeNet-5 is one of the earliest successful CNN architectures. It was developed by Yann LeCun and colleagues for handwritten digit recognition.

It established the foundation for modern convolutional neural networks.

### Architecture

```text
Input: 32 × 32 × 1
        |
        v
C1: Conv 5×5, 6 Filters
        |
        v
S2: Average Pooling
        |
        v
C3: Conv 5×5, 16 Filters
        |
        v
S4: Average Pooling
        |
        v
C5: Conv 5×5, 120 Filters
        |
        v
F6: Fully Connected, 84
        |
        v
Output: 10 Classes
```

### Main Components

- Convolutional layers extract image features.
- Average pooling reduces spatial dimensions.
- Fully connected layers perform classification.
- Original LeNet-5 used tanh activations and trainable subsampling.

### Advantages

- Simple architecture.
- Low computational requirements.
- Excellent for understanding CNN fundamentals.

### Limitations

- Limited feature extraction capacity for complex images.
- Not designed for modern large-scale image datasets.

---

## 3.2 AlexNet

### Introduction

AlexNet was introduced in 2012 and demonstrated the effectiveness of deep CNNs for large-scale image classification.

It played a major role in popularizing deep learning in Computer Vision.

### Architecture

```text
Input: 227 × 227 × 3
        |
        v
Conv1: 96 Filters, 11×11, Stride 4
        |
        v
ReLU + Max Pooling
        |
        v
Conv2: 256 Filters, 5×5
        |
        v
ReLU + Max Pooling
        |
        v
Conv3: 384 Filters, 3×3
        |
        v
Conv4: 384 Filters, 3×3
        |
        v
Conv5: 256 Filters, 3×3
        |
        v
Max Pooling
        |
        v
FC1: 4096
        |
        v
FC2: 4096
        |
        v
FC3: 1000
        |
        v
Softmax
```

### Important Features

- ReLU activation.
- Dropout regularization.
- Max pooling.
- Data augmentation.
- GPU-based training.
- Local Response Normalization in the original design.

### Advantages

- Demonstrated strong performance on ImageNet.
- Introduced practical deep CNN training techniques.
- Established a foundation for later architectures.

### Limitations

- Large parameter count.
- High memory consumption.
- Expensive fully connected layers.

---

## 3.3 ZFNet

### Introduction

ZFNet was introduced as an improvement over AlexNet.

It focused on understanding and improving the internal behavior of CNNs through visualization techniques.

### Main Contributions

- Improved early convolution filter sizes and strides.
- Used feature visualization to understand learned representations.
- Helped explain how CNN layers learn hierarchical features.

### Architecture Overview

ZFNet follows a structure similar to AlexNet:

```text
Input Image
    |
    v
Convolution
    |
    v
Max Pooling
    |
    v
Convolution Blocks
    |
    v
Deeper Convolution Layers
    |
    v
Fully Connected Layers
    |
    v
Classification
```

### Advantages

- Improved feature extraction compared with the original AlexNet configuration.
- Helped make CNN representations more interpretable.

### Limitations

- Retains many of AlexNet's computational limitations.
- Does not introduce a fundamentally new connectivity pattern.

---

# 4. VGG Classification Architectures

## 4.1 Introduction

VGG architectures use repeated small convolution filters to construct deep CNNs.

The design is based on stacking 3 × 3 convolutions with ReLU activation and periodic max pooling.

### General VGG Structure

```text
Input Image
    |
    v
Convolution Block 1
    |
    v
Max Pooling
    |
    v
Convolution Block 2
    |
    v
Max Pooling
    |
    v
Convolution Block 3
    |
    v
Max Pooling
    |
    v
Convolution Block 4
    |
    v
Max Pooling
    |
    v
Convolution Block 5
    |
    v
Max Pooling
    |
    v
Fully Connected Layers
    |
    v
Classification
```

## 4.2 VGG11

- 11 learnable weight layers.
- Eight convolutional layers.
- Three fully connected layers.
- Relatively lightweight compared with deeper VGG variants.

## 4.3 VGG13

- 13 learnable weight layers.
- Ten convolutional layers.
- Three fully connected layers.
- Uses additional convolutional depth compared with VGG11.

## 4.4 VGG16

- 16 learnable weight layers.
- Thirteen convolutional layers.
- Three fully connected layers.
- Widely used as a pretrained feature extractor.

## 4.5 VGG19

- 19 learnable weight layers.
- Sixteen convolutional layers.
- Three fully connected layers.
- Deeper feature extraction than VGG16.

### VGG Comparison

| Model | Conv Layers | FC Layers | Total Learnable Layers |
|---|---:|---:|---:|
| VGG11 | 8 | 3 | 11 |
| VGG13 | 10 | 3 | 13 |
| VGG16 | 13 | 3 | 16 |
| VGG19 | 16 | 3 | 19 |

### Advantages

- Simple architecture.
- Consistent convolutional design.
- Strong pretrained feature representations.

### Limitations

- Large model size.
- High computational requirements.
- Fully connected layers contribute significantly to parameter count.

---

# 5. Inception Classification Architectures

## 5.1 GoogLeNet

### Introduction

GoogLeNet introduced the Inception module to extract features at multiple spatial scales.

Instead of relying on a single convolution size, multiple operations are applied in parallel.

### Inception Module

```text
                 Input
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
    1×1 Conv    3×3 Conv    5×5 Conv
       |           |           |
       +-----------+-----------+
                   |
             Pooling Branch
                   |
                   v
             Concatenation
                   |
                   v
                 Output
```

The original GoogLeNet uses nine Inception modules and auxiliary classifiers to help training.

### Main Characteristics

- Multi-scale feature extraction.
- 1 × 1 bottleneck convolutions.
- Global average pooling near the classifier.
- Auxiliary classification branches.

### Advantages

- Efficient use of computational resources for its time.
- Strong multi-scale feature extraction.
- Fewer parameters than many contemporary networks.

### Limitations

- Complex architecture.
- More difficult to customize than sequential models.

## 5.2 Inception-v3

Inception-v3 improves the original Inception design through factorized convolutions and other computational optimizations.

### Important Techniques

- Factorized convolutions.
- Asymmetric convolutions.
- Auxiliary classifier.
- Label smoothing in its training setup.
- Batch Normalization.

### Factorization Example

A 5 × 5 convolution can be replaced by two 3 × 3 convolutions in some settings.

Similarly, an n × n convolution can be factorized into 1 × n and n × 1 convolutions.

## 5.3 Inception-ResNet

Inception-ResNet combines Inception-style parallel branches with residual connections.

```text
Input
  |
  v
Inception Branches
  |
  v
Concatenation
  |
  v
1×1 Convolution
  |
  v
Residual Addition
  |
  v
Output
```

This combines multi-scale feature extraction with residual learning.

---

# 6. Residual Classification Architectures

## 6.1 ResNet

### Introduction

ResNet introduced residual learning to make deep neural networks easier to optimize.

Instead of learning a complete transformation directly, residual blocks learn a residual mapping and add the original input through a shortcut connection.

### Residual Block

```text
          Input
             |
      +------+----------------+
      |                       |
      v                       |
   Conv 3×3                   |
      |                       |
      v                       |
   BatchNorm                  |
      |                       |
      v                       |
     ReLU                     |
      |                       |
      v                       |
   Conv 3×3                   |
      |                       |
      v                       |
   BatchNorm                  |
      |                       |
      +-----------+-----------+
                  |
                  v
                Add
                  |
                  v
                 ReLU
                  |
                  v
                Output
```

### Major ResNet Variants

| Model | Depth | Main Block |
|---|---:|---|
| ResNet-18 | 18 | Basic Block |
| ResNet-34 | 34 | Basic Block |
| ResNet-50 | 50 | Bottleneck Block |
| ResNet-101 | 101 | Bottleneck Block |
| ResNet-152 | 152 | Bottleneck Block |

### Basic Block

Typically uses two 3 × 3 convolutions.

### Bottleneck Block

Typically uses:

```text
1×1 Conv → 3×3 Conv → 1×1 Conv
```

The first convolution reduces channel dimensions, the second processes spatial features, and the third expands the channels.

### Advantages

- Easier optimization of deeper networks.
- Strong feature representations.
- Widely used in transfer learning.
- Useful as a backbone for many vision tasks.

### Limitations

- Deep models require more computational resources.
- Higher inference latency than many lightweight architectures.

---

# 7. DenseNet Classification Architectures

## 7.1 Introduction

DenseNet connects each layer to all preceding layers within a dense block.

This promotes feature reuse and improves information flow.

### Dense Connectivity

```text
Input
  |
  +----------------------+
  |                      |
  v                      |
Dense Layer 1            |
  |                      |
  +----------+           |
             |           |
             v           |
        Concatenation    |
             |           |
             v           |
        Dense Layer 2    |
             |           |
             +-----------+
             |
             v
        Concatenation
             |
             v
        Dense Layer 3
             |
             v
           Output
```

### DenseNet Variants

| Model | Depth |
|---|---:|
| DenseNet-121 | 121 |
| DenseNet-169 | 169 |
| DenseNet-201 | 201 |
| DenseNet-264 | 264 |

### Main Components

- Dense blocks.
- Transition layers.
- Batch Normalization.
- ReLU.
- Global average pooling.
- Classification layer.

### Advantages

- Strong feature reuse.
- Efficient information propagation.
- Can achieve competitive performance with relatively fewer parameters than some comparable architectures.

### Limitations

- Dense concatenation can increase memory consumption.
- Feature-map storage can become expensive.

---

# 8. Mobile and Lightweight Classification Architectures

## 8.1 MobileNet

MobileNet architectures are designed for computational efficiency and deployment on mobile or embedded hardware.

### MobileNetV1

Uses depthwise separable convolution.

```text
Input
  |
  v
Depthwise Convolution
  |
  v
Pointwise 1×1 Convolution
  |
  v
Feature Output
```

### MobileNetV2

Introduces inverted residual blocks and linear bottlenecks.

```text
Input
  |
  v
1×1 Expansion
  |
  v
Depthwise Convolution
  |
  v
1×1 Linear Projection
  |
  v
Residual Connection
  |
  v
Output
```

### MobileNetV3

Combines efficient building blocks with hardware-aware design.

Important features include:
- Squeeze-and-Excitation modules in selected blocks.
- Hard-Swish activation in selected layers.
- Inverted residual blocks.
- Neural architecture search and hardware-aware optimization.

## 8.2 ShuffleNet

ShuffleNet uses group convolutions and channel shuffle operations.

The channel shuffle operation allows information to flow between different channel groups.

### Simplified Design

```text
Input
  |
  v
Pointwise Group Conv
  |
  v
Channel Shuffle
  |
  v
Depthwise Conv
  |
  v
Pointwise Group Conv
  |
  v
Output
```

## 8.3 SqueezeNet

SqueezeNet aims to reduce the number of model parameters while maintaining competitive classification performance.

Its primary building block is the Fire module.

### Fire Module

```text
Input
  |
  v
1×1 Squeeze Conv
  |
  v
+----------------+
|                |
v                v
1×1 Expand     3×3 Expand
|                |
+----------------+
        |
        v
   Concatenation
        |
        v
      Output
```

## 8.4 GhostNet

GhostNet generates additional feature maps using inexpensive operations from a smaller set of intrinsic feature maps.

Its purpose is to reduce redundant computation.

### Advantages of Lightweight Models

- Lower model size.
- Faster inference in suitable environments.
- Reduced computational cost.
- Suitable for edge deployment.

### Limitations

- May sacrifice accuracy for efficiency.
- Hardware implementation strongly affects actual speed.
- Performance can decrease on difficult datasets.

---

# 9. EfficientNet Classification Architectures

## 9.1 Introduction

EfficientNet uses compound scaling to balance model depth, width, and input resolution.

It provides a systematic approach to creating multiple model sizes.

### Compound Scaling

```text
          Baseline Network
                 |
       +---------+---------+
       |         |         |
       v         v         v
     Depth     Width   Resolution
       |         |         |
       +---------+---------+
                 |
                 v
         Compound Scaling
                 |
                 v
            EfficientNet
```

### Scaling Equation

```text
d = α^φ

w = β^φ

r = γ^φ
```

Where:

- d = Network depth scaling.
- w = Network width scaling.
- r = Input resolution scaling.
- φ = Scaling coefficient.

### EfficientNet Variants

| Model | General Configuration |
|---|---|
| EfficientNet-B0 | Baseline |
| EfficientNet-B1 | Small scaling increase |
| EfficientNet-B2 | Further scaling |
| EfficientNet-B3 | Medium scaling |
| EfficientNet-B4 | Larger configuration |
| EfficientNet-B5 | High-capacity configuration |
| EfficientNet-B6 | Very high-capacity configuration |
| EfficientNet-B7 | Largest original B-series configuration |

EfficientNetV2 introduced training-aware improvements and variants such as EfficientNetV2-S, EfficientNetV2-M, and EfficientNetV2-L.

### Advantages

- Balanced scaling.
- Good accuracy-to-computation trade-off.
- Effective transfer learning backbone.

### Limitations

- Larger variants require more resources.
- Actual speed varies across hardware.
- Input resolution and batch size affect deployment performance.

---

# 10. ConvNeXt Classification Architectures

## 10.1 Introduction

ConvNeXt is a modern pure CNN architecture that updates traditional convolutional network design using ideas from contemporary vision models.

It retains convolution-based feature extraction rather than replacing convolutions with self-attention.

### ConvNeXt Block

```text
Input
  |
  v
7×7 Depthwise Conv
  |
  v
Layer Normalization
  |
  v
1×1 Linear Expansion
  |
  v
GELU
  |
  v
1×1 Linear Projection
  |
  v
Residual Addition
  |
  v
Output
```

### Main Variants

- ConvNeXt-Tiny
- ConvNeXt-Small
- ConvNeXt-Base
- ConvNeXt-Large
- ConvNeXt-XLarge

### Advantages

- Modern convolutional design.
- Strong image classification performance.
- Useful for transfer learning.
- Can serve as a backbone for other vision tasks.

### Limitations

- Large variants can be computationally expensive.
- Not necessarily optimal for mobile deployment.

---

# 11. Classification Architecture Comparison

| Architecture | Main Innovation | Connectivity | Relative Complexity | Typical Use |
|---|---|---|---|---|
| LeNet-5 | Early CNN feature extraction | Sequential | Low | Handwritten digit recognition |
| AlexNet | Deep CNN with ReLU and dropout | Sequential | Medium | Image classification |
| ZFNet | Feature visualization and improved filter design | Sequential | Medium | Classification |
| VGG | Stacked 3×3 convolutions | Sequential | High | Transfer learning |
| GoogLeNet | Inception modules | Parallel branches | Medium | Multi-scale classification |
| ResNet | Residual connections | Skip connections | Medium–High | Classification and feature extraction |
| DenseNet | Dense feature reuse | Dense connections | High memory demand | Classification and medical imaging |
| MobileNet | Depthwise separable convolution | Lightweight blocks | Low | Mobile and edge AI |
| ShuffleNet | Group convolution and channel shuffle | Lightweight blocks | Low | Edge deployment |
| SqueezeNet | Fire modules | Lightweight blocks | Low | Small model deployment |
| EfficientNet | Compound scaling | MBConv-based blocks | Variable | Efficient classification |
| ConvNeXt | Modernized CNN blocks | Residual connections | Variable | Modern vision backbone |

*Complexity labels are qualitative and depend on the specific model variant and implementation.*

---

# 12. Transfer Learning for Classification

Transfer learning uses a model pretrained on a large dataset and adapts it to a new classification task.

This is particularly useful when the target dataset is relatively small.

### Transfer Learning Pipeline

```text
Pretrained CNN
      |
      v
Load Model Weights
      |
      v
Replace Classification Head
      |
      v
Freeze Backbone (Optional)
      |
      v
Train New Classifier
      |
      v
Fine-Tune Selected Layers
      |
      v
Evaluate Model
```

### Feature Extraction

The pretrained backbone is frozen, and only the new classification head is trained.

### Fine-Tuning

Some or all backbone layers are unfrozen and updated using the target dataset.

### Common Pretrained Backbones

- ResNet50
- DenseNet121
- EfficientNet-B0
- MobileNetV3
- ConvNeXt-Tiny

---

# 13. Evaluation Metrics

Classification models should be evaluated using appropriate metrics.

## Accuracy

`Accuracy = (TP + TN) / (TP + TN + FP + FN)`

## Precision

`Precision = TP / (TP + FP)`

## Recall

`Recall = TP / (TP + FN)`

## F1-Score

`F1 = 2 × (Precision × Recall) / (Precision + Recall)`

## Additional Metrics

- Macro F1-score.
- Weighted F1-score.
- ROC-AUC.
- PR-AUC.
- Confusion Matrix.
- Inference Latency.
- Model Parameters.
- FLOPs.

For imbalanced medical datasets, accuracy alone may be misleading. Macro-F1, sensitivity, specificity, and class-wise performance should also be considered.

---

# 14. How to Select a Classification Architecture

| Requirement | Suggested Starting Point |
|---|---|
| Learning basic CNNs | LeNet-5 |
| Understanding early deep CNNs | AlexNet |
| Simple and deep feature extraction | VGG16 |
| Multi-scale feature extraction | GoogLeNet |
| General-purpose feature extraction | ResNet50 |
| Feature reuse | DenseNet121 |
| Mobile deployment | MobileNetV3 |
| Small model size | SqueezeNet |
| Efficient classification | EfficientNet-B0 |
| Modern CNN backbone | ConvNeXt-Tiny |

These are starting recommendations, not universal rankings. Always evaluate candidate architectures on the target dataset and hardware.

---

# 15. Key Takeaways

- CNN classification architectures evolved from simple sequential networks to complex and efficient designs.
- VGG uses repeated small convolution filters.
- Inception uses parallel branches for multi-scale feature extraction.
- ResNet uses shortcut connections to support deep networks.
- DenseNet encourages feature reuse through dense connectivity.
- MobileNet and ShuffleNet focus on computational efficiency.
- EfficientNet balances depth, width, and resolution.
- ConvNeXt modernizes convolutional network design.
- Transfer learning helps adapt pretrained models to smaller datasets.

---

# 16. Research Papers

1. [[LeNet-5: Gradient-Based Learning Applied to Document Recognition](https://ieeexplore.ieee.org/document/726791)](https://ieeexplore.ieee.org/document/726791)
2. [[ImageNet Classification with Deep Convolutional Neural Networks](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks)](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks)
3. [[Visualizing and Understanding Convolutional Networks](https://arxiv.org/abs/1311.2901)](https://arxiv.org/abs/1311.2901)
4. [[Very Deep Convolutional Networks for Large-Scale Image Recognition](https://arxiv.org/abs/1409.1556)](https://arxiv.org/abs/1409.1556)
5. [[Going Deeper with Convolutions](https://arxiv.org/abs/1409.4842)](https://arxiv.org/abs/1409.4842)
6. [[Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)](https://arxiv.org/abs/1512.03385)
7. [[Densely Connected Convolutional Networks](https://arxiv.org/abs/1608.06993)](https://arxiv.org/abs/1608.06993)
8. [[MobileNets: Efficient Convolutional Neural Networks for Mobile Vision Applications](https://arxiv.org/abs/1704.04861)](https://arxiv.org/abs/1704.04861)
9. [[ShuffleNet: An Extremely Efficient Convolutional Neural Network for Mobile Devices](https://arxiv.org/abs/1707.01083)](https://arxiv.org/abs/1707.01083)
10. [[SqueezeNet: AlexNet-level Accuracy with 50x Fewer Parameters](https://arxiv.org/abs/1602.07360)](https://arxiv.org/abs/1602.07360)
11. [[EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks](https://arxiv.org/abs/1905.11946)](https://arxiv.org/abs/1905.11946)
12. [[A ConvNet for the 2020s](https://arxiv.org/abs/2201.03545)](https://arxiv.org/abs/2201.03545)

---

# 17. Navigation

- [[Wiki Home](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Home)](Home)
- [[CNN Fundamentals](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/CNN-Fundamentals)](CNN-Fundamentals)
- [[Architecture Families](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture-Families)](Architecture-Families)
- [[Segmentation Architectures](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Segmentation-Architectures)](Segmentation-Architectures)
- [[Object Detection](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Object-Detection)](Object-Detection)
- [[Medical Image Analysis](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Medical-Image-Analysis)](Medical-Image-Analysis)
- [[Training and Evaluation](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Training-and-Evaluation)](Training-and-Evaluation)
- [[Glossary](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Glossary)](Glossary)
- [[References](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/References)](References)

---

<div align="center">

**CNN Model Dictionary**

*Explore. Understand. Compare. Research.*

</div>