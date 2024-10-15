# AI Method 1 - Monte Carlo Tree Search (MCTS)

# Table of Contents
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)
 
### Motivation  

In this project, we also performed a MCTS-based approach as the second technique in order to enrich and further analyze the decision performance for Azul. One of the most contributive advantages to MCTS is that traditional search combines well with random simulation toward making more accurate decisions in uncertain game environments. The optimization of the tree path can be done after modifying the depth search and making use of the Upper Confidence Bound applied to Trees, UCT, that enables the algorithm to perform more simulations within the same time and thereby get improved results.


[Back to top](#table-of-contents)

### Application  

We use the MCTS algorithm to pick up the best action for each round to play the game. MCTS is completed in four stages: Selection, Expansion, Simulation, and Backpropagation. First in the selection phase of MCTS, the most promising nodes are selected using the UCT formula. Then the expansion phase adds a new node for an action yet to be explored in the current state. After doing that, the new nodes for both players are simulated randomly during the simulation phase until either the required depth is reached, or the game is over. Finally, the outcome of the simulations is backpassed to all relevant nodes in the tree via the backpropagation stage, with their values updated.

[Back to top](#table-of-contents)

### Solved Challenges

One thing that needs to be considered is the balance of search depth and time constraints. Since MCTS requires simulation to evaluate the merits and demerits of each action, the balance between the number of simulations and the time limit is particularly important. Like Minimax, we set a parameter, SIMULATION_DEPTH, to control the maximum depth of each simulation, so as not to run infinite simulations out of time limits. 

In addition, in order to find the best decision in a limited time, we use the UCT formula in the selection phase to balance the exploration and development of nodes, so that the algorithm can quickly find a good path in a short time. We also used a similar evaluation function to Minimax, which calculated the current score difference between the player and the opponent. Finally, we will save the search tree from the first preprocessing so that it can be called directly in later actions when their time is more limited.

[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  

- Adaptive decision making: MCTS adaptively explores different sequences of actions, unlike Minimax, which may require completely traversing every part of the tree. Through simulation, MCTS can find better paths in real decisions, especially in complex state spaces. 

- Optimized search by UCT formulas: With UCT formulas, it is possible to balance exploring new actions with developing existing high-value actions in our search, thus expanding the tree more efficiently.

- Flexibility of stochastic simulation: In simulation phase, MCTS can randomly select actions to simulate, and this randomness makes the algorithm perform well in complex and uncertain environments and adapt to different game changes.



#### *Disadvantages*

- Simulation dependent: The performance of MCTS depends on the number of simulations. When time is tight or the number of searches is insufficient, MCTS may not be able to find a good solution. Especially starting from the second action, the time limit is only for a second, the number of simulations is far from enough to cover the potential good moves.

- Pure exploratory: While MCTS combines search and random simulation, it does not have the self-learning ability of some reinforcement algorithms to gradually improve strategy over the long game.

- Uncertainty: MCTS relies on random simulations, which can result in different decision outcomes from each run. While it performs better on average, its randomness can somehow lead to unstable decisions.


[Back to top](#table-of-contents)

### Future improvements  

- Adaptive simulation depth: Current MCTS uses a fixed simulation depth parameter, SIMULATION_DEPTH. In future, this value can be dynamically adjusted for different stages of the game. For example, depth can be increased later in the game, when decisions have a greater impact on the end result. Early in the game, shallow simulations can be used to traverse more possibilities faster.

- Priority expansion of key nodes: When the time limit is short, a heuristic can be used to prioritize nodes, or directly expand those branches that have had higher returns in the past based on the results of the last round of search. This reduces the search for invalid branches and increases efficiency by focusing more computing resources on those parts that are likely to yield the best action.

- Offline precomputation: Run the full MCTS search tree locally in advance, and take advantage of the already built tree directly during the actual game. In the real game, the existing tree can be directly queried based on the current game state and past actions to pick the best action.


[Back to top](#table-of-contents)