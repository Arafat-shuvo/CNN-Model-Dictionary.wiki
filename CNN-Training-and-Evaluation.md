<h1><span>CNN Training and Evaluation</span></h1><p><span>Training and Evaluation are essential stages in developing reliable Convolutional Neural Networks (CNNs).</span></p><p><span>A well-designed architecture does not automatically guarantee good performance. Model performance also depends on data quality, preprocessing, loss functions, optimizers, learning rates, regularization, hyperparameter selection, and evaluation methodology.</span></p><p><span>This page explores the complete CNN training workflow, optimization algorithms, evaluation metrics, and best practices for reproducible deep learning experiments.</span></p><div><hr></div><h2><span>1. CNN Training Pipeline</span></h2><p><span>A typical CNN training workflow consists of several stages.</span></p><pre><code><span>Dataset Collection
       |
       v
Data Exploration
       |
       v
Preprocessing
       |
       v
Train / Validation / Test Split
       |
       v
Model Architecture Selection
       |
       v
Weight Initialization
       |
       v
Forward Propagation
       |
       v
Loss Calculation
       |
       v
Backpropagation
       |
       v
Optimizer Update
       |
       v
Validation
       |
       v
Hyperparameter Tuning
       |
       v
Final Testing
       |
       v
Model Deployment</span></code></pre><h3><span>Main Training Components</span></h3>
Component | Purpose
-- | --
Dataset | Provides training examples
Model | Learns patterns from data
Loss Function | Measures prediction error
Optimizer | Updates model parameters
Learning Rate | Controls update magnitude
Batch Size | Controls samples per training step
Epoch | One complete pass through training data
Validation | Monitors generalization during training
Test Set | Evaluates final model performance

<p><strong><span>Back to Home:</span></strong><span> </span><a href="Home"><span>CNN Model Dictionary</span></a></p># CNN Training and Evaluation

Training and Evaluation are essential stages in developing reliable Convolutional Neural Networks (CNNs).

A well-designed architecture does not automatically guarantee good performance. Model performance also depends on data quality, preprocessing, loss functions, optimizers, learning rates, regularization, hyperparameter selection, and evaluation methodology.

This page explores the complete CNN training workflow, optimization algorithms, evaluation metrics, and best practices for reproducible deep learning experiments.

---

## 1. CNN Training Pipeline

A typical CNN training workflow consists of several stages.

```text
Dataset Collection
       |
       v
Data Exploration
       |
       v
Preprocessing
       |
       v
Train / Validation / Test Split
       |
       v
Model Architecture Selection
       |
       v
Weight Initialization
       |
       v
Forward Propagation
       |
       v
Loss Calculation
       |
       v
Backpropagation
       |
       v
Optimizer Update
       |
       v
Validation
       |
       v
Hyperparameter Tuning
       |
       v
Final Testing
       |
       v
Model Deployment
```

### Main Training Components

| Component | Purpose |
|---|---|
| Dataset | Provides training examples |
| Model | Learns patterns from data |
| Loss Function | Measures prediction error |
| Optimizer | Updates model parameters |
| Learning Rate | Controls update magnitude |
| Batch Size | Controls samples per training step |
| Epoch | One complete pass through training data |
| Validation | Monitors generalization during training |
| Test Set | Evaluates final model performance |

---

## 2. Dataset Preparation

Dataset quality significantly affects model performance.

### 2.1 Dataset Splitting

A dataset is commonly divided into three subsets.

| Dataset | Purpose | Example Percentage |
|---|---|---:|
| Training | Model learning | 70% |
| Validation | Model selection and tuning | 15% |
| Testing | Final evaluation | 15% |

These percentages are illustrative. The appropriate split depends on dataset size and experimental design.

### 2.2 Data Leakage

Data leakage occurs when information from the validation or test set influences model training or model selection improperly.

Common examples:

- Using test data for hyperparameter tuning.
- Normalizing data using statistics from all splits.
- Placing nearly identical images in different splits.
- Splitting medical image slices from the same patient across training and testing.

**Best Practice:** Split data at the patient or subject level when multiple samples come from the same individual.

### 2.3 Data Preprocessing

Common preprocessing operations:

- Resizing.
- Normalization.
- Noise reduction.
- Image cropping.
- Channel conversion.
- Data type conversion.

### 2.4 Data Augmentation

Data augmentation generates modified training samples.

Common techniques:

| Technique | Purpose |
|---|---|
| Horizontal Flip | Changes orientation |
| Vertical Flip | Changes orientation |
| Rotation | Improves rotational robustness |
| Random Crop | Improves spatial variation |
| Scaling | Changes object size |
| Gaussian Noise | Improves noise robustness |
| Color Jitter | Changes image appearance |
| Elastic Deformation | Models local spatial variation |

