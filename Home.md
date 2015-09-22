#####How is the example below a Model of a chessboard?
 ```
   var board = [ 
     ['R','N','B','Q','K','B','N','R'],
     ['P','P','P','P','P','P','P','P'],
     [' ',' ',' ',' ',' ',' ',' ',' '],
     [' ',' ',' ',' ',' ',' ',' ',' '],
     [' ',' ',' ',' ',' ',' ',' ',' '],
     [' ',' ',' ',' ',' ',' ',' ',' '],
     ['p','p','p','p','p','p','p','p'],
     ['r','n','b','q','k','b','n','r'] ];

  console.log(board.join('\n') + '\n\n');

  // Move King's Pawn forward 2
  board[4][4] = board[6][4];
  board[6][4] = ' ';
  console.log(board.join('\n'));
```
 * There are 64 positions like on a regular chess game board. 

#####What are the representations of the pieces?

* Each letter is a representation of a chess piece. 

#####What attributes of the pieces are represented?
* each chess piece is a `string` 

#####What attributes of the board are represented?
* 

#####How are moves recorded on the board?
*

#####What should happen when a piece is captured?
* 
