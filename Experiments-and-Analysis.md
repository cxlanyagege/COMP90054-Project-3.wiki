- Objective: evaluate and compare the performance of Greedy, MCTS, and Minimax agents in Azul
- Methods: running three agents against each other, and evaluating their performance

---

### Experiment 1 - Greedy vs MCTS

<img src="img/GvsMCTS.png" alt="Experiment 1 Result" width="50%"/>

#### Results：

#### Analysis: 

---

### Experiment 2 - Greedy vs Minimax (only with alpha-beta pruning)

<img src="img/GvsMinimaxI.png" alt="Experiment 2 Result" width="50%"/>

#### Results：

#### Analysis: 

---

### Experiment 3 - Minimax (only with alpha-beta pruning) vs **Minimax (with alpha-beta pruning & action pruning in prior)**

<img src="img/MinimaxIvsMinimaxF.png" alt="Experiment 3 Result" width="50%"/>

#### Results：

#### Analysis: 

---

### Confirmation of final result

Below are confirmations of the final Minimax (with alpha-beta pruning & action pruning in prior), providing evidence that each iteration was not merely intended to address the previous change.

### Experiment 4 - Greedy vs Minimax (with alpha-beta pruning & action pruning in prior)

<img src="img/GvsMinimaxF.png" alt="Experiment 4 Result" width="50%"/>

#### Results：

### Experiment 5 - MCTS vs Minimax (with alpha-beta pruning & action pruning in prior)

<img src="img/MCTSvsMinimaxF.png" alt="Experiment 5 Result" width="50%"/>

#### Results：

---

### Tournaments - Minimax (with alpha-beta pruning & action pruning in prior)

<img src="img/Tournament.png" alt="Experiment 6 Result" width="50%"/>

#### Results：
