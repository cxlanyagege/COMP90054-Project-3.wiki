# Analysis of the problem

- The Azul game problem is fully observable. In this game, all players are considered to view the full state of the game at each point in time. In any instance, all tiles are visible to all players wherever they are. There are no variables that hide information from view or states that are not known at a given time. Consequently, all players perceive the action available and the consequences at each stage of the game.

- The Azul involves both deterministic and stochastic elements. Within each round, the game can be seen as deterministic because once the tiles are displayed in the factories and the center at the beginning, the result of any player’s next action is determined by the game rules. Once the action is made, there is no randomness in the outcome of the move. In this game, however, there are also some stochastic aspects between rounds: at each beginning of the rounds, tiles that are drawn for filling the factories are random. This contributes to the uncertainty in the game since players cannot be fully assured how the tiles would distribute in the next round.

- The Azul is non-episodic. This means that every action the player makes has an impact on subsequent turns. For example, choosing a specific color of tile will not only affect the score of the current round, but also affect the future wall building strategy. Therefore, when designing agents, the long-term consequences of current actions must be considered.

- The Azul is a static environment. Since in each player's turn, the game state and its environment do not change with the natural time, unless the corresponding player selects the tile and completes the operation. Therefore, the game state does not automatically change while the agent is thinking.

- The Azul is considered as discrete where the actions in the game are finite and discrete. Each round players can select a specific color of tiles from a factory or public area and place them in a certain position on the wall panel. This means that the player has a discrete set of actions.
