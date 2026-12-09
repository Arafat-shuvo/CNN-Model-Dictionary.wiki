<h1><span>CNN Segmentation Architectures</span></h1><h2><span>1. Introduction</span></h2><p><span>Image Segmentation is a fundamental task in Computer Vision. Unlike image classification, which assigns a single label to an entire image, segmentation assigns a class label to individual pixels.</span></p><p><span>The primary objective is to understand an image at the pixel level.</span></p><p><span>Segmentation is widely used in:</span></p><ul><li><p><span>Medical Image Analysis</span></p></li><li><p><span>Brain Tumor Segmentation</span></p></li><li><p><span>Lung and Organ Segmentation</span></p></li><li><p><span>Autonomous Driving</span></p></li><li><p><span>Satellite Image Analysis</span></p></li><li><p><span>Industrial Inspection</span></p></li><li><p><span>Object Boundary Detection</span></p></li><li><p><span>Agricultural Image Analysis</span></p></li></ul><p><span>CNN-based segmentation architectures learn spatial and semantic features to generate pixel-level predictions.</span></p><div><hr></div><h1><span>2. What Is Image Segmentation?</span></h1><p><span>Image segmentation divides an image into meaningful regions by assigning labels to pixels.</span></p><p><span>For example, in brain MRI segmentation, a model may identify:</span></p><ul><li><p><span>Background</span></p></li><li><p><span>Whole Tumor (WT)</span></p></li><li><p><span>Tumor Core (TC)</span></p></li><li><p><span>Enhancing Tumor (ET)</span></p></li></ul><h3><span>General Segmentation Pipeline</span></h3><pre><code><span>Input Image
     |
     v
Preprocessing
     |
     v
Encoder
     |
     v
Feature Extraction
     |
     v
Decoder
     |
     v
Upsampling
     |
     v
Segmentation Head
     |
     v
Pixel-wise Prediction
     |
     v
Segmentation Mask</span></code></pre><h3><span>Mathematical Representation</span></h3><p><span>Let an input image be:</span></p><p><code><span>X ∈ R^(H × W × C)</span></code></p><p><span>The segmentation model predicts:</span></p><p><code><span>Ŷ = f(X; θ)</span></code></p><p><span>Where:</span></p><ul><li><p><span>X = Input image</span></p></li><li><p><span>θ = Model parameters</span></p></li><li><p><span>Ŷ = Predicted segmentation map</span></p></li></ul><p><span>For each pixel, the model predicts a class probability.</span></p><p><span>For a multi-class segmentation problem:</span></p><p><code><span>P(y_i = c | X) = Softmax(z_i)_c</span></code></p><p><span>Where:</span></p><ul><li><p><code><span>i</span></code><span> represents a pixel.</span></p></li><li><p><code><span>c</span></code><span> represents a class.</span></p></li><li><p><code><span>z_i</span></code><span> represents the pixel-wise logits.</span></p></li></ul><p><span>The predicted class is:</span></p><p><code><span>ŷ_i = argmax_c P(y_i = c | X)</span></code></p><div><hr></div><h1><span>3. Types of Image Segmentation</span></h1><h2><span>3.1 Semantic Segmentation</span></h2><p><span>Semantic segmentation assigns a class label to every pixel.</span></p><p><span>All objects belonging to the same category receive the same class label.</span></p><p><span>Example:</span></p><ul><li><p><span>All cars receive the label Car.</span></p></li><li><p><span>All roads receive the label Road.</span></p></li><li><p><span>All buildings receive the label Building.</span></p></li></ul><h3><span>Example</span></h3><pre><code><span>Input Image
     |
     v
Semantic Segmentation
     |
     v
