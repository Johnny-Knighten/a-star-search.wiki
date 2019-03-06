```java
public class Maze extends AbstractAStarNode<int[]> {

    @Override
    public List<AbstractAStarNode> getSuccessors() {
        return null;
    }

    @Override
    public double distFromParent() {
        return 0;
    }

    @Override
    public int hashCode() {
        return 0;
    }

    @Override
    public boolean equals(Object otherMaze) {
        return false;
    }

    @Override
    public String toString() {
        return null;
    }

}
```


```java
private int currentRow;
private int currentCol;
private int[][] maze;
private int numberOfRows;
private int numberOfCols;

public Maze(int[][] maze, int currentRow, int currentCol) {
    this.maze = maze;
    this.currentRow = currentRow;
    this.currentCol = currentCol;

    this.setState(new int[]{currentRow, currentCol});

    this.numberOfRows = maze.length;
    this.numberOfCols = maze[0].length; // Assuming No Jagged Arrays
}

public Maze(int[][] maze, int currentRow, int currentCol, Maze parentMaze) {
    this(maze, currentRow, currentCol);
    this.setParent(parentMaze);
}

public int[][] getMaze() {
    return this.maze;
}

public int getNumberOfRows() {
    return this.numberOfRows;
}

public int getNumberOfCols() {
    return this.numberOfCols;
}
```

```java
@Override
public List<AbstractAStarNode> getSuccessors() {
    List<AbstractAStarNode> possibleMoves = new ArrayList<>();

    // Move Up
    if(this.currentRow - 1 >= 0 && this.maze[this.currentRow - 1][this.currentCol] != 0)
        possibleMoves.add(new Maze(this.maze, this.currentRow - 1, this.currentCol, this));

    // Move Down
    if(this.currentRow + 1 < numberOfRows && this.maze[this.currentRow + 1][this.currentCol] != 0)
        possibleMoves.add(new Maze(this.maze, this.currentRow + 1, this.currentCol, this));

    // Move Left
    if(this.currentCol - 1 >= 0 && this.maze[this.currentRow][this.currentCol - 1] != 0)
        possibleMoves.add(new Maze(this.maze, this.currentRow, this.currentCol -1, this))

    //Move Right
    if(this.currentCol + 1 < numberOfCols && this.maze[this.currentRow][this.currentCol + 1] != 0)
        possibleMoves.add(new Maze(this.maze, this.currentRow, this.currentCol + 1, this));

    return possibleMoves;
}
```

```java
@Override
public double distFromParent() {
    return 1;
}
```

```java
  
@Override
public int hashCode() {
    return Arrays.hashCode(getState());
}

@Override
public boolean equals(Object otherMaze) {
    if(otherMaze instanceof Maze) {
        return Arrays.equals(((Maze) otherMaze).getState(), this.getState());
    }

    return false;
}
```


```java
int[][] maze = {
        {1, 0, 0, 0, 1},
        {1 ,0, 1, 0, 1},
        {1, 0, 1, 0, 1},
        {1, 0, 1, 0, 1},
        {1, 1, 1, 1, 1}};

int startRow = 0;
int startCol = 0;
int goalRow = 0;
int goalCol = 4;

Maze initial = new Maze(maze, startRow, startCol);
Maze goal = new Maze(maze, goalRow, goalCol);

IHeuristicFunction heuristicFunction = new NavigationManhattanDist(goal);

IDAStarSearch searcher = new IDAStarSearch(initial, goal, heuristicFunction);

AbstractAStarNode finalSearchNode = searcher.search();

System.out.println("Initial State");
System.out.println(initial);

System.out.println("Goal State");
System.out.println(goal);

List<AbstractAStarNode> path = searcher.getPath(finalSearchNode);
int step = 1;
for (AbstractAStarNode node : path) {
    System.out.println("Step " + step);
    System.out.println(node + "\n");
    step++;
}
```

