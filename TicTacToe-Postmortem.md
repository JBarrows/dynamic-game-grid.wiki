# Project status: Success!
The Tic-Tac-Toe project works as planned, although I never implemented a turn-indicator to show the active player. Still, it uses a grid from [-1, -1] to [1, 1] and cells can be read and modified. A custom component XOComponent was created and worked with the templated functions.

# What I Learned
1. A bit about Qt Widgets for GUI
2. More about templated functions in C++. I was briefly worried that they just wouldn't work outside of a templated class unless I supplied all possible data types in advance. Obviously that's not what I expected and I eventually found an error elsewhere in the code that was causing the problem. I still need to figure out how to (or if I can) move the templated function code from the header (gridcell.h) to the source file (gridcell.cpp).
3. Recognized a few patterns emerging and created convenience functions. One example of this is when you want to get a certain component of a cell at (x, y), you had to first get the cell from the grid, then check if the component exists in that cell. I created a function that gets the CellComponent directly from the GameGrid (or returns null if the cell or component doesn't exists). This should cut down on reused code.

# For the Future
Iterating through the grid by indices is a pain. We should have a better way of stepping through the grid.
There must be a better way of handling the templated function source code. Figure it out.
The component system seems a bit cumbersome so far. Should we just be subclassing GridCell?