Road | Car | Building | Sky</span></code></pre><h2><span>3.2 Instance Segmentation</span></h2><p><span>Instance segmentation identifies individual object instances.</span></p><p><span>For example, two cars belonging to the same class receive different instance identities.</span></p><h2><span>3.3 Panoptic Segmentation</span></h2><p><span>Panoptic segmentation combines semantic and instance segmentation.</span></p><p><span>It provides both:</span></p><ul><li><p><span>Semantic class information.</span></p></li><li><p><span>Individual object identity.</span></p></li></ul><div><hr></div><h1><span>4. Fully Convolutional Network (FCN)</span></h1><h2><span>4.1 Introduction</span></h2><p><span>Fully Convolutional Networks (FCNs) were introduced for semantic segmentation.</span></p><p><span>Traditional classification networks use fully connected layers that produce fixed-size classification outputs.</span></p><p><span>FCNs replace fully connected layers with convolutional operations to generate spatial prediction maps.</span></p><h2><span>4.2 FCN Architecture</span></h2><pre><code><span>Input Image
     |
     v
Convolutional Backbone
     |
     v
Feature Extraction
     |
     v
1×1 Convolution
     |
     v
Upsampling
     |
     v
Pixel-wise Prediction
     |
     v
Segmentation Mask</span></code></pre><h2><span>4.3 FCN Variants</span></h2>
Model | Main Idea
-- | --
FCN-32s | Directly upsamples coarse feature maps
FCN-16s | Combines deeper features with an intermediate pooling layer
FCN-8s | Combines multiple feature levels for finer predictions

<p><span>These are starting points rather than universal performance rankings. The best model should be selected through controlled experiments on the target dataset.</span></p><div><hr></div><h1><span>17. Key Takeaways</span></h1><ol start="1"><li><p><span>FCN established a fully convolutional framework for semantic segmentation.</span></p></li><li><p><span>U-Net introduced an effective encoder-decoder design with skip connections.</span></p></li><li><p><span>U-Net++ improved skip pathways through nested feature aggregation.</span></p></li><li><p><span>Attention U-Net introduced attention-based feature selection.</span></p></li><li><p><span>ResUNet combined residual learning with segmentation.</span></p></li><li><p><span>SegNet used pooling indices for decoder upsampling.</span></p></li><li><p><span>DeepLab introduced atrous convolution and multi-scale contextual processing.</span></p></li><li><p><span>FPN combined features across multiple resolutions.</span></p></li><li><p><span>PSPNet introduced pyramid pooling for global contextual understanding.</span></p></li><li><p><span>Transformer-based segmentation models expanded the design space beyond traditional CNNs.</span></p></li></ol><p><span>No single segmentation architecture is optimal for every problem. Model selection depends on image resolution, dataset size, class imbalance, annotation quality, available hardware, and evaluation requirements.</span></p><div><hr></div><h1><span>18. Research Papers</span></h1><ol start="1"><li><p><a href="https://arxiv.org/abs/1411.4038"><span>Fully Convolutional Networks for Semantic Segmentation</span></a></p></li><li><p><a href="https://arxiv.org/abs/1505.04597"><span>U-Net: Convolutional Networks for Biomedical Image Segmentation</span></a></p></li><li><p><a href="https://arxiv.org/abs/1807.10165"><span>UNet++: A Nested U-Net Architecture for Medical Image Segmentation</span></a></p></li><li><p><a href="https://arxiv.org/abs/1804.03999"><span>Attention U-Net: Learning Where to Look for the Pancreas</span></a></p></li><li><p><a href="https://arxiv.org/abs/1511.00561"><span>SegNet: A Deep Convolutional Encoder-Decoder Architecture for Image Segmentation</span></a></p></li><li><p><a href="https://arxiv.org/abs/1706.05587"><span>Rethinking Atrous Convolution for Semantic Image Segmentation</span></a></p></li><li><p><a href="https://arxiv.org/abs/1802.02611"><span>Encoder-Decoder with Atrous Separable Convolution for Semantic Image Segmentation</span></a></p></li><li><p><a href="https://arxiv.org/abs/1612.03144"><span>Feature Pyramid Networks for Object Detection</span></a></p></li><li><p><a href="https://arxiv.org/abs/1612.01105"><span>Pyramid Scene Parsing Network</span></a></p></li><li><p><a href="https://arxiv.org/abs/2103.10504"><span>UNETR: Transformers for 3D Medical Image Segmentation</span></a></p></li></ol><div><hr></div><h1><span>19. Navigation</span></h1><ul><li><p><a href="Home"><span>Wiki Home</span></a></p></li><li><p><a href="CNN-Fundamentals"><span>CNN Fundamentals</span></a></p></li><li><p><a href="Architecture-Families"><span>Architecture Families</span></a></p></li><li><p><a href="Classification-Architectures"><span>Classification Architectures</span></a></p></li><li><p><a href="Object-Detection"><span>Object Detection</span></a></p></li><li><p><a href="Medical-Image-Analysis"><span>Medical Image Analysis</span></a></p></li><li><p><a href="Training-and-Evaluation"><span>Training and Evaluation</span></a></p></li><li><p><a href="Glossary"><span>Glossary</span></a></p></li><li><p><a href="References"><span>References</span></a></p></li></ul><div><hr></div><p><span>&lt;div align="center"&gt;</span></p><p><strong><span>CNN Model Dictionary</span></strong></p><p><em><span>Explore. Understand. Compare. Research.</span></em></p><p><span>&lt;/div&gt;</span></p># CNN Segmentation Architectures

