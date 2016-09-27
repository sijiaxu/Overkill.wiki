 Overkill currently contain two main AI system:
* building unit selection. Using reinforcement learning model to choose the most appropriate unit to build(currently only three types of unit to choose: zerglings,mutalisk,hydralisk) according to a series of current game status, and saving the match info to continually improve the RL model itself.
* opening strategy selection. Using UCB1 to select the best opening strategy at the the beginning of the game according to the previous match result against this opponent.

 
##Reinforcement learning
code is in `StrategyManager.cpp`
###model
the RL model is just doing Q-value prediction with function approximation using linear model. after the opening stage in each match Overkill use RL model to get the highest Q-value action as the next building unit if current production queue is empty(the minimal model function call interval is 10 seconds) and save the feature value in each model function call as instance. 

after match end Overkill **using the match result as the backup value with a discount rate** for each instance and do several times of SGD to get better model. I also have try using the one-step Q-value prediction as the backup value for each instance, but the result is worse. 

the exploration rate is increasing up to 90 during training time, and set to 90 at official match.

###feature
###learning method
###some experiment result
###remain problems