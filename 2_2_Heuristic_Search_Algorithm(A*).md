# AI Method 2 - A* (Heuristic Search Algorithms)
Your notes about this part of the project, including acknowledgement, comments, strengths and limitations, etc.
Heuristic Search Algorithm is implemented mainly on our defensive agents.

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
 - Heuristic Search is suitable for the defensive agent as we only need to track the closest enemy (only one goal state). 
 - As we could only collect the enemy's location if it's close enough. We build some function to track the lost food in our side, which might be the potential enemy position. By applying this function, our defensive agent will often be quite closed to the enemy Pacman, which means only applying Heuristic Search will be efficient enough as there is often a short distance between our defensive agent and enemy Pacman.


[Back to top](#table-of-contents)

### Application  
This part includes the Goal selection function and the basic behaviour strategy of our defensive agent.

**Goal Selection**
 - If the defensive agent finds enemy around, it will send the goal location to A* Search function, and track the enemy by applying the action returned by A* Search function.
 - If the defensive agent doesn't find any enemy but find some food lost, it will return the lost food location as Goal grid. Because the loss of food means a possible enemy Pacman is around.
 - This Goal will be stored as a global value and it will disappear after some time. The logic behind this is that when some enemy is very far away from our defensive agent, the profits for tracking that location will be low and the enemy will be very likely not around that location when our agent goes through a long way and finally reaches.

**Basic Behaviour Strategy**
 - The defensive agent will track the enemy Pacman by applying the first action return by A* Search.
 - When there is no enemy, the agent will walk along the home boundary to both prevent enemies get in and switch to offensive mode to collect some food near home.
 - If our defensive agent is scared, it will try to keep some distance with the enemy to keep safe. It will also calculate the time left to come back to normal. As long as it finds it could turn to normal before it reaches the enemy, it will start tracking.

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
 - This strategy is efficient when there is only one enemy Pacman on our side.
 - It's very easy to implement, we applied it by simply changing some part in our last project.
 - The strategy of patrol is very effective. We successfully prevent many enemies from coming inside our home area using that strategy.

#### *Disadvantages*
 - The defence strategy when there are two enemies on our side. 
 - The heuristic function is just Manhatten distance which is efficient for tracking enemy but inefficient for some other functions like protecting the capsule. 

[Back to top](#table-of-contents)

### Challenges experienced
 - One main challenge is the design of goal selection function. As we could only collect limited information from enemies directly, our defensive agent often won't track enemies which are collecting our food because it doesn't find them. By the implementation of food history record, this problem was improved a lot.

[Back to top](#table-of-contents)

### Future improvements  
 - The Goal selection function could still be improved. For example, we could combine the time of the last goal update with the map layout, to predict where the enemy could be and which is the best way to track the enemy.
 - The heuristic function could still be improved to combine with some other features, like protecting the capsule and trying to drive enemies into dead-end roads.

[Back to top](#table-of-contents)



[Previous Page](https://github.com/DennyLee515/Pacman-contest/wiki/2_1_Model-Based-MDP) | [Next Page](https://github.com/DennyLee515/Pacman-contest/wiki/2_3_Special-Functions)