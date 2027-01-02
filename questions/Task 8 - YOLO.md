# Task 8 – YOLO: Question Bank

## Easy

1. What does YOLO stand for, and what is the main idea behind the YOLO object detection approach?
2. How is object detection different from image classification?
3. What are bounding boxes, and how are they commonly represented?
4. What is the purpose of a class label in an object detection model?
5. What does the confidence score of a YOLO detection represent?
6. What is Intersection over Union (IoU), and how is it calculated conceptually?
7. Why does a YOLO model divide an image into a grid or use multiple feature-map locations to make predictions?
8. What is Non-Maximum Suppression (NMS), and why is it used in object detection?
9. What is the difference between precision and recall in object detection?
10. What is meant by real-time object detection?

## Intermediate

1. Describe the major stages in a typical YOLO detection pipeline, from input image to final detections.
2. What roles do the backbone, neck, and detection head play in a YOLO architecture?
3. Why do modern YOLO models make predictions at multiple scales?
4. How does changing the confidence threshold affect the number and reliability of detections?
5. Explain how IoU is used both when evaluating detections and during Non-Maximum Suppression.
6. What is mean Average Precision (mAP), and what is the difference between mAP@0.5 and mAP@0.5:0.95?
7. Why must bounding-box coordinates and class labels be annotated consistently when preparing a custom dataset?
8. What is the purpose of data augmentation in training an object detection model? Give examples relevant to drone imagery.
9. What is the difference between training, validation, and test datasets in an object detection task?
10. How can class imbalance in an object detection dataset affect model performance, and how might it be addressed?

## Advanced

1. Explain how a YOLO detection head predicts bounding-box locations, object confidence, and class probabilities.
2. Compare anchor-based and anchor-free object detection approaches. What are their respective advantages and limitations?
3. Explain the purpose of feature pyramid structures and multi-scale feature fusion in detecting objects of different sizes.
4. How do classification loss, bounding-box regression loss, and objectness or confidence-related loss contribute to training an object detector?
5. Why can small objects be difficult to detect in YOLO, and what architectural or training changes can improve small-object detection?
6. Explain the trade-off between model size, inference speed, memory usage, and detection accuracy when selecting a YOLO model variant.
7. What is transfer learning, and why is fine-tuning a pretrained YOLO model often more effective than training from scratch on a small dataset?
8. How can overfitting be identified in YOLO training, and what methods can reduce it?
9. How do NMS variants or alternative post-processing methods influence duplicate detections and crowded-scene performance?
10. Explain how quantization, pruning, and knowledge distillation can help deploy YOLO models on edge devices.

## Critical Thinking

1. A drone detection model performs well on clear daytime images but poorly at dusk. What could cause this domain gap, and how would you improve robustness?
2. A model achieves high mAP but frequently misses very small drones. Which metrics and experiments would help diagnose this issue?
3. In a person-and-drone detection system, missing a person may be more costly than generating an occasional false alarm. How would you choose and evaluate confidence thresholds?
4. Your dataset contains many more person images than drone images. How could this imbalance influence the trained detector, and what changes would you test?
5. A YOLO model performs well on images from one camera but poorly on footage from a different drone camera. Identify likely causes and propose a validation strategy.
6. You need to run object detection on a Jetson device with limited compute and power. How would you decide between a smaller model with faster inference and a larger, more accurate model?
7. A detector produces multiple overlapping boxes for the same object in a crowded scene. How would you investigate whether the problem comes from model predictions, confidence thresholds, or NMS settings?
8. Your model detects drones accurately when they are close but misses them when they are far away. Suggest dataset, image-processing, and model-level approaches to address this.
9. A drone must detect moving objects while its camera is also moving. Why might motion blur, viewpoint changes, and background motion reduce detection reliability, and how could you test for these effects?
10. You are evaluating a YOLO model intended for autonomous drone navigation. Why is mAP alone insufficient, and which additional measures of latency, reliability, and safety would you include?