```java
public class NavigationManhattanDist implements IHeuristicFunction {

    private Maze goalNode;

    public NavigationManhattanDist(Maze goalNode) {
        this.goalNode = goalNode;
    }

    @Override
    public double calculateHeuristic(AbstractAStarNode searchNode) {
        int diffOfCols =  Math.abs(this.goalNode.getState()[0] - ((Maze) searchNode).getState()[0]);
        int diffOfRows = Math.abs(this.goalNode.getState()[1] - ((Maze) searchNode).getState()[1]);
        return diffOfCols + diffOfRows;
    }

}

```

```java
public class NavigateTerrain extends Maze {

    public NavigateTerrain(int[][] terrain, int currentRow, int currentCol) {
        super(terrain, currentRow, currentCol);
    }

    public NavigateTerrain(int[][] maze, int currentRow, int currentCol, NavigateTerrain parentMaze) {
        super(maze, currentRow, currentCol, parentMaze);
    }

    @Override
    public double distFromParent() {
        return super.getMaze()[this.getState()[0]][this.getState()[1]];
    }

    @Override
    public List<AbstractAStarNode> getSuccessors() {
        List<AbstractAStarNode> possibleMoves = new ArrayList<>();

        // Move Up
        if(this.getState()[0] - 1 >= 0 && super.getMaze()[this.getState()[0] - 1][this.getState()[1]] != 0)
            possibleMoves.add(new NavigateTerrain(super.getMaze(), this.getState()[0] - 1, this.getState()[1], this));

        // Move Down
        if(this.getState()[0] + 1 < super.getNumberOfRows() && super.getMaze()[this.getState()[0] + 1][this.getState()[1]] != 0)
            possibleMoves.add(new NavigateTerrain(super.getMaze(), this.getState()[0] + 1, this.getState()[1], this));

        // Move Left
        if(this.getState()[1] - 1 >= 0 && super.getMaze()[this.getState()[0]][this.getState()[1] - 1] != 0)
            possibleMoves.add(new NavigateTerrain(super.getMaze(), this.getState()[0], this.getState()[1] - 1, this));

        //Move Right
        if(this.getState()[1] + 1 < super.getNumberOfCols() && super.getMaze()[this.getState()[0]][this.getState()[1] + 1] != 0)
            possibleMoves.add(new NavigateTerrain(super.getMaze(), this.getState()[0], this.getState()[1] + 1, this));


        return possibleMoves;
    }
}

```


```java
 int[][] terrain = {
        {1, 2, 2, 2, 2, 2, 2, 2, 2, 1},
        {1, 0, 2, 2, 2, 2, 2, 2, 0, 1},
        {1, 0, 2, 2, 2, 2, 2, 2, 0, 1},
        {1, 0, 2, 2, 2, 2, 2, 2, 0, 1},
        {1, 0, 2, 2, 2, 2, 2, 2, 0, 1},
        {1, 0, 2, 2, 2, 2, 2, 2, 0, 1},
        {1, 0, 2, 2, 2, 2, 2, 2, 0, 1},
        {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
        {1, 1, 1, 1, 1, 1, 1, 1, 1, 1}
};


int startRow = 0;
int startCol = 0;
int goalRow = 0;
int goalCol = 9;

NavigateTerrain initial = new NavigateTerrain(terrain, startRow, startCol);
NavigateTerrain goal = new NavigateTerrain(terrain, goalRow, goalCol);

IHeuristicFunction heuristicFunction = new NavigationManhattanDist(goal);

IDAStarSearch searcher = new IDAStarSearch(initial, goal, heuristicFunction);

AbstractAStarNode finalSearchNode = searcher.search();

System.out.println("Initial State");
System.out.println(initial);

System.out.println("Goal State");
System.out.println(goal);

List<AbstractAStarNode> path = searcher.getPath(finalSearchNode);
int step = 1;
for (AbstractAStarNode node : path) {
    System.out.println("Step " + step);
    System.out.println(node + "\n");
    step++;
}
```