Augmentation must preserve the semantic meaning of the training sample.

For medical images, transformations should also preserve anatomical validity.

---

## 3. Forward Propagation

Forward propagation passes input data through the network to generate predictions.

For a CNN:

```text
Input Image
     |
     v
Convolution
     |
     v
Activation
     |
     v
Pooling
     |
     v
Feature Extraction
     |
     v
Fully Connected / Prediction Head
     |
     v
Output
```

The network learns parameters such as:

- Convolution kernels.
- Bias values.
- Fully connected layer weights.
- Normalization parameters.

The output depends on the architecture and the task.

---

## 4. Loss Functions

A loss function measures the difference between predicted outputs and ground-truth targets.

The training process attempts to minimize this loss.

### 4.1 Mean Squared Error (MSE)

Commonly used for regression tasks.

```text
MSE = (1/N) × Σ(y - ŷ)²
```

Where:

- `y` = actual value.
- `ŷ` = predicted value.
- `N` = number of samples.

### 4.2 Mean Absolute Error (MAE)

Measures the average absolute prediction error.

```text
MAE = (1/N) × Σ|y - ŷ|
```

### 4.3 Binary Cross-Entropy

Used for binary classification.

```text
BCE = -[y log(p) + (1-y) log(1-p)]
```

### 4.4 Categorical Cross-Entropy

Used for multi-class classification.

```text
CE = -Σ yᵢ log(pᵢ)
```

### 4.5 Focal Loss

Focuses more on difficult examples.

Useful for class-imbalanced classification and detection.

### 4.6 Dice Loss

Commonly used for medical image segmentation.

```text
Dice Loss = 1 - Dice Score
```

### 4.7 IoU Loss

Encourages better overlap between predicted and ground-truth regions.

### Loss Function Comparison

| Loss Function | Common Application |
|---|---|
| MSE | Regression |
| MAE | Regression |
| Binary Cross-Entropy | Binary classification |
| Cross-Entropy | Multi-class classification |
| Focal Loss | Class imbalance |
| Dice Loss | Image segmentation |
| IoU Loss | Segmentation and localization |
| Smooth L1 | Bounding box regression |

---

## 5. Gradient Descent

Gradient Descent is an optimization method used to minimize the model's loss.

The basic parameter update rule is:

```text
θ_new = θ_old - η × ∇L(θ)
```

Where:

- `θ` = model parameters.
- `η` = learning rate.
- `∇L(θ)` = gradient of the loss.

### Types of Gradient Descent

#### 5.1 Batch Gradient Descent

Uses the entire training dataset to calculate each gradient update.

**Advantages:**
- Stable gradient estimates.
- Straightforward optimization.

**Limitations:**
- High memory and computational cost for large datasets.

#### 5.2 Stochastic Gradient Descent (SGD)

Uses one training sample per update.

**Advantages:**
- Frequent parameter updates.
- Lower memory requirements per update.

**Limitations:**
- Noisy gradient estimates.

#### 5.3 Mini-Batch Gradient Descent

Uses a small batch of training samples per update.

It is widely used in modern deep learning.

---

## 6. Optimizers

Optimizers determine how model parameters are updated during training.

### 6.1 SGD

Stochastic Gradient Descent updates model parameters using gradients.

**Characteristics:**
- Simple optimization method.
- Often used with momentum.
- Can generalize well with suitable tuning.

### 6.2 SGD with Momentum

Momentum uses information from previous gradients to smooth parameter updates.

```text
vₜ = βvₜ₋₁ + gₜ

θₜ = θₜ₋₁ - ηvₜ
```

Where:

- `v` = velocity.
- `β` = momentum coefficient.
- `g` = current gradient.
- `η` = learning rate.

### 6.3 Nesterov Momentum

Nesterov Momentum calculates gradients using a look-ahead parameter position.

It can provide a different optimization trajectory compared with conventional momentum.

### 6.4 AdaGrad

AdaGrad adapts the learning rate for each parameter using accumulated squared gradients.

**Characteristics:**
- Parameter-specific learning rates.
- Can work well with sparse gradients.
- Accumulated squared gradients can make learning rates very small.

### 6.5 RMSprop

RMSprop uses an exponential moving average of squared gradients.

**Characteristics:**
- Adaptive learning rates.
- Often useful for non-stationary objectives.
- Controls the effect of large historical gradients.

### 6.6 Adam

Adam combines momentum-like first-moment estimates and adaptive second-moment estimates.

