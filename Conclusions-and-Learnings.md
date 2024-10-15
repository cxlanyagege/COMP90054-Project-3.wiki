

## Conclusions and Learnings

#### Justification for Selection of Minimax

Throughout the development process, we explored several decision-making approaches, including Greedy Search, Monte Carlo Tree Search (MCTS), and Minimax enhanced with Alpha-Beta pruning. Each approach had its strengths and limitations, which guided our final decision to adopt Minimax as the primary algorithm for the game.

The Greedy algorithm provided a simple and computationally efficient method for maximizing immediate gains, showcasing its effectiveness when strict computational limits exist. However, since it is not considering any long-term planning, it is vulnerable in scenarios that require forward-looking strategies. 

Our exploration into MCTS introduced a level of adaptability and stochasticity that enhanced our agent’s performance in uncertain situations. The balance of exploration and exploitation provided better overall decision quality in many complex scenarios. However, it is highly dependent on the number of simulations, which is restricted by the time limit. 

The Minimax approach, updated based on the greedy approach, provided a robust game-theoretic strategy. By simulating both the agent’s and the opponent’s actions, Minimax effectively explores future game states, ensuring that decisions are made considering both immediate and long-term consequences. By incorporating Alpha-Beta pruning, Minimax achieves considerable depth in its search tree, allowing the agent to assess a wide range of possibilities while maintaining computational efficiency. Using iterative deepening and dynamic depth adjustment further enhance its adaptability. Pruning irrelevant branches and adjusting depth based on time constraints dynamically ensure that Minimax efficiently navigates complex decision spaces within Azul’s round–based framework. Therefore, Minimax, with the best performance, is selected to be our final technique. 


#### Key Learnings
- Balancing Short-Term and Long-Term Gains: One of the critical insights gained was the trade-off between short-term computational efficiency and long-term strategic planning. Greedy Search prioritized speed, whereas MCTS offered longer-term strategies and Minimax well balanced both, demonstrating the importance of balancing between these approaches based on the stage of the game.
- Adaptability in Decision-Making: Both MCTS and dynamic depth adjustments in Minimax enabled the agent to handle different scenarios effectively, implying the importance of flexibility in strategic planning, especially under constraints such as limited time and unpredictable tile distributions.
- Optimization Techniques for Efficiency: Implementing techniques like Alpha-Beta pruning and utilizing preprocessing time showed us how optimization can expand the effective depth of search. Learning to manage these optimizations under constraints effectively was crucial in Azul's complex state space.



In conclusion, our exploration of Greedy, MCTS, and Minimax with Alpha-Beta pruning highlighted the critical balance between computational efficiency and strategic planning in game decision-making. While Greedy Search was fast but short-sighted, and MCTS with adaptability, Minimax provided the robust and optimal balance. Dynamic depth adjustments further enhanced efficiency. This project offered us key insights into balancing immediate and long-term strategies, optimizing performance under time constraints, and adapting to complex game dynamics.
