Task 1 — Problem Identification
Problem Type: Image Classification

This dataset represents an image classification problem because each image belongs to one specific category:

normal
scratch
dent
stain

The goal of the CNN model is to classify an input image into one of these predefined classes.

This is not object detection or segmentation because:

The dataset does not contain bounding boxes
There are no pixel-wise masks
Each image has only one label

Therefore, image classification is the correct computer vision problem type.

CNN Concept Explanation
What is Convolution?

Convolution is a mathematical operation where filters scan across an image to detect important visual patterns such as edges, textures, scratches, or shapes.

The convolution layer helps the CNN automatically learn useful image features.

Why is Pooling Used?

Pooling reduces the size of feature maps while keeping important information.

Benefits:

Reduces computation
Prevents overfitting
Makes feature detection more robust

MaxPooling selects the most important pixel values from small regions.

Why is ReLU Commonly Used?

ReLU (Rectified Linear Unit) is an activation function:

f(x) = max(0, x)

f(x)=max(0,x)

It helps CNNs:

Learn complex patterns
Train faster
Avoid vanishing gradient problems
Why are CNNs Better than Regular Feed-Forward Networks?

CNNs are better for image data because they:

Preserve spatial relationships
Learn visual patterns automatically
Require fewer parameters
Perform better on images

Regular neural networks flatten images and lose spatial information.

Business Use Case Mapping
Manufacturing Quality Inspection

This CNN-based computer vision solution can be used in manufacturing industries for automatic defect detection.

The system can identify:

Scratches
Dents
Stains
Normal products

Benefits:

Reduces manual inspection effort
Improves product quality
Detects defects faster
Reduces manufacturing costs

Such systems are widely used in smart factories and automated production lines.