**Characteristics:**
- Adaptive learning rates.
- Bias correction.
- Widely used in deep learning.

### 6.7 AdamW

AdamW separates weight decay from the adaptive gradient update.

**Characteristics:**
- Decoupled weight decay.
- Popular for modern CNN and Transformer training.
- Useful when regularization is important.

### 6.8 Other Optimizers

| Optimizer | Main Idea |
|---|---|
| Adadelta | Adaptive updates with limited accumulated history |
| Adamax | Infinity-norm variant of Adam |
| Nadam | Adam with Nesterov momentum |
| RAdam | Rectified Adam |
| Lookahead | Combines fast and slow weight updates |
| Lion | Sign-based optimization |
| LAMB | Layer-wise adaptive large-batch optimization |

### Optimizer Comparison

| Optimizer | Adaptive Learning Rate | Momentum | Common Use |
|---|---|---|---|
| SGD | No | Optional | CNN training |
| SGD + Momentum | No | Yes | Image classification |
| AdaGrad | Yes | No | Sparse features |
| RMSprop | Yes | No | Deep learning |
| Adam | Yes | Yes | General deep learning |
| AdamW | Yes | Yes | CNNs and Transformers |
| Nadam | Yes | Yes | Adaptive optimization |
| RAdam | Yes | Yes | Adaptive optimization |

No optimizer is universally best. Performance depends on the architecture, dataset, batch size, learning rate, and training schedule.

---

## 7. Learning Rate

Learning Rate (LR) controls the magnitude of parameter updates during training.

It is one of the most important hyperparameters in deep learning.

### 7.1 Learning Rate Too High

Possible problems:

- Loss oscillation.
- Unstable training.
- Overshooting optimal regions.
- Divergence.

### 7.2 Learning Rate Too Low

Possible problems:

- Very slow convergence.
- Long training time.
- Insufficient progress within the training budget.

### 7.3 Learning Rate Comparison

| Learning Rate | Possible Behavior |
|---|---|
| 0.1 | May be too large for many configurations |
| 0.01 | Common starting point for some SGD experiments |
| 0.001 | Common starting point for Adam |
| 0.0001 | Smaller updates |
| 0.00001 | May be useful for fine-tuning |

These values are starting points, not universal recommendations.

### 7.4 Learning Rate Schedulers

Schedulers adjust the learning rate during training.

| Scheduler | Main Function |
|---|---|
| StepLR | Reduces LR at fixed intervals |
| MultiStepLR | Reduces LR at selected milestones |
| ExponentialLR | Exponentially reduces LR |
| CosineAnnealingLR | Follows a cosine schedule |
| ReduceLROnPlateau | Reduces LR when a monitored metric stops improving |
| OneCycleLR | Uses a one-cycle learning rate policy |
| CosineAnnealingWarmRestarts | Periodically restarts a cosine schedule |

---

## 8. Batch Size and Epochs

### Batch Size

Batch size determines how many samples are processed before one optimizer update.

Common values:

- 8
- 16
- 32
- 64
- 128

Larger batches may require more GPU memory.

### Epoch

One epoch represents one complete pass through the training dataset.

For example:

If a dataset contains 1,000 images and batch size is 100:

```text
Steps per Epoch = 1000 / 100

Steps per Epoch = 10
```

The model performs 10 training steps in one epoch.

### Batch Size Comparison

| Batch Size | Potential Advantage | Potential Limitation |
|---|---|---|
| 8 | Lower memory usage | Noisier gradients |
| 16 | Moderate memory usage | May require more updates |
| 32 | Common compromise | Higher memory requirement |
| 64 | More samples per update | May require LR adjustment |
| 128 | Efficient hardware utilization | Can affect generalization and memory |

---

## 9. Regularization Techniques

Regularization helps reduce overfitting and improve generalization.

### 9.1 Dropout

Randomly disables selected activations during training.

### 9.2 L1 Regularization

Adds the absolute values of model parameters to the objective.

### 9.3 L2 Regularization

Adds squared parameter values to the objective.

### 9.4 Weight Decay

Penalizes large weights during optimization.

AdamW implements decoupled weight decay.

### 9.5 Batch Normalization

Normalizes intermediate activations using batch statistics during training.

### 9.6 Data Augmentation

Increases training diversity through transformations.

### 9.7 Early Stopping

Stops training when the monitored validation metric no longer improves.

### Regularization Comparison

| Technique | Main Purpose |
|---|---|
| Dropout | Reduce co-adaptation |
| L1 | Encourage sparse parameters |
| L2 | Penalize large weights |
| Weight Decay | Control parameter magnitude |
| Batch Normalization | Stabilize and normalize activations |
| Data Augmentation | Increase data diversity |
| Early Stopping | Prevent unnecessary training |

