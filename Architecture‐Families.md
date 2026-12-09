<h1><span>CNN Architecture Families</span></h1><h2><span>1. Introduction</span></h2><p><span>Convolutional Neural Networks (CNNs) have evolved significantly since their introduction. Early architectures focused on basic convolution and pooling operations, while modern architectures introduced deeper networks, residual connections, dense connectivity, attention mechanisms, and computationally efficient designs.</span></p><p><span>CNN architectures can be grouped into different families based on their structural design, feature extraction strategies, connectivity patterns, and computational objectives.</span></p><p><span>This page explores the major CNN architecture families, their evolution, internal design principles, advantages, limitations, and differences.</span></p><div><hr></div><h1><span>2. Evolution of CNN Architectures</span></h1><p><span>The development of CNN architectures can be understood through several important milestones.</span></p>
Year | Architecture | Major Contribution
-- | -- | --
1998 | LeNet-5 | Early practical CNN for handwritten digit recognition
2012 | AlexNet | Popularized deep CNNs for large-scale image classification
2013 | ZFNet | Improved CNN feature visualization and filter design
2014 | VGGNet | Demonstrated the effectiveness of deeper networks using small convolutions
2014 | GoogLeNet | Introduced the Inception module
2015 | ResNet | Introduced residual learning and skip connections
2016 | DenseNet | Introduced dense connectivity between layers
2017 | MobileNet | Introduced efficient depthwise separable convolutions
2019 | EfficientNet | Introduced compound model scaling
2020 | EfficientNetV2 | Improved training efficiency and model scaling
2022 | ConvNeXt | Modernized pure CNN design using ideas inspired by Vision Transformers

<p><span>These are general starting points rather than universal rankings. Actual performance should be measured on the target dataset and hardware.</span></p><div><hr></div><h1><span>13. Key Takeaways</span></h1><ol start="1"><li><p><span>Basic CNN architectures established the foundation of convolutional feature extraction.</span></p></li><li><p><span>VGG demonstrated the effectiveness of deeper networks with small convolution filters.</span></p></li><li><p><span>Inception introduced parallel multi-scale feature extraction.</span></p></li><li><p><span>ResNet made very deep CNNs easier to optimize through residual connections.</span></p></li><li><p><span>DenseNet improved feature reuse through dense connectivity.</span></p></li><li><p><span>Mobile architectures reduced computational requirements for edge deployment.</span></p></li><li><p><span>EfficientNet introduced balanced scaling of depth, width, and resolution.</span></p></li><li><p><span>ConvNeXt modernized convolutional architecture design using contemporary training and structural practices.</span></p></li></ol><p><span>No single architecture is best for every computer vision task. The most appropriate architecture depends on accuracy requirements, computational resources, dataset characteristics, and deployment constraints.</span></p><div><hr></div><h1><span>14. Further Reading</span></h1><p><span>Explore the original research papers:</span></p><ul><li><p><a href="https://ieeexplore.ieee.org/document/726791"><span>LeNet-5: Gradient-Based Learning Applied to Document Recognition</span></a></p></li><li><p><a href="https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks"><span>ImageNet Classification with Deep Convolutional Neural Networks (AlexNet)</span></a></p></li><li><p><a href="https://arxiv.org/abs/1409.1556"><span>Very Deep Convolutional Networks for Large-Scale Image Recognition (VGG)</span></a></p></li><li><p><a href="https://arxiv.org/abs/1409.4842"><span>Going Deeper with Convolutions (GoogLeNet)</span></a></p></li><li><p><a href="https://arxiv.org/abs/1512.03385"><span>Deep Residual Learning for Image Recognition (ResNet)</span></a></p></li><li><p><a href="https://arxiv.org/abs/1608.06993"><span>Densely Connected Convolutional Networks (DenseNet)</span></a></p></li><li><p><a href="https://arxiv.org/abs/1704.04861"><span>MobileNets: Efficient Convolutional Neural Networks for Mobile Vision Applications</span></a></p></li><li><p><a href="https://arxiv.org/abs/1905.11946"><span>EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks</span></a></p></li><li><p><a href="https://arxiv.org/abs/2201.03545"><span>A ConvNet for the 2020s (ConvNeXt)</span></a></p></li></ul><div><hr></div><h1><span>15. Navigation</span></h1><ul><li><p><a href="Home"><span>Wiki Home</span></a></p></li><li><p><a href="CNN-Fundamentals"><span>CNN Fundamentals</span></a></p></li><li><p><a href="Classification-Architectures"><span>Classification Architectures</span></a></p></li><li><p><a href="Segmentation-Architectures"><span>Segmentation Architectures</span></a></p></li><li><p><a href="Object-Detection"><span>Object Detection</span></a></p></li><li><p><a href="Medical-Image-Analysis"><span>Medical Image Analysis</span></a></p></li><li><p><a href="Training-and-Evaluation"><span>Training and Evaluation</span></a></p></li><li><p><a href="Glossary"><span>Glossary</span></a></p></li><li><p><a href="References"><span>References</span></a></p></li></ul><div><hr></div><p><span>&lt;div align="center"&gt;</span></p><p><strong><span>CNN Model Dictionary</span></strong></p><p><em><span>Explore. Understand. Compare. Research.</span></em></p><p><span>&lt;/div&gt;</span></p># CNN Architecture Families

