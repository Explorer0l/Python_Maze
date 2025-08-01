# Work plan: Maze Generator

## Project description:

The goal of the project is to develop a program for generating and solving mazes. The program
should be able to create mazes of various sizes and complexity, as well as find solutions for given mazes. 

## Implemented functionality:

1. **Maze generation:**
   - Use of the Depth-First Search (DFS) algorithm or the minimum spanning tree algorithm for generation.
   - Support for selecting the generation algorithm
2. **Saving and loading mazes:**
   - Ability to save generated mazes to a file.
   - Ability to load mazes from a file
3. **Solving mazes and displaying the path:**
   - Implementation of the maze path search algorithm.
   - Displaying the found path.
4. **Graphical interface:**
   - Visualization of generated mazes and their solutions.

## Architecture:

- **Cell class**
      - Attributes: cell coordinates, information about walls and visits.
      - Methods: cell rendering, checking neighboring cells, removing walls between cells.
- **remove_walls function:**
- Takes two cells and removes the walls between them.
  - **Runner class:**
     - Creates a grid of cells and initializes the starting cell.
     - Implements the DFS algorithm or the minimum spanning tree algorithm to generate the maze and display it on the screen.
     - Processes events and displays changes in the maze.

P.S. During development, there will be new classes such as DFS and MST for implementing maze generation, etc.

## Additional notes:
- For user convenience, it is proposed to implement the ability to save and load mazes to files.
- It is planned to implement additional features such as maze solving and adding a graphical user interface (GUI).

Translated with DeepL.com (free version)