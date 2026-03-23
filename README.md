\# Mini Project 3 - Problem 2: Atari DQN (Partial Implementation)



Author: Uzezi Olorunmola  

Date: February 14, 2026  

Status: Partial - Pre-trained model approach due to computational constraints



\---



\## Approach



This is a proof-of-concept implementation focusing on methodology rather than full training:

\- Using pre-trained DQN framework from Stable-Baselines3

\- Implementing saliency analysis via Q-value perturbation

\- Understanding core concepts without 8-12 hour GPU training



\---



\## What I Learned



\*\*DQN Components:\*\*

\- CNN maps 84x84x4 stacked frames to Q-values

\- Target network stabilizes training

\- Replay buffer breaks temporal correlation

\- ε-greedy exploration with decay



\*\*Saliency Analysis:\*\*

\- Perturbation-based: replace patches, measure Q-value drop

\- High saliency = agent pays attention to that region

\- Can compare across actions to see what drives decisions



\---



\## Implementation Status



Framework structure  

Saliency algorithm design  

Full training  

Superhuman performance verification  

Complete saliency experiments  



\---



\## Limitations



Due to time and computational resource constraints:

\- No complete training run due to GPU limitation(GPU cluster)

\- Focus on understanding methodology over empirical results

\- Stub code demonstrates approach



Full implementation would require:

\- 8-12 hours GPU training time

\- Cloud computing resources (AWS/Colab Pro)

\- Extended development time for hyperparameter tuning



\---



\## References



Mnih et al. (2015). Human-level control through deep reinforcement learning. Nature.  

Stable-Baselines3 documentation

