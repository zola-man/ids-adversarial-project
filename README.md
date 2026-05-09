# Adversarial Attacks on Network Intrusion Detection Systems

## Problem

Machine learning-based intrusion detection systems (IDS) classify network 
traffic as normal or malicious. This project shows that small, calculated 
perturbations to attack traffic can significantly reduce a model's ability 
to detect those attacks. This type of vulnerability is called an adversarial 
attack.

## Why This Matters

Real IDS systems deployed in enterprise and military networks rely on ML 
models to flag threats. If an attacker knows the model's decision boundary, 
they can craft traffic that bypasses detection entirely. This is directly 
relevant to security research in IoT systems and next-generation wireless 
networks where ML-based detection is common.

## Method

### Dataset
NSL-KDD: a standard benchmark dataset for network intrusion detection.
Each row represents one network connection with 41 features including 
protocol type, connection duration, bytes transferred, and failed login 
attempts. Labels are simplified to binary: normal (0) or attack (1).

- Training samples: 125,973  
- Test samples: 22,544  

### Model
A 3-layer fully connected neural network trained with PyTorch.
Input (41) -> Linear(64) -> ReLU -> Linear(32) -> ReLU -> Linear(1) -> Sigmoid

- Loss function: Binary Cross Entropy  
- Optimizer: Adam (lr=0.001)  
- Epochs: 100  
- Training accuracy: 96.62%  

### Attack: Fast Gradient Sign Method (FGSM)
FGSM (Goodfellow et al., 2014) perturbs input features in the direction 
that maximally increases the model's loss. The perturbation strength is 
controlled by epsilon.
x_adversarial = x + epsilon * sign(gradient of loss w.r.t. x)

Only attack samples are perturbed. The goal is to make the model 
classify attack traffic as normal.

## Results

| Epsilon | Attack Detection Rate | Drop from Baseline |
|---|---|---|
| 0.00 (clean) | 61.70% | 0.00% |
| 0.10 | 54.63% | 7.07% |
| 0.20 | 50.32% | 11.38% |
| 0.40 | 33.90% | 27.80% |
| 0.50 | 17.45% | 44.25% |

At epsilon=0.50, the attack detection rate drops from 61.70% to 17.45%. 
Over 80% of attack samples evade detection after perturbation.

![FGSM Results](fgsm_attack_results.png)
![Training Progress](training_progress.png)

## Key Finding

A simple one-step adversarial attack (FGSM) is enough to degrade IDS 
detection performance significantly. As perturbation strength increases, 
detection collapses. This highlights the need for adversarially robust 
models in security-critical systems.

## Setup

```bash
git clone https://github.com/zola-man/ids-adversarial-project
cd ids-adversarial-project
python -m venv venv
venv\Scripts\activate
pip install torch numpy pandas scikit-learn matplotlib
```

Download the NSL-KDD dataset from:  
https://github.com/defcom17/NSL_KDD

Place `KDDTrain+.txt` and `KDDTest+.txt` in the project root, then open 
`ids_project.ipynb` and run all cells.

## References

- Goodfellow et al., "Explaining and Harnessing Adversarial Examples," ICLR 2015  
- NSL-KDD Dataset, University of New Brunswick  
- Tavallaee et al., "A Detailed Analysis of the KDD CUP 99 Data Set," 2009