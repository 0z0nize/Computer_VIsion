# [👁️ Computer Vision Course](https://github.com/0z0nize/Computer_VIsion)

A practical course on computer vision covering classical descriptors, deep learning for image classification, image retrieval, object detection, and segmentation — from HOG and CNN transfer learning to YOLO, FAISS, and U-Net.

## 📚 Course Assignments

### [🧩 Assignment 1: Rotation-Invariant HOG Descriptor](https://github.com/0z0nize/Computer_VIsion/blob/main/CV_01_Shkarovskiy.ipynb)
This assignment focuses on the Histogram of Oriented Gradients (HOG) descriptor and its limitations with respect to image rotation. We modify the standard HOG pipeline to make the descriptor invariant to image rotation, and demonstrate the result on several images with explicit L1 and L2 distance comparisons between the original and rotated versions.

### [🖼️ Assignment 2: Image Classification via Transfer Learning](https://github.com/0z0nize/Computer_VIsion/blob/main/CV_02_Shkarovskiy.ipynb)
This assignment covers building a custom image dataset and training image classifiers using transfer learning. We take CNNs pretrained on ImageNet, fine-tune them on the collected dataset, and compare the effectiveness of different pretrained backbones in terms of classification quality.

### [🔍 Assignment 3: Similar Image Search with CNN Descriptors and FAISS](https://github.com/0z0nize/Computer_VIsion/blob/main/CV_03_Shkarovskiy.ipynb)
This assignment explores content-based image retrieval. We prepare a dataset and implement a similar-image search pipeline using deep descriptors extracted from CNNs pretrained on ImageNet, indexed with FAISS for efficient nearest-neighbor search. Different retrieval implementations are compared on quality and performance.

### [🎯 Assignment 4: Object Detection — HOG Sliding Window vs YOLO](https://github.com/0z0nize/Computer_VIsion/blob/main/CV_04_Shkarovskiy.ipynb)
This assignment compares classical and modern approaches to object detection. We build a detection dataset, implement a sliding-window detector based on the HOG descriptor, fine-tune a YOLO detector on the same data, and compare both approaches using standard object detection quality metrics.

### [🧬 Assignment 5: Semantic Segmentation with U-Net and DBSCAN](https://github.com/0z0nize/Computer_VIsion/blob/main/CV_05_Shkarovskiy.ipynb)
This assignment covers image segmentation. We implement and train a U-Net architecture for semantic segmentation, and combine it with DBSCAN clustering for instance-level grouping of segmented regions.
