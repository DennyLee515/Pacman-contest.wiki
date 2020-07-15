# AI Method 1 - Value Iteration (Model-based MDP)
The Model-Based MDP (Value Iteration) method is used in our offensive agents.

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree  

### Motivation  
 - The first reason for our selection of MDP method is this diagram showed in both lectures and workshops. As we think the problem size of this project is below large, and there is plenty of known information for the agent, including the maze structure, food positions, capsule positions and so on. Thus Value Iteration might be an efficient method for the agent.
![AI](uploads/499659c3eb37c9e2dd468d5ff7e22205/AI.png)

 - MDP method is also easy to implement. Apart from that, the main part of MDP method, the reward strategy, could be re-used in some other algorithms like Q-Learning if we find MDP is not efficient enough and need to use other methods.

 - We thought about using Q Learning, as it can train by itself and become stronger. However, the implementation of Q Learning needs a smarter enemy to train; otherwise, we can only use self-training. The disadvantage of self-training is that it is only suitable for enemies similar to the self, which we cannot guarantee. Thus, we prefer a solution that we can define weights.

[Back to top](#table-of-contents)


### Application  

This part covers some detailed Reward Assigning Design and also some basic strategy of our offensive agent.

**Reward Types and Descriptions**

| Reward | Description |
| ------ | ------ |
| Food Reward | Assign reward on grids where food locates |
| Ghost Attack Reward | Assign negative reward on enemy(ghost) positions | 
| Back Home Reward | Reward for agents on going home in some situations, like some enemy running after it |
| Carry Food Home Reward | Reward for offensive agents if it successfully takes food home |
| Capsule Reward | Reward for offensive agents if it eats the Capsule successfully |
| Potential Trap Reward | There are multiple parts in the map where agents may run into some dead-end road. We will assign negative rewards on grids which might become potential dead-end road (trap) |




**Behaviour Strategies**

_if no enemy around_
 - The agent will try to collect enough food in the enemy area. The food reward will be 0 if there are less than two food left in the enemy area. Also, the agent will try to back home firstly if there is only a little time left. These strategies will make sure the agent will safely carry enough food (to win) home when there is no enemy around.

_if some enemy around_
 - If the agent detects some enemy around, it will first check whether it's scared or not. If the enemy is scared, it will just ignore it and run a scared timer to record. When this timer is going to run out, which means the enemy will come back to normal from the scared state soon, our agent will treat it as normal enemy previously and try to avoid it.
 - If the enemy is a normal ghost, the system will add the ghost attack negative reward on related grids and increase the reward for successfully carrying food home. Then this agent will try to take current food home and eat safe food along the way.
 - The offensive agent will recognise potential dead-end road (with only one available action except for STOP) and assign them negative rewards. If there is food in these kinds of grids, the agent will calculate the distances of food and enemy and will collect this food if it thinks it could back safely. 
 - If there are multiple enemies around, they will have superimposed effects on the offensive agents.


[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
 - The Model-based MDP model is easy to understand and implement. And it's very suitable for this project based on the theory above and our contest performance (over Staff_top).
 - It's also easy and straightforward to improve the agent using this method. We could achieve that by simply add some rewards on the grids. For example, when we found our agent is too greedy for food even though there are ghosts around, we improve its performance by add reward back home when there are enemies around.
 - The reward table could be re-used for other methods like Q-learning.

#### *Disadvantages*
 - One obvious disadvantage of Model-based MDP is the lack of randomness. When two agents are both offensive ones and they are both in enemy area, it sometimes happens that they seed for the same location or go through the same route. This disadvantage decreases the efficiency of collecting food.
 - Another disadvantage of this method is that we have to change the values of rewards and other parameters manually. The process is complex and hard, and this also makes the agent has some limitations: it very hard to make the agent based on MDP perform as good as some strong agent like staff_super.

[Back to top](#table-of-contents)

### Challenges Experienced
 - One challenge in this model is adjusting the rewards and other parameters' values. Because of the lack of strong enemy in the provided code(the baseline agents are too weak), the only feedback we could get is the contest replays/logs. Although we participated in more than ten contests, improve the agent based on replays are still inefficient and time-consuming.
 - Another challenge is the performance differences between contest and our computers. The amount of calculation suitable for our computers will be too large for the contest server. Thus, we have to estimate and change the agent multiple times to fit the contest server's calculation ability.

[Back to top](#table-of-contents)

### Future improvements 
 - As currently, offence strategies of two offensive agents are quite similar, probably we could add some communication between two agents or implement a different offensive behaviour model. In this way, the efficiency of collecting food might be even higher.
 - Some values and parameters are possible to be adjusted to hit a higher score. Because of the limitation of time, we cannot make them perfect by the submission.

[Back to top](#table-of-contents)



[Previous Page](https://github.com/DennyLee515/Pacman-contest/wiki/2_0_design_choices) | [Next Page](https://github.com/DennyLee515/Pacman-contest/wiki/2_2_Heuristic_Search_Algorithm(A*))