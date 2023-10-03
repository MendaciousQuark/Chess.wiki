# Chess Engine Progress Report

## Current Features

### Piece Object

- Each chess piece is represented as an object.
- Pieces can find their own legal moves based on the game state.
- Pieces can be pinned by opposing pieces.

### Game State Control

- The game state is managed by the `Game` and `Board` classes.
- The UI, while functional, is not optimized for user experience.

### Human vs. Human Play

- Two human players can play against each other.
- The game tracks checkmate and check conditions.

### En Passant (In Progress)

- Logic for en passant moves has been added.
- However, the game does not yet track which pawns are eligible for en passant capture.
  
## Upcoming Features

### En Passant Tracking

- The next step is to enhance the `Game` class to track and mark pawns as eligible for en passant capture.
- This will make en passant moves functional in the game.

### Board Evaluation

- Implement a more sophisticated board evaluation method.
- The current evaluation method is basic, and there is room for improvement.

### Parallel Processing

- Utilize parallel processing to efficiently generate and evaluate potential moves.
- This will enhance the engine's ability to analyze positions and make decisions.

## Future Plans

- Continue refining the user interface for a better user experience.
- Implement additional chess rules and special moves.
- Optimize the engine's performance and memory usage.
- Explore more advanced artificial intelligence techniques for improved gameplay.

Please stay tuned for further updates as we continue to develop and improve our chess engine.