## 1. Introduction

Image Segmentation is a fundamental task in Computer Vision. Unlike image classification, which assigns a single label to an entire image, segmentation assigns a class label to individual pixels.

The primary objective is to understand an image at the pixel level.

Segmentation is widely used in:

- Medical Image Analysis
- Brain Tumor Segmentation
- Lung and Organ Segmentation
- Autonomous Driving
- Satellite Image Analysis
- Industrial Inspection
- Object Boundary Detection
- Agricultural Image Analysis

CNN-based segmentation architectures learn spatial and semantic features to generate pixel-level predictions.

---

# 2. What Is Image Segmentation?

Image segmentation divides an image into meaningful regions by assigning labels to pixels.

For example, in brain MRI segmentation, a model may identify:

- Background
- Whole Tumor (WT)
- Tumor Core (TC)
- Enhancing Tumor (ET)

### General Segmentation Pipeline

```text
Input Image
     |
     v
Preprocessing
     |
     v
Encoder
     |
     v
Feature Extraction
     |
     v
Decoder
     |
     v
Upsampling
     |
     v
Segmentation Head
     |
     v
Pixel-wise Prediction
     |
     v
Segmentation Mask
```

### Mathematical Representation

Let an input image be:

`X ∈ R^(H × W × C)`

The segmentation model predicts:

`Ŷ = f(X; θ)`

Where:

- X = Input image
- θ = Model parameters
- Ŷ = Predicted segmentation map

For each pixel, the model predicts a class probability.

For a multi-class segmentation problem:

`P(y_i = c | X) = Softmax(z_i)_c`

Where:

- `i` represents a pixel.
- `c` represents a class.
- `z_i` represents the pixel-wise logits.

The predicted class is:

`ŷ_i = argmax_c P(y_i = c | X)`

---

# 3. Types of Image Segmentation

## 3.1 Semantic Segmentation

Semantic segmentation assigns a class label to every pixel.

All objects belonging to the same category receive the same class label.

Example:

- All cars receive the label Car.
- All roads receive the label Road.
- All buildings receive the label Building.

### Example

```text
Input Image
     |
     v
Semantic Segmentation
     |
     v
Road | Car | Building | Sky
```

## 3.2 Instance Segmentation

Instance segmentation identifies individual object instances.

For example, two cars belonging to the same class receive different instance identities.

## 3.3 Panoptic Segmentation

Panoptic segmentation combines semantic and instance segmentation.

It provides both:

- Semantic class information.
- Individual object identity.

---

# 4. Fully Convolutional Network (FCN)

## 4.1 Introduction

Fully Convolutional Networks (FCNs) were introduced for semantic segmentation.

Traditional classification networks use fully connected layers that produce fixed-size classification outputs.

FCNs replace fully connected layers with convolutional operations to generate spatial prediction maps.

## 4.2 FCN Architecture