---

## 10. Overfitting and Underfitting

### 10.1 Overfitting

Overfitting occurs when a model performs well on training data but poorly on unseen data.

Common signs:

- Very low training loss.
- Increasing validation loss.
- Large training-validation performance gap.

Possible solutions:

- Data augmentation.
- Dropout.
- Weight decay.
- Early stopping.
- More training data.
- Simpler architecture.

### 10.2 Underfitting

Underfitting occurs when a model cannot adequately learn the underlying data patterns.

Common signs:

- High training loss.
- High validation loss.
- Poor training and validation performance.

Possible solutions:

- More suitable architecture.
- Better feature extraction.
- Longer training.
- Improved optimization.
- Appropriate learning rate.
- Reduced excessive regularization.

### Training Curve Interpretation

| Training Loss | Validation Loss | Possible Interpretation |
|---|---|---|
| Decreasing | Decreasing | Learning effectively |
| Decreasing | Increasing | Possible overfitting |
| High | High | Possible underfitting |
| Oscillating | Oscillating | Optimization instability |
| Stable | Stable | Convergence or learning plateau |

---

## 11. Hyperparameter Tuning

Hyperparameter tuning searches for configurations that improve model performance.

Important hyperparameters include:

- Learning rate.
- Batch size.
- Number of epochs.
- Optimizer.
- Weight decay.
- Dropout rate.
- Model depth.
- Input resolution.
- Scheduler.

### 11.1 Grid Search

Tests all combinations from a predefined set of values.

**Advantage:** Systematic exploration.

**Limitation:** Computationally expensive.

### 11.2 Random Search

Samples configurations randomly.

**Advantage:** Often explores large search spaces more efficiently than grid search.

### 11.3 Bayesian Optimization

Uses previous experiment results to guide the selection of new configurations.

### 11.4 Learning Rate Finder

Tests a range of learning rates and monitors the loss response.

It can help identify a useful learning rate range.

### Hyperparameter Search Comparison

| Method | Search Strategy | Best Use |
|---|---|---|
| Grid Search | Exhaustive combinations | Small search spaces |
| Random Search | Random combinations | Larger search spaces |
| Bayesian Optimization | Model-guided search | Expensive experiments |
| LR Finder | Learning rate sweep | LR selection |

---

## 12. Evaluation Metrics

Evaluation metrics depend on the task being performed.

### 12.1 Classification Metrics

**Accuracy**

```text
Accuracy = (TP + TN) / (TP + TN + FP + FN)
```

**Precision**

```text
Precision = TP / (TP + FP)
```

**Recall**

```text
Recall = TP / (TP + FN)
```

**F1-score**

```text
F1 = 2 × (Precision × Recall) /
     (Precision + Recall)
```

**Specificity**

```text
Specificity = TN / (TN + FP)
```

**ROC-AUC**

Measures discrimination performance across classification thresholds.

**PR-AUC**

Summarizes precision-recall performance and can be particularly informative for imbalanced datasets.

### 12.2 Segmentation Metrics

| Metric | Purpose |
|---|---|
| Dice | Region overlap |
| IoU | Intersection over Union |
| Pixel Accuracy | Correctly classified pixels |
| Sensitivity | Positive-region detection |
| Specificity | Negative-region detection |
| HD95 | Boundary distance |
| ASSD | Average surface distance |

### 12.3 Object Detection Metrics

| Metric | Purpose |
|---|---|
| IoU | Bounding box overlap |
| AP | Average Precision |
| mAP | Mean Average Precision |
| mAP@0.5 | AP at IoU threshold 0.5 |
| mAP@0.5:0.95 | Average AP over multiple IoU thresholds |
| FPS | Frames processed per second |
| Latency | Time required per inference |

---

## 13. Model Checkpointing

Model checkpointing saves model states during training.

Common checkpoint strategies:

- Save the best validation model.
- Save the latest model.
- Save optimizer state.
- Save scheduler state.
- Save training epoch.
- Save random number generator states when exact reproducibility is required.

### Recommended Checkpoint Information

```text
checkpoint/
    best_model.pth
    latest_model.pth
    training_config.json
    metrics.csv
```

Saving the optimizer and scheduler states is useful when resuming interrupted training.

---

## 14. Experiment Tracking

Experiment tracking records model configurations and performance.

Important information to record:

