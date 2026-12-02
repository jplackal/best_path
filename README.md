# Best Path

GitHub: [https://github.com/jplackal/best_path]
Play the game: [https://jplackal.itch.io/best-path]

HOW TO PLAY

You can play the game directly in your browser using the itch.io page.
You can also download the source code and run it on your computer.
Source code: https://github.com/jplackal/best_path/blob/main/main.py
You need Python, Pygame, and asyncio.

CONTROLS

- S - Select a starting point. Press S again to select an ending point and create a pair.
- C - Start searching for the shortest paths between all the pairs you created.
- A - Add a point at the mouse position. You can also connect two points by pressing A while hovering over each one.
- Left Mouse Button - Drag points around.
- E - Select an ending point.
- Backspace - Delete the closest point. If it belongs to a start/end pair, the pair will also be deleted.
- D - Reset the grid to its original state.
- R - Remove all points from the screen.

HOW IT WORKS

The project works using points and connections between them. Each point can connect to multiple other points, and each connection has a number that represents how much time it takes to travel through it.
Each connection in the original grid gets a random travel time. When connecting points manually, the travel time is calculated using the distance between them.

1. Building the Graph

All the points are stored in a list. Each point contains four things:

- X coordinate
- Y coordinate
- A list of connected point IDs
- A list of travel times for those connections

The grid starts as a 10 x 10 grid. Each point is connected to nearby points, giving the program multiple possible routes to search through.

2. Searching for Paths

To find a path, I use a recursive function that searches through the different possibilities.
Each possible path is stored in a tree made up of nested lists. Every branch represents another point that the path can travel to.
The recursive function goes through each branch and keeps track of which points have already been visited. This stops a path from visiting the same point more than once.

3. Finding the Shortest Path

The search starts with a time limit of zero and slowly increases it.
A connection can only be traveled if there is enough time to cover its travel cost. As the time limit increases, more possible paths can be explored.
When the search reaches the ending point, it saves the path and stops searching.
Since the time limit increases gradually, the first path found has the lowest total travel time, not necessarily the fewest connections.

4. Visualizing the Search

While the search is running, the program draws the tree on the screen. This lets you see the different paths being explored.
When a path is found, it gets saved and displayed in green.
You can also create multiple start/end pairs. When you press C, the program searches for a path between each pair and displays the results.

I came up with my own ideas for how the pathfinding system would work. I wanted to make something that shows all the different possible paths instead of just instantly giving the answer.
This was also the first time I had used recursive functions. One of the hardest parts was figuring out how to use recursion to iterate through a list that contains more lists inside it.
I also had to figure out how to make the tree draw correctly while the search was running. It took some time to get the visualization working properly.
