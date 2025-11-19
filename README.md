 # Concrete-to-Abstract Goal Embeddings for Self-Supervised Reinforcement Learning

 ### Abstract
 Self-supervised reinforcement learning (RL) aims to train agents without pre-specified external reward functions, enabling them to autonomously acquire the ability to generalize across tasks. A common substitute for external rewards is the use of observational goals sampled from experience, especially in goal-conditioned RL. However, such goals often constrain the goal space: they may be too concrete (requiring exact pixel-level matches) or too abstract (involving ambiguous observations), depending on the observation structure. Here we propose a unified hierarchical goal space that integrates both concrete and abstract goals. Observation sequences are encoded into this partially ordered space, in which a subset relation naturally induces a hierarchy from concrete to abstract goals. This encoding enables agents to disambiguate specific states while also generalizing to shared concepts. We implement this approach using a recurrent neural network to encode sequences and an energy function to learn the partial order, trained end-to-end with contrastive learning. The energy function then allows to traverse the induced hierarchy to vary the degree of abstraction. In experiments on navigation and robotic manipulation, agents trained with our hierarchical goal space achieve higher task success and greater generalization to novel tasks compared to agents limited to purely observational goals.

![Traversing the hierarchy from most concrete to most abstract goal.](image.png)
## General

This repository provides simplified code for training and evaluating the proposed goal representation approach on the GridWorld with LiDAR environment (see [gridworld/persuadable_gw.py](gridworld/persuadable_gw.py)). 
The implementation includes:
- **Representation learning models** defined in [abstraction.py](abstraction.py)
- **Agent learning** using contrastive RL (based on [this paper](https://arxiv.org/abs/2206.07568)) implemented in [crl.py](crl.py)

Training and evaluation are performed in a single Jupyter notebook: [main.ipynb](main.ipynb).