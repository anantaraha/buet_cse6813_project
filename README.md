## Overview
This project was completed as part of the Network Security (CSE 6813) course at BUET for the April 2024 semester. A model inversion attack exploits neural network architectures to reconstruct private training data through iterative inference. Existing defense techniques involve expensive modifications to the deployed models or even retraining. In addition, most of them become ineffective against label-only attacks. This research proposes a modular, universal defense mechanism that filters out malicious requests without tinkering with cloud model architectures. Experimental results justify the effectiveness of our approach, with mean defense accuracies of 90.00% and 95.83% on two publicly available datasets, respectively.

## Highlights
- Easy integration with deployed cloud models, no retraining
- **90.00%** and **95.83%** defense accuracies on [MNIST digit](https://doi.org/10.1109/5.726791) and [CelebA](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html) datasets, respectively
- Similarity-based filtering to prevent malicious inferences
- Universal, works on both label-only and regular MI attacks

## Project Collaborators
- Ananta Raha
- Junaeid Ahmed
- Suryadipta Majumdar

## Instructor
- Dr. Md. Shohrab Hossain
