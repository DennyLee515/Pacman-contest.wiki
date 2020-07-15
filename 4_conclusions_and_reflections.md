### Project Summary
In this project, we implemented two technologies: Model-based MDP (value iteration) for offensive agent behaviours and Heuristic Search Algorithm (A star) for defensive agent behaviours. Also, we built some special functions like offence/defence switch and predict some future states. We totally implemented 6 large update and numbers of small changes. And we achieve a reasonably good average rank in every night's contests (over staff_team_top).


### Agent Performances 


### Further Improvement Summary
There are some possible improvement directions:
 - Improve the reward assigning strategy for value iteration, and also the heuristic function in A* search.
 - Add communication functions between two agents, so they could share information from the other for better decision making.
 - Improve the offence/defence switching function, build a separate agent which could identify multiple different scenarios and efficiently assigns offence/defence roles to the two agents.
 - Use the maze map information better, and combine this information with some prediction functions. For example, make the defensive agent could select a path which is more likely to drive the enemy Pacman into some dead-end road. 