## 1. Introduction

Convolutional Neural Networks (CNNs) have evolved significantly since their introduction. Early architectures focused on basic convolution and pooling operations, while modern architectures introduced deeper networks, residual connections, dense connectivity, attention mechanisms, and computationally efficient designs.

CNN architectures can be grouped into different families based on their structural design, feature extraction strategies, connectivity patterns, and computational objectives.

This page explores the major CNN architecture families, their evolution, internal design principles, advantages, limitations, and differences.

---

# 2. Evolution of CNN Architectures

The development of CNN architectures can be understood through several important milestones.

| Year | Architecture | Major Contribution |
|---|---|---|
| 1998 | LeNet-5 | Early practical CNN for handwritten digit recognition |
| 2012 | AlexNet | Popularized deep CNNs for large-scale image classification |
| 2013 | ZFNet | Improved CNN feature visualization and filter design |
| 2014 | VGGNet | Demonstrated the effectiveness of deeper networks using small convolutions |
| 2014 | GoogLeNet | Introduced the Inception module |
| 2015 | ResNet | Introduced residual learning and skip connections |
| 2016 | DenseNet | Introduced dense connectivity between layers |
| 2017 | MobileNet | Introduced efficient depthwise separable convolutions |
| 2019 | EfficientNet | Introduced compound model scaling |
| 2020 | EfficientNetV2 | Improved training efficiency and model scaling |
| 2022 | ConvNeXt | Modernized pure CNN design using ideas inspired by Vision Transformers |

### General Evolution

```text
Basic CNN
   |
   v
LeNet-5
   |
   v
AlexNet / ZFNet
   |
   v
VGGNet
   |
   v
Inception Networks
   |
   v
Residual Networks
   |
   v
Dense Networks
   |
   v
Mobile & Efficient CNNs
   |
   v
EfficientNet
   |
   v
ConvNeXt
```

The evolution of CNN architectures was driven by several goals:

- Increasing feature extraction capability.
- Improving classification accuracy.
- Training deeper networks effectively.
- Reducing computational complexity.
- Improving memory efficiency.
- Supporting deployment on mobile and edge devices.

---

# 3. Basic CNN Architectures

## 3.1 Overview

Basic CNN architectures use a sequential arrangement of convolutional, activation, pooling, and fully connected layers.

The main objective is to extract hierarchical visual features from images.

### General Architecture

```text
Input Image
     |
     v
Convolution Layer
     |
     v
Activation Function
     |
     v
Pooling Layer
     |
     v
Convolution Layer
     |
     v
Activation Function
     |
     v
Pooling Layer
     |
     v
Flatten
     |
     v
Fully Connected Layer
     |
     v
Output
```

