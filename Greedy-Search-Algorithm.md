# AI Method 2 - Greedy Search Algorithm

Your notes about this part of the project, including acknowledgement, comments, strengths and limitations, etc.

You **do not** need to explain the algorithm. Please tell us how you used it and how you applied it in your team.

If you use greed best first search, then, you can explain about what is the problem (state space model, especially how you define the state, how your define the goal), and heuristic function (as specific as possible) that you used. 

If you use MCTS, then, you can explain about what tree policy/simulation policy you used, how many iteration did you run, what is your reward function, the depth of each simulation etc.

# Table of Contents
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)
 
### Motivation  
For this project a greedy search algorithm is implemented to quickly determine actions that maximize immediate benefits for our agent. The main reason to choose this algorithm is its simplicity and computational efficiency, making it suitable for scenarios with strict time constraints, such as Azul's one-second limit per move.
[Back to top](#table-of-contents)

### Application  
In every turn, we ran the Greedy algorithm to select an action that would give us the maximum immediate score. Specifically, the agent considered every possible action and chose that which contributed most to the score given the state of the current board. This process maximized the short-time gains pursued by the agent, thus reducing the required computational power compared with some other advanced strategies, which include Minimax (see section 2.3). The simplicity inherent in the Greedy algorithm makes it particularly efficient where decisions have to be made as fast as possible.
[Back to top](#table-of-contents)

### Solved Challenges
One of the challenges for our computational overhead of the thinking time from MCTs, the Greedy algorithm was successful in solving that. Whilst implementing greedy algorithms to our model, the bonuses were not accounted for. Initially, the agent would make decisions solely based on placing tiles without considering potential bonuses. We improved the evaluation function to recognize and prioritize moves that could trigger these bonuses, ensuring that the agent did not miss opportunities that could significantly increase its score.
[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  
- Simplicity and Speed: The most outstanding advantage of the Greedy strategy is simplicity. It requires very little computational effort; hence, fast decisions which also fit well into the strict time limit of the game. 
- Low Computational Overhead: Lack of deep game tree exploration significantly reduces the computational overheads, especially at the early stages of the game when the state space is very large.


#### *Disadvantages*
- Lack of long term programming and simulation: The Greedy approach cannot plan for future rounds, it only makes decisions based on immediate scores. This could give rise to suboptimal moves when the whole game is considered, while leading to many missed opportunities to set up higher future gains.
- Vulnerability to Complex Strategies: Since the Greedy strategy has no foresight, this may make it easy for opponents to put the agent in traps or make them lose a chance to block the opponent's movement; thus, not very strong in a competitive environment where opponents are smarter.

[Back to top](#table-of-contents)

### Future improvements  

[Back to top](#table-of-contents)