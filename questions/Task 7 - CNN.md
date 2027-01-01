# Task 7 – Convolutional Neural Networks (CNN): Question Bank

## Easy

1. What is a Convolutional Neural Network (CNN), and what type of data is it primarily designed to process?
2. Why are CNNs commonly used for image-processing tasks?
3. What is an image pixel, and how is a digital image represented as numerical data?
4. What is a convolution operation in the context of a CNN?
5. What is a kernel or filter in a convolutional layer?
6. What is a feature map, and how is it produced?
7. What is the purpose of an activation function such as ReLU after a convolution operation?
8. What is pooling, and why is it used in CNNs?
9. What is the difference between max pooling and average pooling?
10. What is meant by stride in a convolutional layer?
11. What is padding, and why might padding be applied to an input image?
12. What is the role of a fully connected layer in a typical CNN?
13. What is the purpose of the output layer in an image-classification CNN?
14. What is the difference between grayscale and RGB images in terms of input channels?
15. What does the term receptive field mean in a CNN?
16. What is image classification?
17. What is the difference between an image and a feature map in a CNN?
18. Why do CNNs use multiple filters in a convolutional layer?
19. What is data augmentation, and why is it useful when training CNNs?
20. What is transfer learning in the context of CNNs?

## Intermediate

1. Explain the sequence of operations in a typical CNN, from input image to final class prediction.
2. How does a convolutional filter detect patterns such as edges, textures, and shapes?
3. Explain how kernel size, stride, and padding affect the spatial dimensions of a feature map.
4. Given an input image of size 32 × 32, a 3 × 3 kernel, stride 1, and no padding, what will be the output spatial dimensions? Explain the calculation.
5. How does the number of filters in a convolutional layer affect the depth of its output?
6. Why do early CNN layers generally learn simpler features while deeper layers learn more complex patterns?
7. Compare max pooling and average pooling in terms of the information each retains.
8. What are the advantages and disadvantages of using pooling layers?
9. Why are convolutional layers generally more parameter-efficient than fully connected layers for image processing?
10. What is the difference between a convolutional layer and a fully connected layer?
11. What is flattening, and why is it often performed before fully connected layers?
12. What problems can arise if an image dataset contains classes with very different numbers of samples?
13. Explain how rotation, flipping, cropping, and brightness changes can be used as image data augmentation techniques.
14. What is the difference between training an entire CNN from scratch and using a pretrained CNN through transfer learning?
15. What is fine-tuning in transfer learning, and how does it differ from using a pretrained model as a fixed feature extractor?
16. Why is normalisation of image pixel values commonly performed before training a CNN?
17. How can overfitting occur in an image-classification CNN, and what techniques can help reduce it?
18. What are precision, recall, and F1-score, and why might they be useful alongside accuracy for image classification?
19. Why should training, validation, and test images be separated carefully, especially when multiple images come from the same source or subject?
20. How can confusion matrices help identify which image classes a CNN is struggling to distinguish?

## Advanced

1. Derive the formula for the spatial output size of a convolutional layer in terms of input size, kernel size, padding, and stride.
2. Explain how a 2D convolution is computed across multiple input channels and how the number of filters determines the output channels.
3. Explain local connectivity and parameter sharing. How do these properties reduce the number of learnable parameters in CNNs?
4. What is the receptive field of a neuron in a deep CNN? Explain how kernel size, stride, and network depth influence it.
5. Compare valid, same, and full padding in convolution operations.
6. What is a 1 × 1 convolution, and how can it be used to change the channel depth or combine information across channels?
7. Explain the purpose of dilated convolution and how it can increase the receptive field without proportionally increasing the number of parameters.
8. What is a residual connection, and how does the ResNet architecture use it to support the training of very deep networks?
9. Compare standard convolution, depthwise convolution, and pointwise convolution.
10. What are depthwise separable convolutions, and why are they useful for computationally constrained devices?
11. Explain the role of batch normalisation in CNNs and where it is commonly placed in a convolutional block.
12. Compare dropout and spatial dropout. Why might dropping entire feature channels be useful in convolutional networks?
13. What is global average pooling, and how does it differ from flattening followed by a fully connected layer?
14. Explain the concept of feature hierarchy in CNNs and how it relates to progressively larger receptive fields.
15. What is an encoder–decoder CNN architecture? Describe a task for which it is suitable.
16. Explain the purpose of skip connections in U-Net and how they help preserve spatial information.
17. What is the difference between image classification, object detection, and semantic segmentation?
18. How does transfer learning help when the target image dataset is small, and what risks should be considered when the source and target domains differ?
19. Discuss the computational cost of CNNs in terms of parameters, multiply–accumulate operations, memory use, and input resolution.
20. Explain how quantisation, pruning, and knowledge distillation can be used to make CNNs more efficient for deployment.

## Critical Thinking

1. A CNN achieves 98% training accuracy but only 70% validation accuracy. What possible causes would you investigate, and how would you determine whether the issue is overfitting or a data-distribution difference?
2. A CNN performs poorly on images captured under different lighting conditions from those in its training set. What changes to data collection, augmentation, and preprocessing could improve robustness?
3. A dataset contains many more images of one class than the others. Why can accuracy be misleading in this situation, and how would you adapt training and evaluation?
4. A model classifies images correctly when objects are centred but fails when the same objects appear near image edges. What could cause this behaviour, and how might you address it?
5. You have a small labelled dataset but access to a CNN pretrained on a large image dataset. Explain how you would decide which layers to freeze and which to fine-tune.
6. Two CNNs achieve similar accuracy, but one has far more parameters and higher inference latency. Which factors would you consider before selecting a model for deployment?
7. Increasing the input image resolution improves accuracy but makes inference too slow for real-time use. How would you investigate and balance this trade-off?
8. A CNN appears to achieve excellent test performance, but many test images are near-duplicates of training images. Explain why this makes the evaluation unreliable and propose a better splitting strategy.
9. A model trained on daytime road images performs poorly at night. Discuss how domain shift may explain the problem and suggest ways to improve generalisation.
10. A CNN identifies an object based mainly on the background rather than the object itself. Why is this a concern, and how could you detect and reduce such shortcut learning?
11. A drone must detect landing-zone markings from a camera feed while running on an edge device. What CNN design and optimisation considerations would influence your choice?
12. A drone camera produces blurry images during rapid movement. How might motion blur affect CNN predictions, and what could be done at the data and model levels?
13. You are building a CNN to distinguish people, vehicles, and drones in aerial images. What challenges might arise from object scale, viewpoint, occlusion, and class imbalance?
14. A CNN performs well on images from one camera but poorly on images from a different camera with different colour and resolution characteristics. How would you investigate and address this domain mismatch?
15. A deeper CNN performs worse than a shallower CNN on the same dataset. Give possible explanations involving optimisation, overfitting, data size, and architecture.
16. You must choose between a standard convolutional model and a lightweight depthwise-separable CNN for a Jetson-based drone. How would you compare them beyond classification accuracy?
17. A segmentation CNN produces smooth masks but misses small, thin objects. Which architectural or training changes could help preserve fine spatial details?
18. A CNN has high recall but low precision when detecting a safety-critical object. Explain the practical consequences and discuss how you would adjust the model or its decision threshold.
19. Your training dataset contains images from several flights, but images from the same flight are highly correlated. How should you split the data to estimate performance on completely new flights?
20. A deployed CNN's performance gradually declines as the drone operates in new environments. What monitoring signals would you track, how would you identify the cause, and how could the model be updated safely?