## 3.2 LeNet-5

LeNet-5 was introduced by Yann LeCun and colleagues for handwritten digit recognition.

### Main Characteristics

- Uses convolutional layers.
- Uses subsampling layers.
- Uses trainable feature extraction.
- Contains fully connected layers.
- Designed primarily for grayscale images.

### Architecture

```text
Input: 32 × 32 × 1
        |
        v
Conv1: 6 filters, 5 × 5
        |
        v
Average Pooling
        |
        v
Conv2: 16 filters, 5 × 5
        |
        v
Average Pooling
        |
        v
Conv3: 120 filters, 5 × 5
        |
        v
Fully Connected: 84
        |
        v
Output: 10 Classes
```

### Importance

LeNet-5 established the foundation for modern convolutional neural networks.

## 3.3 AlexNet

AlexNet significantly advanced deep learning for large-scale image classification.

### Main Characteristics

- Five convolutional layers.
- Three fully connected layers.
- ReLU activation.
- Max pooling.
- Dropout regularization.
- Originally trained using GPU acceleration.

### Architecture

```text
Input Image: 227 × 227 × 3
        |
        v
Conv1 + ReLU
        |
        v
Max Pooling
        |
        v
Conv2 + ReLU
        |
        v
Max Pooling
        |
        v
Conv3 + ReLU
        |
        v
Conv4 + ReLU
        |
        v
Conv5 + ReLU
        |
        v
Max Pooling
        |
        v
FC1 + Dropout
        |
        v
FC2 + Dropout
        |
        v
FC3
        |
        v
Classification
```

### Importance

AlexNet demonstrated that deep CNNs trained on large datasets could achieve strong image classification performance.

---

# 4. VGG Family

## 4.1 Introduction

VGG networks were introduced by the Visual Geometry Group at the University of Oxford.

The central idea was to construct deep CNN architectures using small 3 × 3 convolution filters.

Instead of relying on large convolution kernels, VGG stacks multiple small convolutions to increase the network's depth.

## 4.2 Core Design Principles

- Repeated 3 × 3 convolutions.
- 2 × 2 max pooling.
- Increasing channel dimensions.
- Sequential architecture.
- ReLU activation.

### VGG Architecture Pattern

```text
Input Image
     |
     v
Conv 3×3
     |
     v
Conv 3×3
     |
     v
Max Pooling
     |
     v
Conv 3×3
     |
     v
Conv 3×3
     |
     v
Max Pooling
     |
     v
Deeper Convolution Blocks
     |
     v
Fully Connected Layers
     |
     v
Classification
```

## 4.3 Major VGG Models

| Model | Depth | Main Characteristics |
|---|---:|---|
| VGG11 | 11 | Relatively shallow VGG architecture |
| VGG13 | 13 | Additional convolutional layers |
| VGG16 | 16 | Widely used deep VGG architecture |
| VGG19 | 19 | Deeper configuration |

## 4.4 Advantages

- Simple and consistent architecture.
- Easy to understand and implement.
- Strong feature extraction capability.
- Useful as a pretrained feature extractor.

## 4.5 Limitations

- Large number of parameters.
- High memory consumption.
- Computationally expensive.
- Sequential design can be inefficient.

---

# 5. Inception Family

## 5.1 Introduction

The Inception family was introduced through GoogLeNet.

Its main idea is to process information at multiple spatial scales within the same module.

Rather than using only one convolution operation, an Inception module applies multiple parallel operations.

## 5.2 Inception Module

A traditional Inception module uses parallel branches containing:

- 1 × 1 convolution.
- 3 × 3 convolution.
- 5 × 5 convolution.
- Pooling operation.

The outputs are concatenated along the channel dimension.

### Inception Module Architecture

