# AI Method 3 - Offence/Defence Switching function
Your notes about this part of the project, including acknowledgement, comments, strengths and limitations, etc.
This part will mainly talk about the offence & defence switching function.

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
 - The motivation of implementing Offence/Defence switching function is that, by viewing the replays, we found in many situations the position of our offensive agent is more suitable for defence, and sometimes it's in the other way. To solve this problem, we decide to add this function.
 - Also, we found in many situations, the profits from defence are much less than offence. For example, when the enemy is very far away in our side or when there are two enemies. In these situations, it's almost impossible to defend as the enemies have the same speed as our defensive agents. And as long as there are many ways out and the enemy is smart enough, our defensive agents could never catch them. Thus, in these situations, we will switch it into offensive mode and get better incomes.

[Back to top](#table-of-contents)

### Application  

The agent will be in **defensive** mode in the following situations:
 - there is some enemy in our home area and it's not far away to catch.
 - Even we cannot see the enemy, we found some food lost just now and the location is not far away.
 - The agent is scared, but it will become normal soon, and the enemy/lost food is not far away.
 - Even though the agent doesn't find any situation as above, it's just in offensive mode and will be in defensive mode for a while.

The agent will be in **offensive** mode in the following situations:
 - finds some enemy/lost food but it's too far away
 - In scared mode and will be in that status for a long time
 - Has been in defensive mode for a while and nothing happened
 - The last found of lost food/enemy has been quite a while

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
 - This function enhances the performance of the total agent significantly. It becomes more flexible and strong when facing smart enemies like staff_super.
 - It reduces the times that agents are stuck. For example, an enemy's agent prevents one of our offensive agents from coming in. In these situations, the other agent will become an offensive agent and attack enemy area.

#### *Disadvantages*
 - Previously, when the defensive agent has nothing to do, it will walk around the home boundary and prevents enemies from coming in. However, after applying the offence/defence switching function, it will become an offensive agent and try to collect food in the enemy area. Thus, the defence ability decreases in some situation.

[Back to top](#table-of-contents)

### Challenges experienced
 - The main challenge is the design of when to switch between two modes. We did lots of experiments and used multiple guards for this mode switching function.

[Back to top](#table-of-contents)

### Future improvements  
 - Although we implemented defence/offence switching functions, it's still not so strong to handle all situations appropriately. Some detailed design of this function could still be improved in future. For example, add some communication function between two agents to make the decision of offence/defence switching more efficient.
 - Add some information-sharing functions to make one agent's mode and environment become the important factors of the other agent.


[Back to top](#table-of-contents)



[Previous Page](https://github.com/DennyLee515/Pacman-contest/wiki/2_2_Heuristic_Search_Algorithm(A*)) | [Next Page](https://github.com/DennyLee515/Pacman-contest/wiki/3_approach_evolution)