```text
Input Image
     |
     v
Convolutional Backbone
     |
     v
Feature Extraction
     |
     v
1×1 Convolution
     |
     v
Upsampling
     |
     v
Pixel-wise Prediction
     |
     v
Segmentation Mask
```

## 4.3 FCN Variants

| Model | Main Idea |
|---|---|
| FCN-32s | Directly upsamples coarse feature maps |
| FCN-16s | Combines deeper features with an intermediate pooling layer |
| FCN-8s | Combines multiple feature levels for finer predictions |

### FCN-8s Concept

```text
Input
  |
  v
CNN Backbone
  |
  +----------+-----------+
  |          |           |
  v          v           v
Pool3       Pool4       Deep Features
  |          |           |
  +----------+-----------+
             |
             v
       Feature Fusion
             |
             v
          Upsampling
             |
             v
      Segmentation Mask
```

## 4.4 Advantages

- Introduced an end-to-end segmentation framework.
- Supports variable input image dimensions.
- Uses convolutional feature extraction.
- Established the foundation for later segmentation networks.

## 4.5 Limitations

- Coarse feature maps can reduce boundary precision.
- Upsampling may lose fine spatial details.
- Limited multi-scale contextual modeling in the original design.

---

# 5. U-Net Architecture

## 5.1 Introduction

U-Net is one of the most influential CNN architectures for biomedical image segmentation.

It was introduced by Olaf Ronneberger and colleagues in 2015.

U-Net uses an encoder-decoder architecture with skip connections between corresponding encoder and decoder stages.

It is particularly useful when training data is limited.

## 5.2 U-Net Architecture

U-Net has two main components:

### Encoder

The encoder extracts increasingly abstract image features while reducing spatial dimensions.

### Decoder

The decoder reconstructs spatial resolution to produce pixel-level predictions.

### Overall Architecture

```text
                 Input Image
                      |
          +-----------+-----------+
          |                       |
          v                       |
      Encoder                     |
          |                       |
      Conv Block                  |
          |                       |
      Max Pooling                 |
          |                       |
      Conv Block                  |
          |                       |
      Max Pooling                 |
          |                       |
      Bottleneck                  |
          |                       |
          v                       |
      Decoder                     |
          |                       |
      Upsampling                  |
          |                       |
      Skip Connection <-----------+
          |
      Conv Block
          |
      Upsampling
          |
      Skip Connection
          |
      Conv Block
          |
          v
    1×1 Convolution
          |
          v
    Segmentation Mask
```

## 5.3 Core Components

| Component | Function |
|---|---|
| Convolution | Extracts features |
| ReLU | Introduces non-linearity |
| Max Pooling | Reduces spatial dimensions |
| Bottleneck | Learns high-level features |
| Upsampling | Restores spatial resolution |
| Skip Connection | Preserves fine spatial information |
| 1×1 Convolution | Produces class predictions |

## 5.4 Skip Connections

Skip connections transfer encoder features directly to the corresponding decoder stage.

This helps preserve spatial details that may be lost during downsampling.

```text
Encoder Feature
      |
      +--------------------+
                           |
                           v
Decoder Feature ------> Concatenation
                           |
                           v
                       Conv Block
                           |
                           v
                        Output
```

## 5.5 Advantages

- Effective for biomedical image segmentation.
- Preserves spatial information.
- Works with relatively small datasets.
- Supports binary and multi-class segmentation.
- Easy to customize.

## 5.6 Limitations

- Can be computationally expensive at high image resolutions.
- Standard U-Net may have limited global contextual understanding.
- Performance depends on encoder capacity and training strategy.

---

# 6. U-Net Variants

## 6.1 U-Net++

### Introduction

U-Net++ introduces nested and dense skip pathways to reduce the semantic gap between encoder and decoder feature maps.

Instead of directly connecting encoder and decoder layers, it uses intermediate convolution blocks.

### Architecture Concept

```text
Encoder Features
       |
       v
Nested Skip Pathways
       |
       v
Dense Feature Aggregation
       |
       v
Decoder
       |
       v
Segmentation Output
```

### Main Characteristics