```text
                  Input
                    |
       +------------+------------+
       |            |            |
       v            v            v
    1×1 Conv     3×3 Conv     5×5 Conv
       |            |            |
       |            |            |
       +------------+------------+
                    |
               Pooling Branch
                    |
                    v
             Concatenation
                    |
                    v
                  Output
```

In practice, 1 × 1 convolutions are also used as bottleneck layers to reduce channel dimensions before expensive convolutions.

## 5.3 Major Inception Models

| Model | Major Contribution |
|---|---|
| GoogLeNet | Introduced the Inception module |
| Inception-v2 | Improved computational efficiency |
| Inception-v3 | Improved factorization and regularization |
| Inception-v4 | Refined Inception architecture |
| Inception-ResNet | Combined Inception modules with residual connections |

## 5.4 Advantages

- Multi-scale feature extraction.
- Efficient use of convolution operations.
- Improved representational capability.
- Reduced computational cost through bottleneck convolutions.

## 5.5 Limitations

- More complicated architecture.
- Difficult to understand compared with sequential CNNs.
- Requires careful implementation of parallel branches.

---

# 6. Residual Network Family

## 6.1 Introduction

Residual Networks (ResNets) were introduced to address the degradation problem observed when training very deep neural networks.

As networks become deeper, optimization can become difficult. Residual learning makes it easier for information and gradients to propagate through the network.

## 6.2 Residual Learning

A traditional neural network learns a mapping:

```text
H(x)
```

A residual block instead learns:

```text
F(x) = H(x) - x
```

The final output becomes:

```text
y = F(x) + x
```

Here, `x` is added directly to the transformed feature representation through a shortcut connection.

### Residual Block Architecture

```text
          Input (x)
              |
       +------+----------------+
       |                       |
       v                       |
    Conv 3×3                   |
       |                       |
       v                       |
      BN                       |
       |                       |
       v                       |
      ReLU                     |
       |                       |
       v                       |
    Conv 3×3                   |
       |                       |
       v                       |
      BN                       |
       |                       |
       +----------+------------+
                  |
                  v
             Addition
                  |
                  v
                ReLU
                  |
                  v
                Output
```

When input and output dimensions differ, a projection shortcut can be used to match their dimensions.

## 6.3 Major ResNet Models

| Model | Depth |
|---|---:|
| ResNet-18 | 18 |
| ResNet-34 | 34 |
| ResNet-50 | 50 |
| ResNet-101 | 101 |
| ResNet-152 | 152 |

ResNet-18 and ResNet-34 primarily use Basic Blocks, while ResNet-50 and deeper standard ResNets use Bottleneck Blocks.

## 6.4 Advantages

- Supports deeper networks.
- Improves gradient propagation.
- Reduces degradation during optimization.
- Strong transfer learning performance.
- Widely used as an encoder backbone.

## 6.5 Limitations

- Deeper models require more computation.
- High memory requirements for some configurations.
- Standard ResNet architectures may be expensive for edge devices.

---

# 7. DenseNet Family

## 7.1 Introduction

DenseNet (Densely Connected Convolutional Network) introduced dense connectivity between layers.

In a traditional CNN, each layer generally receives information from the previous layer.

In DenseNet, each layer receives feature maps from all preceding layers within the same dense block.

## 7.2 Dense Connectivity

The output of a layer is concatenated with previous feature maps.

Mathematically:

```text
x_l = H_l([x_0, x_1, x_2, ..., x_(l-1)])
```

Where:

- `x_l` = output of the current layer.
- `H_l` = transformation performed by the current layer.
- `[ ]` = concatenation operation.
- Previous feature maps are reused by subsequent layers.

### Dense Block Architecture

```text
Input
  |
  +----------------------+
  |                      |
  v                      |
Conv Layer 1             |
  |                      |
  +----------+           |
             |           |
             v           |
        Concatenation    |
             |           |
             v           |
        Conv Layer 2     |
             |           |
             +-----------+
             |
             v
        Concatenation
             |
             v
        Conv Layer 3
             |
             v
           Output
```

