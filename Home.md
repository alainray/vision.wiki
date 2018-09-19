## Computer Vision Knowledge Repository

### Machine Learning Topics

#### Problems:
* Exploding/Vanishing gradients:
* Overfitting: learning models that have excellent training performance but poor generalization performance. Basically, learning to predict for the training dataset and not any dataset.
* Data augmentation: how to make the best out of the datasets we have so we can learn as general a model as possible.
* 
#### Jargon:
* Backbone:
* Convolutional Neural Network: A neural network that contains at least one convolutional layer.
* Layer: Layers can be: fully connected, Convolutional, Pool.
* Fully Connected Layer: A layer where every neuron is connected to every single input
* Ground Truth: the actual value that we are trying to predict be it a class to classify, a rating to predict, a bounding box to overlap, etc. It is the value that our machine learning algorithm is trying to emulate.
#### Techniques:
* Boosting: 
* Dropout: with some probability p, we turn off certain amount of neurons in a layer.
* Batch Normalization:
* Truncated SVD: used for "compressing" layers so they output similar values with less parameters. I think it was used in Fast R-CNN.
* Hard Negative Mining: Test your algorithm after training. Take every false positive you get and make it a training example. Repeat until?
#### Solvers:
* Stochastic Gradient Descent (SGD): faster version of Gradient Descent. Instead of calculating the gradient over all datapoints in takes a minibatch of N points. Then it updates the gradient. Empirically it converges.
* Synchronized SGD: I assume it is a version of SGD designed to work in parallel.
### Computer Vision Topics

#### Problems
* Classification: This image includes a dog.
* Localization: The dog is here.
* Semantic Segmentation: All the highlighted things are dogs.
* Instance Segmentation: This is the location of each and every dog.
* Multiscale detection: how do we detect an object at different scales?
* Region Proposal: what are the best places to look for in an image to find objects?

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
* R-CNN: a CNN that uses region proposals for localization and classification of objects in images. It uses an external Region Proposal Method. In the case of the paper, Selective Search. Saves features to disk for each proposal. Quite slow.
* SPPNet: an improvement over R-CNN that speeds it up by 
* Fast R-CNN: an improvement over R-CNN that speeds it up by sharing computation between RoIs. It still uses an external Region Proposal Method. Takes some insight from SPPNet.
* Region Proposal Network (RPN): a submodule in Faster R-CNN that learns how to propose Region Proposals while sharing layers with Fast R-CNN. Thus it makes Region Proposal almost cost free as it is included in the computations for the rest of the network.
* Faster R-CNN: an improvement over Fast R-CNN that includes an RPN instead of using an external Region Proposal Method like Selective Search.
* Feature Pyramid Network (FPN): a network designed to efficiently solve the multiscale detection problem by generating strong features at all levels of the network.
* Mask R-CNN: an extension to Faster R-CNN that includes an extra head for mask prediction. 
* Fully Convolutional Neural Network (FCN)
* RoIPool: submodule in Fast R-CNN that takes a variable size RoI and transforms it into a fixed size W x H vector. 
* RoIAlign: submodule in Mask R-CNN that rectifies quantization from RoIPool and correctly aligns features to their spatial location.
* Overfeat?

### Algorithms:
* Non Maximum Suppression: designed to deduplicate similar bounding boxes. Chooses the best bounding box then eliminates any other bounding boxes that have IoU above a certain threshold. Repeats until no more bounding boxes are left.
### Activation Functions:
* ReLU
* Sigmoid
* Softmax
### Loss Functions
* Cross Entropy Loss:
* Smooth L2? (from Fast R-CNN paper):
### Accuracy measures
* mAP: Mean Average Precision.
* IoU: Intersection over Union. Basically, how much two rectangles overlap. Usually used to determine how close a proposed bounding box is to a ground truth box. Can be used in masks as well, however, I do not know how to calculate it then.
* Average Recall (AR): ??
* AUC: Area under Curve. Area under the Average Recall - Average Precision curve.
### Datasets
* Actor-Action Dataset (A2D):
* Charades: a video dataset. Around 9.000 videos. Complex, everyday situations taken by smartphones. Many actions per video.
* Common Objects in Context (COCO):
* DensePose COCO:
* ImageNet
* Pascal Visual Object Classes (VOC):
### Conferences:
* ICCV:
* ECCV: European Conference in Computer Vision.
### Papers
* R-CNN
* Fast R-CNN
* SPPNet
* Faster R-CNN
* Mask
* Charades Dataset.
* A2D Dataset
* AlexNet
* VGG 16 paper
* ResNet Paper.
* ReLU
* FPN
* FCN