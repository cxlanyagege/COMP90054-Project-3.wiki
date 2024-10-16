## Justification for Selection of Minimax

Throughout the development process, we explored several decision-making approaches, including Greedy Search, Monte Carlo Tree Search (MCTS), and Minimax enhanced with Alpha-Beta pruning. Each approach had its strengths and limitations, which guided our final decision to adopt Minimax as the primary algorithm for the game.

The Greedy algorithm yielded a solution that was simple and computationally efficient, realizing maximum immediate gains. This is arguably effective in cases when strict computational limits apply. Being so, it does not consider any sort of long-term planning; hence, it may be vulnerable in scenarios which demand forward-looking strategies.

Our exploration into MCTS introduced a level of adaptability and stochasticity that enhanced our agent’s performance in uncertain situations. The balance of exploration and exploitation provided better overall decision quality in many complex scenarios. However, it is highly dependent on the number of simulations, which is restricted by the time limit. 

The Minimax approach, updated based on the greedy approach, provided a robust game-theoretic strategy. By simulating both the agent’s and the opponent’s actions, Minimax effectively explores future game states, ensuring that decisions are made considering both immediate and long-term consequences. By incorporating Alpha-Beta pruning, Minimax achieves considerable depth in its search tree, allowing the agent to assess a wide range of possibilities while maintaining computational efficiency. Using iterative deepening and dynamic depth adjustment further enhance its adaptability. Pruning irrelevant branches and adjusting depth based on time constraints dynamically ensure that Minimax efficiently navigates complex decision spaces within Azul’s round–based framework. Therefore, Minimax, with the best performance, is selected to be our final technique. 

## Key Learnings

- Balancing Short-Term and Long-Term Gains: One of the critical insights gained was an understanding and realization of the trade-off between the demand for computational efficiency in the short term versus long-term strategic planning. While Greedy Search was speed-oriented, MCTS provided longer-term strategies, and Minimax balanced both quite well, showing the need to balance both based on the stage of the game.

- Adaptability in Decision-Making: The application of MCTS and dynamic depth adjustments in Minimax allowed the agent to act properly in different situations, which at least assumed flexibility within strategic reasoning, especially under such limiting conditions as limited time and unpredictability of tile distribution.

- Optimization Techniques for Efficiency: We have seen, from techniques like Alpha-Beta pruning to the use of preprocessing time, how optimization can increase the effective depth of search. Constrained optimization was a key ingredient in the complex state space of Azul.

In conclusion, the important balance, which is the calculative efficiency versus confidence in planning a move in strategy, was amplified during the research of our study by Greedy, MCTS, and Minimax with Alpha-Beta pruning. Now, while the Greedy Search was fast but myopic and MCTS was adaptive, Minimax provided the optimal balance in a very robust manner. Dynamic depth adjustments went on further to enhance efficiency. The key insights this project provided to us included immediate strategy balancing with long-term strategy, optimizing performance under time constraints, and adapting to complex game dynamics. 