DenseNet uses transition layers between dense blocks to reduce spatial dimensions and control feature-map growth.

## 7.3 Major DenseNet Models

| Model | Depth |
|---|---:|
| DenseNet-121 | 121 |
| DenseNet-169 | 169 |
| DenseNet-201 | 201 |
| DenseNet-264 | 264 |

## 7.4 Advantages

- Strong feature reuse.
- Improved information flow.
- Encourages efficient feature propagation.
- Can use fewer parameters than some comparable deep networks.

## 7.5 Limitations

- Feature concatenation increases memory consumption.
- Implementation can be memory intensive.
- Dense connectivity may increase memory traffic.

---

# 8. Mobile and Lightweight CNN Family

## 8.1 Introduction

Mobile and lightweight CNN architectures are designed to reduce computational requirements while maintaining useful prediction performance.

They are particularly important for:

- Smartphones.
- Embedded systems.
- IoT devices.
- Edge AI.
- Real-time computer vision.

The main objective is to reduce model parameters, FLOPs, memory usage, and inference latency.

## 8.2 Depthwise Separable Convolution

Depthwise separable convolution is a key technique used in MobileNet.

It separates standard convolution into two operations.

### Step 1: Depthwise Convolution

Each input channel is convolved independently.

### Step 2: Pointwise Convolution

A 1 × 1 convolution combines information across channels.

```text
Input Feature Maps
        |
        v
Depthwise Convolution
        |
        v
Pointwise Convolution
        |
        v
Output Feature Maps
```

This can significantly reduce computation compared with standard convolution.

## 8.3 Major Lightweight Architectures

| Architecture | Main Contribution |
|---|---|
| SqueezeNet | Fire modules and parameter reduction |
| MobileNetV1 | Depthwise separable convolution |
| MobileNetV2 | Inverted residual blocks and linear bottlenecks |
| MobileNetV3 | Hardware-aware architecture design |
| ShuffleNet | Channel shuffle and grouped convolutions |
| GhostNet | Ghost feature generation |
| MNASNet | Mobile hardware-aware neural architecture search |

## 8.4 MobileNetV2 Architecture

MobileNetV2 introduced the inverted residual block.

### Main Components

- Expansion layer.
- Depthwise convolution.
- Linear projection.
- Residual connection where dimensions allow.

```text
Input
  |
  v
1×1 Expansion Conv
  |
  v
Depthwise Conv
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

## 8.5 Advantages

- Low computational cost.
- Smaller model size.
- Suitable for mobile deployment.
- Lower inference requirements.

## 8.6 Limitations

- Some models sacrifice accuracy for efficiency.
- Performance depends on hardware and implementation.
- Lightweight models may have limited capacity for complex tasks.

---

# 9. EfficientNet Family

## 9.1 Introduction

EfficientNet introduced a systematic approach to scaling CNN architectures.

Traditional approaches often increase only one dimension:

- Network depth.
- Network width.
- Input resolution.

EfficientNet introduced compound scaling, which balances all three dimensions.

## 9.2 Compound Scaling

EfficientNet scales depth, width, and resolution together.

The general relationship can be expressed as:

```text
depth:       d = α^φ
width:       w = β^φ
resolution:  r = γ^φ
```

Where:

- `φ` = compound scaling coefficient.
- `α` = depth scaling factor.
- `β` = width scaling factor.
- `γ` = resolution scaling factor.

The scaling factors are selected under computational constraints.

### Compound Scaling Concept

```text
             Baseline CNN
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

## 9.3 Major EfficientNet Models

| Model | Description |
|---|---|
| EfficientNet-B0 | Baseline architecture |
| EfficientNet-B1 | Scaled version of B0 |
| EfficientNet-B2 | Further scaled configuration |
| EfficientNet-B3 | Larger configuration |
| EfficientNet-B4 | Higher-capacity model |
| EfficientNet-B5 | Deeper and wider configuration |
| EfficientNet-B6 | Larger model |
| EfficientNet-B7 | High-capacity configuration |

