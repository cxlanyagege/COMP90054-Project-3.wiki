- Objective: evaluate and compare the performance of Greedy, MCTS, and Minimax agents in Azul
- Methods: running three agents against each other, and evaluating their performance

---

### Experiment 1 - Greedy vs MCTS

Our first comparison is made between the Greedy search and Monte Carlo Tree Search (MCTS) techniques. Greedy search offers simplicity and speed, focusing on immediate gains, which makes it computationally efficient and suitable under strict time constraints. However, it lacks long-term planning and strategic foresight. On the other hand, MCTS balances exploration and exploitation through simulations, enabling adaptive decision-making in uncertain environments. While MCTS has the potential to be more robust in handling complex decision spaces, it is computationally intensive and depends heavily on the number of simulations, which can be challenging under tight time constraints.

<img src="img/GvsMCTS.png" alt="Experiment 1 Result" width="50%"/>

#### Results：

As we have predicted, greedy search’s performance is way better than MCTS in Azul. It both earns higher scores and gets a 100% chance of winning. 

#### Analysis: 

The above indicates the raw results of Greedy heuristic to MCTs, clearly indicating greedy algorithm out performed MCT. The stark difference in scores between Greedy and MCTS is likely due to the computational limitations imposed by the one-second time constraint per move in Azul. MCTS, which relies on random simulations to evaluate future game states, struggled to find optimal actions within the limited timeframe. As a result, it was unable to explore the game tree deeply enough to make effective decisions, leading to poor performance.

---

### Experiment 2 - Greedy vs Minimax (only with alpha-beta pruning)

For this comparison, the usage of game theory is adapted into the Greedy algorithm. Essentially, Minimax can be seen as an extension of the Greedy approach, where it doesn't just focus on maximizing immediate gains but also considers the potential actions of the opponent. In this sense, Minimax is a "smarter" Greedy algorithm, simulating not only the agent's best move but also anticipating how the opponent might respond, thereby attempting to minimize the potential downsides of its own moves. By incorporating a search depth and evaluating future states, Minimax aims to provide a more strategic and balanced approach compared to the pure immediate focus of Greedy.

<img src="img/GvsMinimaxI.png" alt="Experiment 2 Result" width="50%"/>

#### Results：

Compared with the initial implementation of our Minimax, greedy search gets a winning rate of 35%, while Minimax holds the other 62%. Although the winning rate is higher in the latter, their average scores are quite similar, where greedy gets a mark of 35.56, and Minimax gets 43.61. 

#### Analysis: 

These results show that Minimax performed better overall than Greedy, with a higher average score and win rate. The Minimax approach takes into consideration both immediate and future consequences of actions, providing a more strategic outlook compared to the purely short-term focus of the Greedy approach. However, the win rate difference suggests that Greedy still remained competitive in some scenarios, particularly when Minimax might have overestimated the importance of future gains or failed to accurately predict the opponent's responses.

---

### Experiment 3 - Minimax (only with alpha-beta pruning) vs **Minimax (with alpha-beta pruning & action pruning in prior)**

For this comparison, several enhancements were made to the basic Minimax algorithm with alpha-beta pruning. The most significant improvement was incorporating action sorting and selective pruning to determine which actions should be explored more deeply, given our strict one-second time constraint per turn. This enhancement aims to maximize computational efficiency by prioritizing promising actions while ignoring those less likely to yield beneficial outcomes.

The final version of Minimax also featured a dynamic depth adjustment mechanism, working together with iterative deepening, to ensure full use of time and deeper exploration when fewer actions were available. While the selection of the action is threshold at the most advanced 7 actions (obtained from experiments out of time), this selective nature could cause some great actions to be pruned incorrectly. But overall, it still gives us a huge improvement compared to the previous versions.

<img src="img/MinimaxIvsMinimaxF.png" alt="Experiment 3 Result" width="50%"/>

#### Results：

The final version of our Minimax algorithm has both a dominating winning rate and a higher average score compared to our initial implementation. 

#### Analysis: 

This is an additional experiment we have done between our very first Minimax implementation with the final one, to see exactly how much the algorithm has gotten improved through the way. From the result, we can see that the final version shows a huge improvement, both in average score and winning rate. This largely benefits from our more refined actions preprocessing mechanism, and also a more dynamic balance between time and depth. 

---

### Confirmation of final result

Below are confirmations of the final Minimax (with alpha-beta pruning & action pruning in prior), providing evidence that each iteration was not merely intended to address the previous change.

### Experiment 4 - Greedy vs Minimax (with alpha-beta pruning & action pruning in prior)

<img src="img/GvsMinimaxF.png" alt="Experiment 4 Result" width="50%"/>

#### Results：

Compared with the final version of our Minimax, greedy search’s winning rate drops to 9%, while Minimax rises to 91%. The gap between their average score has also increased, where greedy now gets only 31.56 and Minimax gets 52.88, which aligns with our hypothesis. This confirms that our iterative process was well-founded, with each step systematically refining the algorithm rather than merely reacting to prior outcomes.

### Experiment 5 - MCTS vs Minimax (with alpha-beta pruning & action pruning in prior)

<img src="img/MCTSvsMinimaxF.png" alt="Experiment 5 Result" width="50%"/>

#### Results：

The result of “MCTS vs Minimax (final)” aligns with “Greedy vs MCTS,” where Minimax achieves a 100% winning rate and demonstrates a significant score difference between the two agents. This further validates that our iterative improvements were effective, focusing on systematic refinement rather than merely addressing previous outcomes.

---

### Tournaments - Minimax (with alpha-beta pruning & action pruning in prior)

<img src="img/Tournament.png" alt="Experiment 6 Result" width="50%"/>

#### Results：

We got a pretty high ranking in the top 10 of all tournaments, with an ELO mark of 11800+. At the same time, with the Minimax version we finally submitted, we also got more wins than losses.