- Nested skip connections.
- Dense convolution pathways.
- Deep supervision in common configurations.
- Improved multi-level feature fusion.

### Advantages

- More flexible feature aggregation.
- Helps bridge semantic differences between encoder and decoder features.
- Useful for complex medical image segmentation.

### Limitations

- More parameters and computation than standard U-Net in many configurations.
- More complex implementation.

## 6.2 Attention U-Net

Attention U-Net introduces Attention Gates to emphasize relevant spatial features.

### Attention Gate Concept

```text
Encoder Feature
       |
       v
Attention Gate <----- Decoder Signal
       |
       v
Attended Feature
       |
       v
Decoder
```

### Main Characteristics

- Attention Gates.
- Suppression of irrelevant feature regions.
- Adaptive feature selection.
- Useful for small or difficult target structures.

### Advantages

- Focuses on relevant image regions.
- Can improve localization.
- Useful in medical image analysis.

### Limitations

- Additional computational operations.
- Performance gains depend on the dataset and task.

## 6.3 ResUNet

ResUNet combines U-Net with residual learning.

### Architecture Concept

```text
Input
  |
  v
Residual Encoder
  |
  v
Bottleneck
  |
  v
Residual Decoder
  |
  v
Segmentation Output
```

### Main Characteristics

- Residual blocks.
- Encoder-decoder structure.
- Skip connections.
- Improved gradient propagation.

### Advantages

- Supports deeper feature extraction.
- Combines spatial feature preservation with residual learning.
- Useful for complex segmentation tasks.

### Limitations

- Increased model complexity.
- Requires careful dimension matching.

## 6.4 ResUNet++

ResUNet++ combines residual blocks with additional feature-processing mechanisms.

Depending on the implementation, it may include:

- Residual blocks.
- Squeeze-and-Excitation blocks.
- Atrous Spatial Pyramid Pooling.
- Attention-based feature processing.

The exact architecture varies across published implementations, so the model definition should always be specified when reporting results.

## 6.5 MultiResUNet

MultiResUNet introduces multi-resolution convolutional blocks.

Its objective is to capture image features at different spatial scales.

### Main Components

- MultiRes blocks.
- Res paths.
- Encoder-decoder structure.
- Multi-scale feature extraction.

### Advantages

- Captures different feature scales.
- Useful for objects with varying sizes.
- Combines residual pathways with U-Net-style skip connections.

## 6.6 UNet 3+

UNet 3+ introduces full-scale skip connections.

Instead of using only corresponding encoder-decoder features, it combines features from multiple scales.

### Main Characteristics

- Full-scale feature aggregation.
- Multi-scale skip connections.
- Deep supervision in common configurations.
- Improved feature fusion.

---

# 7. SegNet Architecture

## 7.1 Introduction

SegNet is an encoder-decoder architecture designed for semantic segmentation.

A key feature is the use of max-pooling indices from the encoder to guide decoder upsampling.

## 7.2 Architecture

```text
Input Image
     |
     v
VGG-based Encoder
     |
     v
Max Pooling Indices
     |
     v
Decoder
     |
     v
Unpooling
     |
     v
Convolution
     |
     v
Pixel-wise Classification
```

## 7.3 Main Characteristics

- Encoder-decoder structure.
- Uses pooling indices.
- Non-learnable upsampling through unpooling.
- Designed for efficient semantic segmentation.

## 7.4 Advantages

- Uses pooling indices to recover spatial structure.
- Avoids storing all encoder feature maps for skip concatenation.
- Suitable for scene understanding.

## 7.5 Limitations

- May produce less detailed boundaries than architectures with richer feature fusion.
- Depends on the quality of encoder features.

---

# 8. DeepLab Family

## 8.1 Introduction

DeepLab architectures are designed for semantic segmentation with improved contextual understanding and boundary localization.

They use atrous (dilated) convolution to enlarge the receptive field without necessarily reducing feature-map resolution.

## 8.2 Atrous Convolution

Atrous convolution introduces gaps between filter elements.

This allows the network to capture a wider context without increasing the number of filter parameters.

