\# DQN + Saliency Methodology Notes



\## Understanding of DQN



\*\*Architecture:\*\*

\- Input: 84×84×4 grayscale frame stack

\- CNN: 3 conv layers → flatten → 2 FC layers

\- Output: Q-value for each action



\*\*Training:\*\*

\- Replay buffer stores (s, a, r, s', done) tuples

\- Sample random minibatch to break correlation

\- Target network updated every N steps for stability

\- Loss: MSE between Q(s,a) and r + γ max Q(s',a')



\*\*Why it works:\*\*

\- Function approximation handles huge state space

\- Experience replay stabilizes learning

\- Target network prevents moving target problem



\## Saliency Analysis



\*\*Perturbation Method:\*\*

1\. Divide 84×84 frame into P×P grid (P=8 gives 11×11 patches)

2\. For each patch, replace with neutral value (0 or mean)

3\. Re-run forward pass, get Q-value

4\. Saliency = Q(original) - Q(perturbed)

5\. High saliency = agent relies on that region



\*\*Interpretation:\*\*

\- Bright regions = critical for decision

\- Should align with game objects (ball, enemies, etc.)

\- Different actions may attend to different regions



\## Limitations



\*\*Time constraint:\*\* 8-12 hour training not feasible in project timeline



\*\*Resource constraint:\*\* GPU access needed for reasonable training time



\*\*Partial implementation:\*\* Demonstrates understanding of methodology without full empirical results

