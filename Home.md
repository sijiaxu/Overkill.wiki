 Overkill currently contain two main AI system:
* building unit selection. Using reinforcement learning model to choose the most appropriate unit to build(currently only three types of unit to choose: zerglings,mutalisk,hydralisk) according to a series of current game status, and saving the match info to continually improve the RL model itself.
* opening strategy selection. Using UCB1 to select the best opening strategy at the the beginning of the game according to the previous match result against this opponent.


#Reinforcement learning
the main reason/thinking here to use RL to predict the unit is, the most appropriate unit to build under a specific status is fixed, despite the randomness of bot micromanagement and army tactic/position. 

So this model can be explored by reinforcement learning.

RL code is mianly in `StrategyManager.cpp`.


##model
the RL model is just doing Q-value prediction with function approximation using linear model. after the opening stage in each match Overkill use RL model to get the highest Q-value action as the next building unit if current production queue is empty(the minimal model function call interval is 10 seconds) and save the feature value in each model function call as instance. 

after match end Overkill **using the match result as the backup value with a discount rate** for each instance and do several times of SGD to get better model. I also have try using the one-step Q-value prediction as the backup value for each instance, but the result is worse. 

the exploration rate is increasing up to 0.9 during training time, and set to 0.9 at official match.


##feature
all feature is binary, binary feature has several advantages in linear model:
* no need to normalization
* **discretize continuous feature to several binary features is equal to increase the original feature space dimension, which may help the linear model to fit better**(erase some non-linear in the origin data space).
* converge faster

there are three types of feature:
* state feature including all current game status info: unit, economy, tech..
* state combined feature: our battle unit combine enemy battle unit
* state action combined feature: action combine state combined feature, action combine some tech feature

instance's feature space is sparse. the total distinct feature number is about 4000 and each instance has roughly 100 features.


##learning method
model's learning method is SGD, but has several modification:
* **using experience pool to store the latest 3000 instance and randomly sample the instance from the pool to do the SGD**. detail thinking/benifit and hyper-parameter setting can find in this paper [Human-level control through deep reinforcement learning](https://storage.googleapis.com/deepmind-media/dqn/DQNNaturePaper.pdf)
* **using per-coordinate learning rates for each feature.** this is similar to the idea in FTRL-Proximal, the main consideration here is it's not a good solution that we decrease learning rate for all features because most of the features not appear in current SGD round.


##experiment result
below is some statistics against IceBot(2015 AIIDE version) over 600 matches in 10 maps(2015 AIIDE competition map) during training phrase.

the exploration rate is set to 0.5 at first, improve 0.1 for every 50 match and stop at 0.9 eventually.


the win rate is calculated for every 50 matches.

![](https://github.com/sijiaxu/Overkill/blob/master/wiki_image/win_rate.png)


the average loss is calculated for every 500 round SGD

![](https://github.com/sijiaxu/Overkill/blob/master/wiki_image/avg_loss.png)


the average Q-value is calculated for every 500 instance

![](https://github.com/sijiaxu/Overkill/blob/master/wiki_image/avg_Q-value.png)

according to these statistics, it seems that the RL mode is converging.


##remain problems
**the main problem remain is the model's converge is sometimes unstable**. e.g., the model is converging smoothly at the first 200 match, but then diverge for the next 50-100 match.

decreasing the hyper-parameter of learning rate can alleviate this problem but still exist. 

it may caused by some randomness during the game, e.g. the same battle unit at different map position or using different tactics may yield the different battle result and some programming bugs..