### Concept

```text
Standard 3×3 Convolution

X X X
X X X
X X X


Dilated 3×3 Convolution

X . X . X
. . . . .
X . X . X
. . . . .
X . X . X
```

Here, `.` represents positions skipped by the dilated filter.

## 8.3 DeepLabV1

Introduced atrous convolution for dense prediction tasks.

## 8.4 DeepLabV2

Introduced Atrous Spatial Pyramid Pooling (ASPP) for multi-scale contextual feature extraction.

### ASPP

```text
                Input Features
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
   1×1 Conv       3×3 Atrous     3×3 Atrous
                    Conv           Conv
       |              |              |
       +--------------+--------------+
                      |
                 Additional
                 Atrous Branches
                      |
                      v
                 Concatenation
                      |
                      v
                    Output
```

## 8.5 DeepLabV3

Improved ASPP and contextual feature aggregation.

## 8.6 DeepLabV3+

DeepLabV3+ adds a decoder module to refine object boundaries.

### Architecture

```text
Input Image
     |
     v
CNN Encoder
     |
     v
ASPP Module
     |
     v
Decoder
     |
     +------ Low-level Features
     |
     v
Feature Fusion
     |
     v
Upsampling
     |
     v
Segmentation Mask
```

### Advantages

- Strong multi-scale context extraction.
- Effective semantic segmentation.
- Improved boundary refinement in DeepLabV3+.

### Limitations

- Atrous operations can be computationally expensive.
- High-resolution feature maps require substantial memory.

---

# 9. Feature Pyramid Network (FPN)

## 9.1 Introduction

Feature Pyramid Network (FPN) combines low-level and high-level feature maps to create multi-scale feature representations.

It is widely used in object detection and segmentation-related architectures.

## 9.2 Architecture

```text
              Backbone
                  |
        +---------+---------+
        |         |         |
        v         v         v
        C2        C3        C4        C5
        |         |         |         |
        +---------+---------+---------+
                  |
            Top-down Path
                  |
            Lateral Connections
                  |
                  v
             Feature Pyramid
                  |
                  v
             Multi-scale Output
```

## 9.3 Main Components

- Bottom-up backbone.
- Top-down pathway.
- Lateral connections.
- Multi-scale feature fusion.

## 9.4 Advantages

- Combines semantic and spatial information.
- Supports multi-scale prediction.
- Useful for small and large object representations.

## 9.5 Limitations

- Additional feature fusion operations.
- Performance depends on the backbone and prediction head.

---

# 10. Pyramid Scene Parsing Network (PSPNet)

## 10.1 Introduction

PSPNet introduces Pyramid Pooling to capture global and local contextual information.

It is designed for semantic segmentation, particularly in complex scenes.

## 10.2 Pyramid Pooling Module

The Pyramid Pooling Module aggregates features at multiple spatial scales.

```text
Input Feature Map
       |
       v
+------+------+------+------+
|      |      |      |      |
v      v      v      v      v
1×1   2×2    3×3    6×6   Global
Pool  Pool   Pool   Pool  Pool
|      |      |      |      |
+------+------+------+------+
              |
              v
          Upsampling
              |
              v
         Concatenation
              |
              v
            Output
```

## 10.3 Advantages

- Captures global contextual information.
- Combines multiple spatial scales.
- Useful for complex scene segmentation.

## 10.4 Limitations

- Pooling branches add computation.
- Global pooling may reduce fine spatial details.

---

# 11. Transformer-Based Segmentation Models

Although this dictionary focuses on CNN architectures, modern segmentation also includes hybrid and Transformer-based approaches.

Important examples include:

| Model | Main Idea |
|---|---|
| TransUNet | Combines CNN feature extraction with Transformer-based context modeling |
| UNETR | Uses Transformer encoder features for volumetric medical segmentation |
| Swin-Unet | Uses hierarchical Swin Transformer blocks |
| SegFormer | Uses a hierarchical Transformer encoder and lightweight decoder |

These models are useful comparison points when studying the evolution from traditional CNN segmentation toward attention-based architectures.

