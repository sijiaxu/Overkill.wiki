Overkill currently contain two main AI system:
* opening strategy selection. Using UCB1 to select the best opening strategy at the the beginning of the game according to the previous match result against this opponent.
* building unit selection. Using reinforcement learning to choose the most appropriate unit to build according to a series of current game status, and record the match info to continually improve the RL model itself.
 
###Reinforcement learning