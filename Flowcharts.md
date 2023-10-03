# Flowcharts

In the chess engine, the process of generating legal moves for each piece is a crucial aspect of gameplay. This flowchart outlines the steps involved in this general move-generation process:

![Move Finding Flowchart](https://github.com/MendaciousQuark/Chess/assets/123955625/c06d4baf-ebed-4972-9be7-5a953769b7b9)

## Flowchart Description

1. **Start**: The process begins here.

2. **Find Moves**: Find the moves the piece can do (ignore any abnormal states).

3. **Check if the Piece is Pinned**: If the piece is pinned, it is forced to consider if a move maintains the pin or gets rid of it - the pin can not be ignored.

4. **Check if the Piece's King is in Check**: If the king is in check, only moves that block the attack or get rid of the checking piece may remain.

5. **End**: The process concludes.

# Simplified Game Process

Our chess engine follows a simplified game process to allow two human players to enjoy a game of chess. This flowchart illustrates the key steps in this process:

![Simplified game Process](https://github.com/MendaciousQuark/Chess/assets/123955625/bee4de7b-7a63-46af-8d93-60f9bd95cd10)

## Flowchart Description

1. **Start**: The game process begins here (this is for a two-player game).

2. **Display**: Show the board to the players.

3. **Player Move**: Allow the current player to make a move on the board.

4. **Check for Check**: Determine whether the move led to check

5. **Check for Checkmate**: Check if the opponent is in checkmate.

6. **Check for Stalemate**: Check if the game has ended in a stalemate.

8. **Repeat**: Continue the game loop until it ends.

9. **End**: The game process concludes.

These flowcharts provide a visual representation of how our chess engine handles move generation and the overall game process. They serve as essential reference points for understanding the logic and flow of the game.
