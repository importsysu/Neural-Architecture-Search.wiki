

## Paper
https://arxiv.org/pdf/1703.01161.pdf


## Features

Unlike option-critic, in FuN, Manager and Worker are decoupled from each other;


Manager works in a low time-resolution, abstract goals(subgoals) and convey them to Worker.
Worker generate primitive actions in high time-resolution(every frame)

## The advantage of it:
(1) facilitate long-term memory

(2) encourages different sub-policies associated with different subgoals

## Challenges of long-term credits assignment:
(1) sparse reward signal

(2) in non-markovian enviroments require memory

Manager sets goals in a latent state space which is learned by itself

Workers is motivated to follow the goals by an intrinsic reward
No gradient is propagated back between M & W

## The novelty of this paper:
(1) end to end differentiable model that embodies and generalizes the principle of FRL

(2) approximate transition policy gradient update for training the M, which exploits the semantic meaning of the goals it produces

(3) the goals are directional rather than absolute

(4) a novel RNN design - dilated LSTM, which ensure the long-term memory

## The previous method solving this problem:
(1) options(sutton) : policy-over-options; subgoals and pseudo-rewards provide explicitly

(2) predefined goals can improve performance, but how to discover subgoals remained unsolved

(3) options- critic : options are learnt end to end; tend to degenerate
so need regularization, but this introduces bias

## The difference of this approach:
(1) the top level produces an explicit goal for bottom level to achieve

(2) sub-goals emerge as directions in the latent state space

auxiliary tasks for non-hierachical RL can be combined to get greater performance

## The model architecture:


### Goal Embedding:
﻿(1) the worker first produces an embedding  vector  U  for every action;

(2) the manager pooled over the last c goals by summation and then embedded it into a vector w  using a linear projection phi.

(3) phi is linear, with no biases, and is learnt with gradients coming from the workers' actions; this ensures it can never produce non-zero constant vector;
which is the only way to ignore the Manager's input

(4) take the dot product of w  and U  to produce actions for workers

(5) this ensures the ouput of Manager always influences the final policy

### Learning:
(1) if we use the gradients coming from the Workers to train outputs g of Manager, it will deprive g of any semantic meaning, making them just internal latent variable of the model

(2) Instead, we train the Manager independently to predict advantageous directions(transition) in state space and to intrinsically reward the Worker to follow the directions. 

(3) if Workers can fulfil the goal of moving in these directions, then we should end up taking advantageous trajectories through the state-space

(4) 见公式， similarity metric and intrinsic reward

(5) sub- goals are just the internal goals between gt and g(t+c) for Workers, which can invoke a sub-policy

(6) in the original feudal framework the env rewards are completely concealed from the Workers, but in this paper we use it as regularization to the intrinsic reward: Rt + alpha * Renv

(7) notice the Worker and the Manager can have different Gamma; for instance the Worker can be more greedy and focus on immediate reward and Manager consider the long-term goals

### Transition Policy Gradient(this is the core part)
(1) consider a high level policy Ot = miu(St, theta)

(2) the subpolicies are fiexed during the last c steps

(3) we cam refer p(St+c|St, miu(St, theta)) as a transition policy because the original MDP is isomorphic to the new MDP with policy piTP; so that we could apply Policy Gradient Theorum to piTP.

(4) The idea behind it was if we know about where these trajectories are likely to endup, by modelling the transitions, we can skip directly over the worker's behavior and instead follow the policy gradient.

(5) FuN assumes a particular transition model: the direction St+c - St follows a von Mises-Fisher distribution. Specially, if the mean direction is given by g(Ot), we would have p(St+c|St) 正比于 exp(dcos(St+c - St, gt))

(6) 上述公式证明了对Manager's goal 的update heuristic 是正确的， 将会引导policy靠近goal;并且由于Worker is learning to achieve the Manager's direction,所以它的policy 也会慢慢靠近这个分布

## Remain:
(1) Architecture details

(2) Dilated LSTM

(3) Ablative analysis

(4) action repeat transfer




