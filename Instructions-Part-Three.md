
## The Last Six Steps
The following steps add king pieces to the game. All changes in this lab should be to the file ```Piece.java```.
 - [x] Identify the place in the code where it determines if an ordinary move is valid.
 - [x] Update this code to work for kings; that is, so that kings can move diagonally towards either side.
 - [x] Identify the place in the code where it determines if a capture move is valid.
 - [x] Update this code to work for kings. As for regular pieces, a king must jump a piece (on the diagonal) to capture it, but the jump can be towards either side of the board.
 - [x] Identify the place in the code where a piece is visually removed from the board.
 - [x] Update this code to work for kings; both ellipses need to be removed when a king is captured.

### Solution to Last Six Steps
The following solutions are listed below here for the steps that are listed above. These are changes in ```Piece.java```.
1. Identify the place in the code where it determines if an ordinary move is valid.
```
    public boolean isValidOrdinaryMove(Square square) {
        if(isKing) {
            return Math.abs(square.getY() - y) == 1 &&
                    Math.abs(square.getX() - x) == 1;
        }
        if(type.equals(Type.BLACK)) {
            return (square.getY() == y - 1 &&
                    Math.abs(square.getX()-x) == 1);
        } else if(type.equals(Type.RED)){
            return (square.getY() == y + 1 &&
                    Math.abs(square.getX()-x) == 1);
        } else {
            throw new IllegalStateException("This piece has an unknown type:"+type);
        }
    }
```

2. Update this code to work for kings; that is, so that kings can move diagonally towards either side.
```
        if(isKing) {
            return Math.abs(square.getY() - y) == 1 &&
                    Math.abs(square.getX() - x) == 1;
        
```

3. Identify the place in the code where it determines if a capture move is valid.
```
    private boolean isValidCapture(Square square) {
        return getCapturedPiece(square) != null;
    }
```

4. Update this code to work for kings. As for regular pieces, a king must jump a piece (on the diagonal) to capture it, but the jump can be towards either side of the board.
```
if(isKing) {
            if(square.getY() == y - 2 && Math.abs(square.getX() - x) == 2 || square.getY() == y + 2 &&
                    Math.abs(square.getX() - x) == 2) {
                return getMiddlePiece(square);
            }
```

5. Identify the place in the code where a piece is visually removed from the board.
```
    public void removeSelf() {
        BoardController.getSquare(x,y).removePiece();
        BoardController.removeChild(ellipse);
        BoardController.removeChild(kingEllipse);
    }
```

6.  Update this code to work for kings; both ellipses need to be removed when a king is captured.
```
BoardController.removeChild(kingEllipse);
```