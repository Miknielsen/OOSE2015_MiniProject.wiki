# Examples of key parts of the code

Key elements of the code that allows others modify the game as they wish.

## Player

```Java

```
## Ball

```Java
public void createBall(Graphics g) {  
	g.drawOval(coordX, coordY, ballWidth, ballHeight);  
	g.fillOval(coordX, coordY, ballWidth, ballHeight);  
}
```

## Bricks
```Java
    public Brick(Graphics g, int xPos, int yPos){
            g.drawRect(xPos,yPos, length, height);

            g_xPos = xPos;
            g_yPos = yPos;
    }
```

## Collision Detection

```Java
for (int k = 0; k<matrixY; k++) {
        for (int j = 0; j < matrixX; j++) {
                if(ball.getYcoord() >= brick[k][j].getYpos() - 3 &&
                   ball.getYcoord() <= brick[k][j].getYpos() + 3 &&
            	   ball.getXcoord() >= brick[k][j].getXpos() - 3 &&
            	   ball.getXcoord() <= brick[k][j].getXpos() + brick[k][j].getLength() +3) { 			
                        ball.changeYdirection();
                        System.out.println("TOP");
                        brick[k][j].setXpos(655);
                        brick[k][j].setYpos(725);
                } else if (...)

        }
}
```
