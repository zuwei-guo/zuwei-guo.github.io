---
layout: left
---

### About Me

I am a Ph.D. candidate in Computer Engineering at [Arizona State University](https://www.asu.edu/). My research focuses on integrating discriminative and generative learning to develop robust and transferable machine learning models for medical image analysis. I am particularly interested in representation learning, multimodal foundation models, self-supervised learning, and computer vision.

I am also interested in applying machine learning to a broader range of scientific and engineering problems. My recent work explores reinforcement learning, graph neural networks, and predictive modeling for analog and mixed-signal circuit design automation.

I received my M.Sc. in Computer Engineering from Arizona State University and my B.S. in Telecommunication Engineering from Guilin University of Electronic Technology.

[Curriculum Vitae (CV)](/cv.pdf) |
[Industry Resume](/resume.pdf) |
[Google Scholar](https://scholar.google.com/citations?user=AHd948QAAAAJ) |
[GitHub](https://github.com/AbhorsenKnight) |
[LinkedIn](https://linkedin.com/in/zuwei)

### Selected Research

**DermAlign — Multimodal Medical Image Embeddings**

I investigate how general-purpose multimodal foundation models can be adapted to medical imaging. DermAlign builds on ImageBind to learn shared representations of dermoscopic images, clinical photographs, and clinical text. The framework combines image–text alignment, multi-view feature fusion, and bidirectional reconstruction of missing visual and textual information to support cross-domain image retrieval and lesion classification. This work also revealed how differences in diagnostic taxonomies and ambiguous image–text correspondences can affect the transferability of learned embeddings.

**CINDERS — Learning through Relational Reconstruction**

Building on DermAlign, CINDERS investigates how to learn transferable medical image representations without relying on diagnosis labels or predefined cross-dataset positive pairs. Rather than reconstructing image pixels alone, the method learns to recover relationships among images from incomplete visual evidence. It combines a pretrained vision transformer, multi-view feature fusion, and teacher–student learning to improve cross-acquisition retrieval and support downstream disease classification. The broader goal is to develop self-supervised representations that remain useful across independently collected datasets.

**Stepwise Incremental Pretraining for 3D Medical Imaging**

To address the scarcity of annotated volumetric medical scans, I developed a framework that integrates discriminative, restorative, and adversarial learning through incremental pretraining. The method extends nine self-supervised approaches and was evaluated across six classification and segmentation tasks. In experiments using TransVW, stepwise pretraining reduced estimated annotation requirements by 57% for lung-nodule classification, 61% for lung-nodule segmentation, and 66% for pulmonary-embolism classification compared with training from scratch.

*Medical Image Analysis, 2024 (first author).* [Paper](https://doi.org/10.1016/j.media.2024.103159)

**ChexFusion+ — Long-Tailed Chest X-ray Classification**

Our team developed a multi-label classification approach for chest X-rays in which clinically important diseases are underrepresented. We combined generative augmentation for rare disease categories with a multi-resolution ensemble of ConvNeXt models. The solution placed first in Task 1 and third in Task 2 of the MICCAI CXR-LT 2024 challenge.

*Medical Image Analysis, 2025.* [Paper](https://pubmed.ncbi.nlm.nih.gov/40795541/)

**AI for Silicon Design Automation**

I develop machine learning methods for automated analog and mixed-signal circuit design. My work combines reinforcement learning, neural surrogate models, and selective circuit simulation to explore high-dimensional circuit parameter spaces efficiently. Recent extensions use graph neural networks and post-layout calibration to account for circuit structure and the performance effects of layout parasitics. The optimization framework was evaluated on 28 nm analog-to-digital converter front-end circuits using Cadence Spectre.

*IEEE International Symposium on Circuits and Systems (ISCAS), 2026 (first author).*

### Publications

1. **Zuwei Guo**, Jie Fu, Sumukh Bhanushali, Zehua Zeng, Imon Banerjee, and Arindam Sanyal. "Balancing Speed and Accuracy for Robust Analog-Mixed Signal Circuit Design using Closed-Loop Reinforcement Learning with Ensemble Neural Network Surrogates." *IEEE International Symposium on Circuits and Systems (ISCAS)*, 2026.
2. Mingquan Lin, Gregory Holste, Song Wang, et al. (including **Zuwei Guo**). "CXR-LT 2024: A MICCAI challenge on long-tailed, multi-label, and zero-shot disease classification from chest X-ray." *Medical Image Analysis*, 106, 103739, 2025. [Paper](https://pubmed.ncbi.nlm.nih.gov/40795541/)
3. **Zuwei Guo**, Nahid Ul Islam, Michael B. Gotway, and Jianming Liang. "Stepwise incremental pretraining for integrating discriminative, restorative, and adversarial learning." *Medical Image Analysis*, 95, 103159, 2024. [Paper](https://doi.org/10.1016/j.media.2024.103159)
4. **Zuwei Guo**, Nahid Ul Islam, Michael B. Gotway, and Jianming Liang. "Discriminative, restorative, and adversarial learning: Stepwise incremental pretraining." *MICCAI Workshop on Domain Adaptation and Representation Transfer (DART)*, 2022.
5. Zhigang Tu, **Zuwei Guo**, Wei Xie, Mengjia Yan, Remco C. Veltkamp, Baoxin Li, and Junsong Yuan. "Fusing disparate object signatures for salient object detection in video." *Pattern Recognition*, 72, 285–299, 2017.

[Full publication list on Google Scholar](https://scholar.google.com/citations?user=AHd948QAAAAJ)

### Patents

- **Systems, Methods, and Apparatuses for Implementing Stepwise Incremental Pre-Training for Integrating Discriminative, Restorative, and Adversarial Learning into an AI Model.** U.S. Patent Application 18/776,010, 2025.
- **Methods and Related Aspects for Producing Analog to Digital Circuit Designs.** U.S. Provisional Patent Application 63/837,259, 2025.

### Experience

**Graduate Research Assistant**, Arizona State University<br />
<sub>Jan 2023 – present</sub>

**Graduate Teaching Assistant**, Arizona State University<br />
<sub>Jan 2017 – Dec 2022</sub>

**Research Assistant**, Arizona State University<br />
<sub>Jan 2016 – Dec 2016</sub>

### Honors and Awards

- President's Award for Innovation, Arizona State University (Oct 2024)
- First place, Task 1, MICCAI CXR-LT 2024 Challenge: Long-tailed, multi-label, and zero-shot classification on chest X-rays (2024)
- Third place, Task 2, MICCAI CXR-LT 2024 Challenge (2024)

### Academic Service

Peer reviewer for:

- IEEE Transactions on Medical Imaging (TMI)
- International Conference on Medical Image Computing and Computer-Assisted Intervention (MICCAI)
- IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)
- International Journal of Multimedia Information Retrieval (IJMIR)
- Signal, Image and Video Processing
- IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD)