---

# 12. Segmentation Architecture Comparison

| Architecture | Main Innovation | Feature Fusion | Main Strength | Main Limitation |
|---|---|---|---|---|
| FCN | Fully convolutional prediction | Skip fusion in variants | Foundation of modern segmentation | Coarse boundaries in early versions |
| U-Net | Encoder-decoder with skip connections | Corresponding skip connections | Biomedical segmentation | Limited global context in basic form |
| U-Net++ | Nested skip pathways | Dense nested fusion | Multi-level feature aggregation | More complex |
| Attention U-Net | Attention Gates | Attention-based skip fusion | Focuses on relevant regions | Additional computation |
| ResUNet | Residual learning | Residual and skip connections | Deep feature extraction | Higher complexity |
| MultiResUNet | Multi-resolution blocks | Multi-scale fusion | Varying object sizes | Complex blocks |
| UNet 3+ | Full-scale skip connections | Full-scale aggregation | Multi-scale representation | Memory requirements |
| SegNet | Pooling indices | Index-guided unpooling | Efficient decoder design | Boundary refinement limitations |
| DeepLabV3+ | Atrous convolution and ASPP | Encoder-decoder fusion | Context and boundary refinement | Computational cost |
| FPN | Feature pyramid | Top-down lateral fusion | Multi-scale features | Additional fusion layers |
| PSPNet | Pyramid Pooling | Global contextual fusion | Scene-level context | Spatial detail trade-offs |

---

# 13. Loss Functions for Segmentation

Loss functions measure the difference between predicted segmentation maps and ground-truth masks.

## 13.1 Cross-Entropy Loss

Commonly used for multi-class segmentation.

`L_CE = -Σ y_i log(p_i)`

Where:

- `y_i` = Ground-truth class indicator.
- `p_i` = Predicted class probability.

## 13.2 Binary Cross-Entropy

Used for binary segmentation.

`L_BCE = -[y log(p) + (1-y) log(1-p)]`

## 13.3 Dice Loss

Dice loss measures overlap between prediction and ground truth.

`Dice = (2|P ∩ G| + ε) / (|P| + |G| + ε)`

`L_Dice = 1 - Dice`

Where:

- P = Predicted mask.
- G = Ground-truth mask.
- ε = Small smoothing constant.

## 13.4 IoU Loss

Intersection over Union measures the overlap between two masks.

`IoU = |P ∩ G| / |P ∪ G|`

`L_IoU = 1 - IoU`

## 13.5 Focal Loss

Focal Loss gives more importance to difficult examples and can help address class imbalance.

## 13.6 Combined Loss

A common strategy is to combine Dice and Cross-Entropy losses.

`L_Total = λ × L_Dice + (1-λ) × L_CE`

Here, λ controls the contribution of each loss.

The appropriate loss depends on the segmentation task, class distribution, and training setup.

---

# 14. Evaluation Metrics for Segmentation

| Metric | Purpose |
|---|---|
| Dice Similarity Coefficient | Measures overlap |
| Intersection over Union | Measures region overlap |
| Precision | Measures positive prediction correctness |
| Recall / Sensitivity | Measures detection of actual positive pixels |
| Specificity | Measures correct negative predictions |
| Pixel Accuracy | Measures overall pixel-level correctness |
| Hausdorff Distance | Measures boundary discrepancy |
| Average Symmetric Surface Distance | Measures average boundary distance |

### Dice Score

`Dice = 2TP / (2TP + FP + FN)`

### IoU

`IoU = TP / (TP + FP + FN)`

For segmentation experiments, class-wise metrics and mean metrics should both be reported.

In medical imaging, boundary-based metrics can be important because a high overlap score does not always indicate accurate anatomical boundaries.

---

# 15. Medical Image Segmentation Applications

CNN segmentation architectures are widely used in medical imaging.

### Brain Tumor Segmentation

Common MRI modalities:

- T1
- T1ce
- T2
- FLAIR

Common tumor regions:

- Whole Tumor (WT)
- Tumor Core (TC)
- Enhancing Tumor (ET)

