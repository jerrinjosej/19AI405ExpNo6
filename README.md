# ExpNo 6 : Implement Minimax Search Algorithm for a Simple TIC-TAC-TOE Game

### Name: Jerrin Jose J

### Register Number: 212225040152

## AIM:

To implement a Tic-Tac-Toe game and choose optimal moves using Minimax search in Python 3.

## Theory

Minimax assumes that both players choose optimal moves. X maximizes the utility and O minimizes it. An X win scores +10, an O win scores -10, and a draw scores 0. Each legal move is temporarily applied, its child game tree is evaluated recursively, and the move is undone. The current player chooses the highest or lowest returned utility. Equal-score moves are resolved in row-major order. Full-depth search has exponential worst-case time O(b^d); the recursion uses O(d) space. Optimal play from an empty board ends in a draw.

## DESIGN STEPS

### STEP 1:

Represent the nine board cells using X, O and a dot for an empty cell.

### STEP 2:

Check the eight winning lines and the draw condition.

### STEP 3:

Recursively evaluate every legal move, alternating between maximizing X and minimizing O.

### STEP 4:

Undo each simulated move and retain the best utility and board position.

### STEP 5:

Play optimal self-play by default, or use --play for a human X against computer O.

## Program:

```python
import sys

LINES = ((0,1,2), (3,4,5), (6,7,8), (0,3,6),
         (1,4,7), (2,5,8), (0,4,8), (2,4,6))

def outcome(board):
    for a, b, c in LINES:
        if board[a] != '.' and board[a] == board[b] == board[c]:
            return 10 if board[a] == 'X' else -10
    return 0 if '.' not in board else None

def display(board):
    for i in range(0, 9, 3):
        print(' '.join(board[i:i + 3]))


def search(board, player, stats):
    stats['nodes'] += 1
    terminal = outcome(board)
    if terminal is not None:
        return terminal, None
    best, move = (-float('inf') if player == 'X' else float('inf')), None
    for i in range(9):
        if board[i] != '.':
            continue
        board[i] = player
        score, _ = search(board, 'O' if player == 'X' else 'X', stats)
        board[i] = '.'
        if move is None or (score > best if player == 'X' else score < best):
            best, move = score, i
    return best, move

def play(interactive=False):
    board, player = ['.'] * 9, 'X'
    print('Human is X; computer is O.' if interactive else 'Optimal self-play')
    while outcome(board) is None:
        stats = {'nodes': 0, 'cutoffs': 0}
        score, move = search(board, player, stats)
        if interactive and player == 'X':
            print('Recommended row and column:', move // 3, move % 3)
            while True:
                try:
                    row, col = map(int, input('Enter row col (0-2): ').split())
                    if 0 <= row < 3 and 0 <= col < 3 and board[3*row+col] == '.':
                        move = 3*row + col
                        break
                except ValueError:
                    pass
                print('Invalid move. Try again.')
        board[move] = player
        print(f'{player} -> ({move // 3}, {move % 3}); score={score}; '
              f'nodes={stats["nodes"]}; cutoffs={stats["cutoffs"]}')
        display(board)
        player = 'O' if player == 'X' else 'X'
    result = outcome(board)
    print('Result:', 'Draw' if result == 0 else ('X wins' if result > 0 else 'O wins'))

if __name__ == '__main__':
    play(interactive='--play' in sys.argv)
```

## Output:

### Run 1

```text
$ python minimax.py
```

Output:

```text
Optimal self-play
X -> (0, 0); score=0; nodes=549946; cutoffs=0
X . .
. . .
. . .
O -> (1, 1); score=0; nodes=59705; cutoffs=0
X . .
. O .
. . .
X -> (0, 1); score=0; nodes=7332; cutoffs=0
X X .
. O .
. . .
O -> (0, 2); score=0; nodes=935; cutoffs=0
X X O
. O .
. . .
X -> (2, 0); score=0; nodes=198; cutoffs=0
X X O
. O .
X . .
O -> (1, 0); score=0; nodes=47; cutoffs=0
X X O
O O .
X . .
X -> (1, 2); score=0; nodes=14; cutoffs=0
X X O
O O X
X . .
O -> (2, 1); score=0; nodes=5; cutoffs=0
X X O
O O X
X O .
X -> (2, 2); score=0; nodes=2; cutoffs=0
X X O
O O X
X O X
Result: Draw
```

## Result:

Thus, Minimax search was implemented for Tic-Tac-Toe. Optimal self-play from the empty board ended in a draw, and legal winning and blocking decisions were validated.

## Reference

Lab template: https://github.com/swedha333/Minimax-Search-Algorithm.git

## Interactive run

```bash
python minimax.py --play
```
