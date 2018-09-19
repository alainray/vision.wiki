## Computer Vision Knowledge Repository

### Machine Learning Jargon

#### Problems:
* 
#### Other:
* Backbone:
* Convolutional Neural Network:
* 

### Computer Vision Jargon

#### Problems
* Classification: This image includes a dog.
* Localization: The dog is here.
* Semantic Segmentation: All the highlighted things are dogs.
* Instance Segmentation: This is the location of each and every dog.
* Multiscale detection:

#### Jargon
* Action:
* Actor:
* Background: everything that is not an object in an image.
* Bounding Box: a 4-tuple of real values denoting height, width and the coordinates of the left uppermost point of a box that encloses an instance of a class.
* Mask: the evolution of the bounding box taken to a pixel level. It is a polygon not a rectangle.
* Streams: probably refers to both RGB and Flow input data in video datasets.

### Architectures
* AlexNet
* VGG-16:
* ResNet 50/101:
* R-CNN: a CNN that uses regions for localization and classification of objects in images. It uses an external Region Proposal Method, in the case of the paper, Selective Search.
* SPPNet: an improvement over R-CNN that speeds it up by 
* Fast R-CNN: an improvement over R-CNN that speeds it up by sharing computation between RoIs. It still uses an external Region Proposal Method.
* Region Proposal Network (RPN): a submodule in Faster R-CNN that learns how to propose Region Proposals while sharing layers with Fast R-CNN. Thus it makes Region Proposal almost cost free as it is included in the computations for the rest of the network.
* Faster R-CNN: an improvement over Fast R-CNN that includes an RPN instead of using an external Region Proposal Method like Selective Search.
* Feature Pyramid Network (FPN): a network designed to efficiently solve the multiscale detection problem by generating strong features at all levels of the network.
* Mask R-CNN: an extension to Faster R-CNN that includes an extra head for mask prediction. 
* Fully Convolutional Neural Network (FCN)
* RoIPool: submodule in Fast R-CNN that takes a variable size RoI and transforms it into a fixed size W x H vector. 
* RoIAlign: submodule in Mask R-CNN that rectifies quantization from RoIPool and correctly aligns features to their spatial location.

### Algorithms:
* Non Maximum Suppression
### Activation Functions:
* ReLU
* Sigmoid
### Loss Functions
* Cross Entropy Loss:
* Smooth L2? (from Fast R-CNN paper):
### Accuracy measures
* mAP: Mean Average Precision.
* IoU: Intersection over Union. Basically, how much two rectangles overlap. Usually used to determine how close a proposed bounding box is to a ground truth box. Can be used in masks as well, however, I do not know how to calculate it then.
* Average Recall (AR): ??
* AUC: Area under Curve. Area under the Average Recall - Average Precision curve.
### Papers