| Category | Information |
|---|---|
| Dataset | Name, version, split |
| Architecture | Model name and configuration |
| Optimizer | SGD, Adam, AdamW |
| Learning Rate | Initial and scheduled values |
| Batch Size | Number of samples |
| Epochs | Training duration |
| Loss | Training and validation loss |
| Metrics | Accuracy, F1, Dice, mAP |
| Hardware | CPU, GPU, RAM |
| Software | Python, PyTorch, CUDA |
| Random Seed | Experiment seed |

### Useful Experiment Tracking Tools

- TensorBoard.
- Weights & Biases.
- MLflow.
- Aim.
- CSV logging.

---

## 15. Reproducibility

Reproducibility is essential for reliable deep learning research.

Recommended practices:

1. Fix random seeds.
2. Document dataset versions.
3. Keep train-validation-test splits consistent.
4. Record software and hardware configurations.
5. Save model checkpoints.
6. Report all important hyperparameters.
7. Repeat experiments using multiple random seeds.
8. Report mean and standard deviation.
9. Avoid test-set-driven model selection.
10. Publish code and configuration files when possible.

### Multiple-Seed Evaluation

Suppose a model is trained using five different random seeds.

The final performance can be reported as:

```text
Mean = (x1 + x2 + x3 + x4 + x5) / 5
```

Also report standard deviation to show variability across runs.

A single high-performing run may not represent typical model performance.

---

## 16. Recommended PyTorch Training Structure

A typical PyTorch training pipeline contains:

```text
project/
│
├── dataset/
│
├── models/
│   └── model.py
│
├── train.py
├── evaluate.py
├── inference.py
├── config.py
│
├── checkpoints/
│
├── logs/
│
└── requirements.txt
```

### Basic Training Loop

```python
for epoch in range(num_epochs):

    model.train()

    for images, labels in train_loader:

        images = images.to(device)
        labels = labels.to(device)

        optimizer.zero_grad()

        outputs = model(images)

        loss = criterion(outputs, labels)

        loss.backward()

        optimizer.step()

    model.eval()

    with torch.no_grad():

        for images, labels in val_loader:

            images = images.to(device)
            labels = labels.to(device)

            outputs = model(images)

            # Calculate validation metrics
```

This is a simplified classification-oriented training structure. Segmentation and detection tasks require task-specific target handling and loss calculations.

---

## 17. Common Training Mistakes

| Mistake | Potential Consequence |
|---|---|
| Incorrect normalization | Poor model convergence |
| Wrong loss function | Unsuitable optimization objective |
| Excessively high LR | Unstable training |
| Very low LR | Slow convergence |
| Data leakage | Misleading evaluation |
| No validation set | Poor model selection |
| Ignoring class imbalance | Biased predictions |
| Training on test data | Invalid final evaluation |
| No random seed control | Difficult reproducibility |
| Reporting only accuracy | Incomplete evaluation |
| No external validation | Uncertain generalization |

---

## 18. Best Practices for Deep Learning Research

For reliable CNN experiments:

- Start with a reproducible baseline.
- Use appropriate data preprocessing.
- Select loss functions based on the task.
- Compare multiple optimizers fairly.
- Tune learning rates systematically.
- Monitor training and validation curves.
- Use appropriate regularization.
- Evaluate on independent test data.
- Repeat experiments with multiple seeds.
- Report computational requirements.
- Include ablation studies when proposing architectural changes.

### Fair Optimizer Comparison

When comparing optimizers:

1. Keep the dataset split consistent.
2. Use the same architecture.
3. Use the same preprocessing.
4. Define a consistent training budget.
5. Tune learning rates appropriately for each optimizer.
6. Repeat experiments across multiple seeds.
7. Report mean and standard deviation.

An optimizer comparison should not automatically assume that the same learning rate is optimal for every optimizer.

---

## 19. Key Takeaways

- Training quality depends on data, architecture, optimization, and evaluation.
- Loss functions define the learning objective.
- Optimizers control model parameter updates.
- Learning rate strongly affects convergence.
- Regularization helps control overfitting.
- Validation data supports model selection.
- Test data should remain independent until final evaluation.
- Classification, segmentation, and detection require different metrics.
- Multiple-seed experiments improve reliability.
- Reproducibility is a fundamental requirement of research.

---

## 20. Navigation

| Previous Page | Current Page | Next Page |
|---|---|---|
| [[Medical Image Analysis](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Medical-Image-Analysis)](Medical-Image-Analysis) | Training and Evaluation | [[Glossary](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Glossary)](Glossary) |

**Back to Home:** [[CNN Model Dictionary](https://github.com/Arafat-shuvo/CNN-Model-Dictionary/wiki/Home)](Home)