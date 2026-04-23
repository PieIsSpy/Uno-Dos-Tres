# Uno Dos Tres
Uno Dos Tres was a project that implements the mathematical notation of the game's mechanics.

### Mechanics
There are 3 players in the game: Uno, Dos and Tres. Uno and Tres tries to get to the winning condition, while Dos removes Uno's or Dos' marks. Whoever gets to the winning condition first wins. However, if there are no more spaces available and there are no player with a winning condition, then Dos wins.

#### Winning Condition
Uno or Tres must be able to line up 4 markings of their own, either horizontally or diagonally, in at least one of these ways:

##### Horizontal
```
-------------------------       -------------------------
|  x  |  x  |  x  |  x  |       |  0  |  0  |  0  |  0  |
-------------------------       -------------------------
|  0  |  0  |  0  |  0  |       |  0  |  0  |  0  |  0  |
-------------------------   or  -------------------------
|  0  |  0  |  0  |  0  |       |  0  |  0  |  0  |  0  |
-------------------------       -------------------------
|  0  |  0  |  0  |  0  |       |  x  |  x  |  x  |  x  |
-------------------------       -------------------------
```

##### Diagonal
```
-------------------------       -------------------------
|  x  |  0  |  0  |  0  |       |  0  |  0  |  0  |  x  |
-------------------------       -------------------------
|  0  |  x  |  0  |  0  |       |  0  |  0  |  x  |  0  |
-------------------------   or  -------------------------
|  0  |  0  |  x  |  0  |       |  0  |  x  |  0  |  0  |
-------------------------       -------------------------
|  0  |  0  |  0  |  x  |       |  x  |  0  |  0  |  0  |
-------------------------       -------------------------
```

### Prerequisites
In order to be able to run this program, you will need to install `Java JDK` (minimum version: version 8)

### Compiling
To compile the project, run:
```
javac DSTRU.java
```

### Running
To run the project, run:
```
java DSTRU
```