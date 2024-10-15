# AI Method 3 - Minimax (Game Theoretic)

# Table of Contents
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)
 
### Motivation  

For this project, we chose to implement the Minimax algorithm enhanced with Alpha-Beta pruning, dynamic deepening, and actions preprocessing to improve computational efficiency and performance. The main reason for choosing this method is its ability to simulate optimal decision-making in a competitive environment, such as Azul, by considering both our own agent’s and the opponent’s actions. By including Alpha-Beta pruning, our program could explore fewer nodes in the game tree, running deeper simulations within the one-second time limit. This model was implemented on top of the greedy search algorithm (section 2.2) to evaluate its potential future improvements such as the opponent score consideration(Game Theoretic) & lookahead mechanism simulation (pruning).

[Back to top](#table-of-contents)

### Application  

We applied the Minimax algorithm in each turn of the game to determine the best possible move for our agent. The agent would first sort the successor actions using the utility score generated from evaluation in descending order. Then, it will prune the implausible actions which may lead to additional penalties or result in a poor placement schema. After doing the above preprocessing, the agent then starts to evaluate possible future game states by simulating different sequences of actions, maximizing our own score while trying to minimize the opponent’s. The dynamic depth adjustment corporates with iterative deepening, ensures that we reach as deep as we could when fewer actions are available within the computation time constraint. This allows for more thorough evaluation for more accurate decision-making in the competition. 

[Back to top](#table-of-contents)

### Solved Challenges

One of the main challenges we faced was balancing the depth to explore and performance, especially in the early game stages where the state space was large. We implemented a dynamic depth adjustment function to address this, by setting the search depth based on the number of available actions. If there are more times available, iterative deepening will be involved to perform a deeper search through the successor actions. Moreover, action pruning and Alpha-Beta pruning effectively reduces the number of branches we need to evaluate, as it eliminates the branches that cannot possibly influence the final decision, allowing us to focus only on the most promising moves. This speeds up the decision-making process without bringing down accuracy. 

We also found out that the score-calculation functions provided in other files do not account for bonuses triggered by having complete rows, columns and sets. To solve this, we designed the evaluation function to include these bonuses, by checking if there are complete rows, columns or sets that would add a bonus to the score, giving our agent a more accurate sight of the game’s future outcomes. 

[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  

- Dynamic Depth with deepening: by dynamically adjusting the depth based on the number of available actions, our agent efficiently handles large search spaces in early game stages, while exploring deeper in later stages where action options are fewer. In conjunction with the iterative deepening, our agent will squeeze out the full time limit to give the best choice of action.

- Actions Preprocessing: The preprocessing of actions mainly includes sorting and pruning. We sort the existing actions in descending order based on the utility score given by the evaluation function. If the number of them exceeds a certain threshold, we'll prune them based on how much they add to the game and keep the good ones.

- Alpha-Beta Pruning: this reduces the time complexity, enabling the agent to search deeper in the more useful branch of the decision tree by pruning irrelevant branches. 

- Thorough and comprehensive evaluation function: taking into consideration the bonuses like completed rows, columns, and sets in the evaluation function helps improve the accuracy of our agent’s decisions. This is particularly helpful in scenarios where these bonuses could significantly affect the game’s outcome. 


#### *Disadvantages*

- Simplicity: Minimax is relatively simple as it only relies on basic simulation and evaluation of game states to adapt to more complex or unpredictable strategies. The algorithm does not incorporate learning or adaptive techniques, which is somewhat limiting the performance. 

- Time constraints and search depth: since we adjust the depth dynamically, there may be scenarios where deeper game tree exploration could have provided better long-term outcomes but was constrained by the time limit. 

[Back to top](#table-of-contents)

### Future improvements  

- Transposition table: In order to make full use of the 15-second preprocessing time during the first action, the minimax search algorithm can be run in advance at a much higher depth, and then store the corresponding board states in the form of a transposition table. Therefore, in future actions, the agent can directly compare and use previous expanded solutions and results from the pre-run, so as to further save comprehensive time.

[Back to top](#table-of-contents)