### Other Applications

- Liver segmentation from CT.
- Lung segmentation from X-ray and CT.
- Retinal vessel segmentation.
- Kidney segmentation.
- Skin lesion segmentation.
- Cardiac structure segmentation.

### Typical Medical Segmentation Pipeline

```text
Medical Image
      |
      v
Preprocessing
      |
      v
Image Normalization
      |
      v
CNN Segmentation Model
      |
      v
Predicted Mask
      |
      v
Post-processing
      |
      v
Quantitative Evaluation
```

---

# 16. How to Choose a Segmentation Architecture

| Requirement | Suggested Starting Architecture |
|---|---|
| Learning segmentation fundamentals | FCN |
| Biomedical image segmentation | U-Net |
| Nested feature aggregation | U-Net++ |
| Attention-based localization | Attention U-Net |
| Deep residual segmentation | ResUNet |
| Multi-scale feature extraction | MultiResUNet |
| Full-scale feature fusion | UNet 3+ |
| Efficient encoder-decoder design | SegNet |
| Strong contextual segmentation | DeepLabV3+ |
| Multi-scale feature pyramid | FPN |
| Global scene context | PSPNet |

These are starting points rather than universal performance rankings. The best model should be selected through controlled experiments on the target dataset.

---

# 17. Key Takeaways

1. FCN established a fully convolutional framework for semantic segmentation.
2. U-Net introduced an effective encoder-decoder design with skip connections.
3. U-Net++ improved skip pathways through nested feature aggregation.
4. Attention U-Net introduced attention-based feature selection.
5. ResUNet combined residual learning with segmentation.
6. SegNet used pooling indices for decoder upsampling.
7. DeepLab introduced atrous convolution and multi-scale contextual processing.
8. FPN combined features across multiple resolutions.
9. PSPNet introduced pyramid pooling for global contextual understanding.
10. Transformer-based segmentation models expanded the design space beyond traditional CNNs.

No single segmentation architecture is optimal for every problem. Model selection depends on image resolution, dataset size, class imbalance, annotation quality, available hardware, and evaluation requirements.

---

# 18. Research Papers

1. [[Fully Convolutional Networks for Semantic Segmentation](https://arxiv.org/abs/1411.4038)](https://arxiv.org/abs/1411.4038)
2. [[U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)](https://arxiv.org/abs/1505.04597)
3. [[UNet++: A Nested U-Net Architecture for Medical Image Segmentation](https://arxiv.org/abs/1807.10165)](https://arxiv.org/abs/1807.10165)
4. [[Attention U-Net: Learning Where to Look for the Pancreas](https://arxiv.org/abs/1804.03999)](https://arxiv.org/abs/1804.03999)
5. [[SegNet: A Deep Convolutional Encoder-Decoder Architecture for Image Segmentation](https://arxiv.org/abs/1511.00561)](https://arxiv.org/abs/1511.00561)
6. [[Rethinking Atrous Convolution for Semantic Image Segmentation](https://arxiv.org/abs/1706.05587)](https://arxiv.org/abs/1706.05587)
7. [[Encoder-Decoder with Atrous Separable Convolution for Semantic Image Segmentation](https://arxiv.org/abs/1802.02611)](https://arxiv.org/abs/1802.02611)
8. [[Feature Pyramid Networks for Object Detection](https://arxiv.org/abs/1612.03144)](https://arxiv.org/abs/1612.03144)
9. [[Pyramid Scene Parsing Network](https://arxiv.org/abs/1612.01105)](https://arxiv.org/abs/1612.01105)
10. [[UNETR: Transformers for 3D Medical Image Segmentation](https://arxiv.org/abs/2103.10504)](https://arxiv.org/abs/2103.10504)

---

# 19. Navigation

- [[Wiki Home](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Home)](Home)
- [[CNN Fundamentals](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/CNN-Fundamentals)](CNN-Fundamentals)
- [[Architecture Families](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Architecture-Families)](Architecture-Families)
- [[Classification Architectures](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Classification-Architectures)](Classification-Architectures)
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