EfficientNetV2 later introduced training-aware architecture improvements and different scaling strategies.

## 9.4 Advantages

- Balanced model scaling.
- Strong accuracy-to-computation trade-off.
- Efficient feature extraction.
- Useful for classification and transfer learning.

## 9.5 Limitations

- Larger variants can require substantial memory.
- Scaling does not guarantee equal efficiency on every hardware platform.
- Training and deployment performance depend on input resolution and implementation.

---

# 10. ConvNeXt Family

## 10.1 Introduction

ConvNeXt is a modern pure CNN architecture introduced in 2022.

It revisited traditional CNN design by incorporating several architectural practices inspired by modern Vision Transformer systems.

Unlike Vision Transformers, ConvNeXt remains a convolution-based architecture.

## 10.2 Key Design Improvements

- Large 7 × 7 depthwise convolution.
- Inverted bottleneck structure.
- Layer Normalization.
- GELU activation.
- Reduced activation operations.
- Modernized downsampling design.
- Improved stage-wise architecture.

## 10.3 ConvNeXt Block

A simplified ConvNeXt block can be represented as:

```text
Input
  |
  v
7×7 Depthwise Convolution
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

The block uses a large depthwise convolution to capture spatial information and channel transformations to process feature representations.

## 10.4 Major ConvNeXt Variants

| Model | Description |
|---|---|
| ConvNeXt-Tiny | Small configuration |
| ConvNeXt-Small | Intermediate configuration |
| ConvNeXt-Base | Larger configuration |
| ConvNeXt-Large | High-capacity configuration |
| ConvNeXt-XLarge | Very large configuration |

## 10.5 Advantages

- Modern convolutional design.
- Strong image recognition performance.
- Combines convolutional inductive biases with modern training practices.
- Useful as a computer vision backbone.

## 10.6 Limitations

- Larger variants require significant computational resources.
- Not always suitable for low-power devices.
- Training can be expensive.

---

# 11. Architecture Comparison

The following table summarizes the major differences between CNN architecture families.

| Architecture Family | Main Idea | Connectivity | Key Strength | Main Limitation |
|---|---|---|---|---|
| Basic CNN | Sequential convolution and pooling | Sequential | Simple design | Limited depth and feature reuse |
| VGG | Stacked 3 × 3 convolutions | Sequential | Simple and deep | Large parameter count |
| Inception | Parallel multi-scale processing | Parallel branches | Multi-scale feature extraction | Complex structure |
| ResNet | Residual learning | Shortcut connections | Deep network optimization | Higher computation in deep variants |
| DenseNet | Dense feature reuse | Dense concatenation | Strong feature propagation | Memory intensive |
| MobileNet | Efficient convolution | Lightweight blocks | Mobile deployment | Capacity constraints |
| EfficientNet | Compound scaling | Scaled CNN blocks | Accuracy-efficiency balance | Scaling complexity |
| ConvNeXt | Modernized CNN design | Residual blocks | Strong modern CNN backbone | Larger variants can be expensive |

## 11.1 Conceptual Comparison

### Sequential Connectivity

Used by basic CNN and VGG.

```text
Layer 1 → Layer 2 → Layer 3 → Layer 4
```

### Parallel Connectivity

Used by Inception.

```text
             Input
          /    |    \
       Conv   Conv  Pool
          \    |    /
           Concatenate
```

### Residual Connectivity

Used by ResNet and ConvNeXt blocks.

```text
Input ───────────────┐
  |                  |
  v                  |
Convolution          |
  |                  |
  v                  |
Convolution          |
  |                  |
  +------------------+
          |
          v
        Output
```

### Dense Connectivity

Used by DenseNet.

```text
Layer 1 ─────────────┐
   |                |
   v                |
Layer 2 ────────────┤
   |                |
   v                |
Layer 3 ────────────┤
   |                |
   v                |
