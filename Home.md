 Overkill currently contain two AI systems:
* Macro-action selection. Using reinforcement learning to choose the next macro-action in the game. macro-action include almost all the building-related actions and attack commands(roughly total 25 actions):
    * build battle-unit(zergling, hydralisk, mutalisk, lurker, scourge, ultralisk).
    * build tech-building.
    * expand base.
    * trigger attack command(all-in attack, mutalisk attack)
    * build defend buildings.
    * research some key upgrade.

* opening strategy selection. Using UCB1 to select the best opening strategy at the the beginning of the game according to the previous match result.


# Reinforcement learning
due to the lack of computer resource(I only have one computer to train model), lack of the training framework(can do compete with different bots) and the various/unexpected strategy used by different bots, the main goal of this year's RL model is to quickly adaptive to each opponent's strategy and gain wining rate improvement in relative short time. 

## model
current RL model use [DDQN](https://arxiv.org/pdf/1509.06461.pdf) and [prioritized experience replay](https://arxiv.org/pdf/1511.05952.pdf) with self-implemented neural network and sum tree.
some consideration and compare against other RL methods:
* policy-based methods:
    * stochastic policy gradient(MC with reinforce and with experience pool). I firstly implement this method, although doing well against computer AI, but it can not beat the real bot. the main reason here maybe SPG is a on-policy method, but using experience pool require a off-policy method, so doing things this way is not theoretically correct. besides, the variance caused by MC backup is still very large, although introducing baseline to reduce that.
    * A3C. properly the most suitable method, multiple SPG+TD(n), both avoiding the use of experience pool to get good usage of recent samples and using the TD(n) to get a good balance between bias and variance. but A3C need multiple environments while I don't have enough resource, so currently can not use that.
    * DDPG. maybe can do well than SPG, but I can't figure out how to do the mapping from actor-network's discrete output(n unit) to Q-network's input(one unit) while still keep the back-propagation working. any advice here is appreciated.
* value-based methods:
    * 



 
  


## feature
all features are binary, binary feature has several advantages in linear model:
* **discretize continuous feature to several binary features is equal to increase the original feature space dimension, which may help the linear model to fit better**(erase some non-linear in the origin data space).
* no need to normalization
* converge faster

there are three types of feature in current Overkill:
* state feature. all current game status info: unit, economy, tech
* state combined feature: our battle unit feature combine enemy battle unit feature
* state action combined feature: action feature combine state combined feature and action feature combine some tech feature

the total distinct feature number is about 4000 and each instance has roughly 100 features. so the instance's feature space is sparse. 


## learning method
model's learning method is SGD, mini-batch size is 10, but has several modification:
* **using experience pool to store the latest 3000 instance and randomly sample the instance from the pool to do the SGD**. detail thinking/benifit and hyper-parameter setting can find in this paper [Human-level control through deep reinforcement learning](https://storage.googleapis.com/deepmind-media/dqn/DQNNaturePaper.pdf)
* **using per-coordinate learning rates for each feature.** this is similar to the idea in FTRL-Proximal, the main consideration here is it's not a good solution that we decrease learning rate for all features because most of the features do not appear in current SGD round.


## experiment result
below is some statistics against IceBot(2015 AIIDE version) over 600 matches in 10 maps(2015 AIIDE competition map) during training phrase.

the exploration rate is set to 0.5 at first, improve 0.1 for every 50 match and stop at 0.9 eventually.


the win rate is calculated for every 50 matches.

![](https://github.com/sijiaxu/Overkill/blob/master/wiki_image/win_rate.png)


the average loss is calculated for every 500 round SGD

![](https://github.com/sijiaxu/Overkill/blob/master/wiki_image/avg_loss.png)


the average Q-value is calculated for every 500 instance

![](https://github.com/sijiaxu/Overkill/blob/master/wiki_image/avg_Q-value.png)

according to these statistics, it seems that the RL mode is converging.


## remain problems
**the main problem remain is the model's converge is sometimes unstable**. e.g., the model is converging smoothly at the first 200 match, but then diverge for the next 50-100 match.

decreasing the hyper-parameter of learning rate can alleviate this problem but still exist. 

it may caused by some randomness during the game, e.g. the same battle unit at different map position or using different tactics may yield the different battle result and some programming bugs..

