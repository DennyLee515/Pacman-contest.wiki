# Evolution of the approach
There are three main version updates in our project. The first one is using the MDP method in the offensive agent and the dummy one in baselineAgent as the defensive agent. The second one is using MDP method in the offensive agent and A* in the defensive agent. In the last version, we didn't change the offence/defence method, but add the offence/defence switching function. 

## My First Agent - MDP method based Agent
----

This agent uses value iteration for deciding what offensive action to execute. We set multiple reward assigning methods. As it's the first version, we didn't implement a complete defensive agent method by then. We upload this agent on Oct 8th and is ranked 16 in 29 teams, which is a bit more clumsy. As we did implement a defensive agent, its performance was acceptable. However, we still found several shortages of the offensive mode, for example, sometimes it's not greedy enough for food and sometimes it went into some dead-end road even though some ghosts were tracking it. Most of these problems are caused by poor reward assigning strategy design. We improved most of these problems in our later versions.

### Demo
Red: myTeam Blue: baselineTeam

![mdp_only.2019-10-15_19_16_31](uploads/d3ac4a40da6fb9f1f050e9cd7f590636/mdp_only.2019-10-15_19_16_31.gif)

#### Competition results: Position - 16/29 | Percentile - 55%

![MDP_only](uploads/550006dd42527d5fc98b6d5c68567e3b/MDP_only.png)

#### Strategy summary

| Pros | Cons |
|-----------------|:-------------|
| Quite efficient as a Pacman | weak defence ability  |
| Could make smart decisions sometimes     | cannot identify potential danger (dead-end road)         |
----
## My Second Agent - MDP for offensive agent + A* for defensive agent
----

In the second version, we improved the performance of our agent by adding A* function for defensive agents and improve the original offensive MDP based function. 
 - For A*, we implement the method efficiently and add a goal selecting function, which could record the food-list history and use lost food position(as a goal) to track enemy (using A*).
 - For MDP agent, we improve the design including reward assigning strategy and iteration depth. We also make the offensive behave differently based on whether there is an enemy around and whether the enemy is scared.

All these approaches make our agent perform better. We ranked about 13 in the Oct 12th contest, which contained 39 teams in total. However, we found our agent is not flexible enough and became weak when facing a strong enemy like the staff_super. For example, sometimes one agent's position was better to be a defensive agent, but it was set as an offensive one. Thus, we tried to solve this problem in our final version.


### Demo
Red: myTeam Blue: baselineTeam

![mdp___A_.2019-10-15_19_24_39](uploads/9102aed7f32ee6f76ec9418df55b4a5a/mdp___A_.2019-10-15_19_24_39.gif)

#### Competition results: Position - 13/39 | Percentile - 33%

![MDP___A_](uploads/165cc428dd9bc1d880464814f6da9752/MDP___A_.png)

#### Strategy summary

| Pros | Cons |
|-----------------|:-------------|
| Efficient and Strong facing most enemies | not flexible facing strong enemies   |
| Could identify multiple different situations and behave appropriately     | Waste time while waiting for enenmies|

----


----
## My Third Agent - MDP based offensive agent + A* based defensive agent + offense/defense switching function
----


In the final version, we mainly added the offence/defence switching function. One offensive agent will become a defensive one when it finds some enemies or some food lost at home and not very far away. One defensive agent will become an offensive one if it finds no enemy for a while, or it's scared and still needs a long time to back to normal. We also add some special functions in this version, like one scared ghost will count the time back to normal and track the enemy in advance. 
We ranked 9th in 50 teams in Oct 15th, which is a quite good rank and shows this strategy is efficient.

This is the replay of myTeam vs staff_super Oct 15th
### Demo        
Red: *myTeam*     Blue: *staff_super*

![demo_super.2019-10-15_17_47_47](uploads/cbc090dc7925d6866eb57f6f3343787a/demo_super.2019-10-15_17_47_47.gif)

#### Competition results: Position - 9/50 | Percentile - 18%

![super](uploads/9fe7378daac006f3b8bab6d7b364082d/super.png)

#### Strategy summary

| Pros | Cons |
|-----------------|:-------------|
| Quite efficient facing most teams | Lack of communications between two agents  |
| Flexible against strong enemies      | Defensive agent could still understand and use the map better (like drive enemy Pacman to some dead-end road)          |
| Behaviour well in many situations      |           |


----

The total win percentage changes across our different versions are as below
![win_prercentage](uploads/6dba1f760632789938e1e9515f7358ed/win_prercentage.png)

In brief, our agent's performance improved stably across all the updates. But there are still some shortages and functions that could be improved in future.

[Previous Page](https://github.com/DennyLee515/Pacman-contest/wiki/2_3_Special-Functions)| [Next Page](https://github.com/DennyLee515/Pacman-contest/wiki/4_conclusions_and_reflections)