Layer 4 <───────────┘
```

---

# 12. How to Choose an Architecture

Architecture selection depends on the task, dataset, available hardware, and deployment requirements.

| Requirement | Suitable Architecture Families |
|---|---|
| Learning CNN fundamentals | LeNet, AlexNet |
| Simple and interpretable design | VGG |
| Multi-scale feature extraction | Inception |
| Deep feature extraction | ResNet |
| Feature reuse | DenseNet |
| Mobile deployment | MobileNet, ShuffleNet |
| Balanced accuracy and efficiency | EfficientNet |
| Modern CNN backbone | ConvNeXt |

These are general starting points rather than universal rankings. Actual performance should be measured on the target dataset and hardware.

---

# 13. Key Takeaways

1. Basic CNN architectures established the foundation of convolutional feature extraction.
2. VGG demonstrated the effectiveness of deeper networks with small convolution filters.
3. Inception introduced parallel multi-scale feature extraction.
4. ResNet made very deep CNNs easier to optimize through residual connections.
5. DenseNet improved feature reuse through dense connectivity.
6. Mobile architectures reduced computational requirements for edge deployment.
7. EfficientNet introduced balanced scaling of depth, width, and resolution.
8. ConvNeXt modernized convolutional architecture design using contemporary training and structural practices.

No single architecture is best for every computer vision task. The most appropriate architecture depends on accuracy requirements, computational resources, dataset characteristics, and deployment constraints.

---

# 14. Further Reading

Explore the original research papers:

- [[LeNet-5: Gradient-Based Learning Applied to Document Recognition](https://ieeexplore.ieee.org/document/726791)](https://ieeexplore.ieee.org/document/726791)
- [[ImageNet Classification with Deep Convolutional Neural Networks (AlexNet)](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks)](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks)
- [[Very Deep Convolutional Networks for Large-Scale Image Recognition (VGG)](https://arxiv.org/abs/1409.1556)](https://arxiv.org/abs/1409.1556)
- [[Going Deeper with Convolutions (GoogLeNet)](https://arxiv.org/abs/1409.4842)](https://arxiv.org/abs/1409.4842)
- [[Deep Residual Learning for Image Recognition (ResNet)](https://arxiv.org/abs/1512.03385)](https://arxiv.org/abs/1512.03385)
- [[Densely Connected Convolutional Networks (DenseNet)](https://arxiv.org/abs/1608.06993)](https://arxiv.org/abs/1608.06993)
- [[MobileNets: Efficient Convolutional Neural Networks for Mobile Vision Applications](https://arxiv.org/abs/1704.04861)](https://arxiv.org/abs/1704.04861)
- [[EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks](https://arxiv.org/abs/1905.11946)](https://arxiv.org/abs/1905.11946)
- [[A ConvNet for the 2020s (ConvNeXt)](https://arxiv.org/abs/2201.03545)](https://arxiv.org/abs/2201.03545)

---

# 15. Navigation

- [[Wiki Home](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture%E2%80%90Families/Home)](Home)
- [[CNN Fundamentals](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture%E2%80%90Families/CNN-Fundamentals)](CNN-Fundamentals)
- [[Classification Architectures](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture%E2%80%90Families/Classification-Architectures)](Classification-Architectures)
- [[Segmentation Architectures](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture%E2%80%90Families/Segmentation-Architectures)](Segmentation-Architectures)
- [[Object Detection](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture%E2%80%90Families/Object-Detection)](Object-Detection)
- [[Medical Image Analysis](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture%E2%80%90Families/Medical-Image-Analysis)](Medical-Image-Analysis)
- [[Training and Evaluation](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture%E2%80%90Families/Training-and-Evaluation)](Training-and-Evaluation)
- [[Glossary](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture%E2%80%90Families/Glossary)](Glossary)
- [[References](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture%E2%80%90Families/References)](References)

---

<div align="center">

**CNN Model Dictionary**

*Explore. Understand. Compare. Research.*

</div>