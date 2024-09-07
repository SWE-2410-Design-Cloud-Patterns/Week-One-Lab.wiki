
## The First Six Steps
The following steps add king pieces to the game. All changes in this lab should be to the file ```Piece.java```.
- [x] Identify the place in the code where the type of piece is defined.
- [x] Add a boolean at that place to track whether a piece is a “king”.
- [x] Add an optional parameter to the Piece constructor that allows clients to create pieces as kings from the start. By default, pieces are not kings. As you do this, keep the DRY principle in mind!
- [x] Identify the place in the code where it determines that a black piece has reached the last row of the board.
- [x] Modify this code to identify when a red piece has reached the last row as it moves in the opposite direction across the board.
- [x] When a piece reaches one of these positions, update the piece’s state to indicate it now represents a king.

### Solution to First Six Steps
The following solutions are listed below here for the steps that are listed above. These are changes in ```Piece.java```
1. Identify the place in the code where the type of piece is defined:
```
    public enum Type {
        RED, BLACK
    }
    private final Type type;
```
2. Add a boolean at that place to track whether a piece is a “king”.
```
    private boolean isKing;
```
3. Add an optional parameter to the Piece constructor that allows clients to create pieces as kings from the start. By default, pieces are not kings. As you do this, keep the DRY principle in mind!
```
    public Piece(Type type, int x, int y, boolean isKing) {
        this.type = type;
        this.x = x;
        this.y = y;
        this.isKing = isKing;
        ellipse = createEllipse();
        kingEllipse = createEllipse();
        kingEllipse.setVisible(false);
        reposition();
        BoardController.getSquare(x, y).placePiece(this);

    }
```
4. Identify the place in the code where it determines that a black piece has reached the last row of the board.
```
    private void move(Square square) {
        BoardController.getSquare(x, y).removePiece();
        placeOnSquare(square);
        BoardController.switchTurns();
        setActive(false);

        if(type.equals(Type.BLACK) && y == 0) {
            this.isKing = true;
            kingEllipse.setVisible(true);
            BoardController.setMessage("The Black Piece is now a King");
        } else if(type.equals(Type.RED) && y == 5) {
            this.isKing = true;
            kingEllipse.setVisible(true);
            BoardController.setMessage("The Red Piece is now a King");
        }
    }
```

5. Modify this code to identify when a red piece has reached the last row as it moves in the opposite direction across the board.
```
else if(type.equals(Type.RED) && y == 5) {
            this.isKing = true;
            kingEllipse.setVisible(true);
            BoardController.setMessage("The Red Piece is now a King");
       }
```

6. When a piece reaches one of these positions, update the piece’s state to indicate it now represents a king.
```
        if(type.equals(Type.BLACK) && y == 0) {
            this.isKing = true;
            kingEllipse.setVisible(true);
            BoardController.setMessage("The Black Piece is now a King");
        } else if(type.equals(Type.RED) && y == 5) {
            this.isKing = true;
            kingEllipse.setVisible(true);
            BoardController.setMessage("The Red Piece is now a King");
        }
```
