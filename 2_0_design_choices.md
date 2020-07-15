## Design Choices
In this project, we implement two technologies: Heuristic Search Algorithm and Model-Based MDP. The Heuristic Search Algorithm is mainly in charge of defence, while Model-Based MDP algorithm is used in Offensive Agent.

## General Comments
Apart from the basic Design Choices above, we also built some special classes/functions to enhance our agents.
 - We built a function for switching attacking/defending mode. In this way, one agent could change from a defence agent into an attack agent in some situation, and from defence to offence in some other situations. This could make our agent much more flexible.
 - We built a complex reward assigning algorithm in our MDP model, multiple features including distance to home and potential dead-way trap could make sure our agent could perform well in most layouts.
 - We included some predictions based on the scared timer. For example, when our defensive agent is in scared mode, it will calculate the distance between its target(enemy) and itself, and compares the result with left scared time. If it could be out of scared mode before it reaches the target, it will go for the target position instead of being scared and avoiding the enemy.
 
## Comments per topic
 - 2.1 Model-Based MDP: Introduce how this algorithm is applied, challenges experienced and possible future improvements
 - 2.2 Heuristic Search Algorithm: This part will show how Heuristic Search Algorithm fits our project as well as potential improvement directions
 - 2.3 Other features: It's about some special classes/functions we used in the project (like the ones mentioned above)

## Offense
 - Model-Based MDP with complex reward strategies

## Defence
 - Heuristic Search Algorithm with special goal selection functions

[Previous Page](https://github.com/DennyLee515/Pacman-contest/wiki/Home/) | [Next Page](https://github.com/DennyLee515/Pacman-contest/wiki/2_1_Model-Based-MDP)