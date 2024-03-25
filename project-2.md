
# Tic Tac Toe

**The Game: (100 points)**

* The game will be played between two players (X and O) on a nxn grid (the value of n is written in a config.py file).
* Players take turns marking their symbols (X or O) on empty cells.
* The first player to achieve a horizontal, vertical, or diagonal line of n symbols wins.
* If all cells are filled without a winner, it's a tie.

**Player Input:**

* Implement user input (using the input function) to allow players to choose their move (cell position).
* Validate the user's input to ensure it's a valid cell number (1-(n x n)) and the chosen cell is empty.

**Game Logic:**

* Implement a loop that continues until a winner is declared or the board is full.
* Within the loop, alternate turns between players (X and O).
* Use conditional statements to check for winning conditions (horizontal, vertical, diagonal rows of n X's or O's).
* If no winner is found after a turn, check for a tie (all cells filled).
* Your code should log all the moves of the players to a file named game_logs.txt

**Submission:**

* Submit your Python code file and a sample of the game log file.
* Include comments within your code to explain your logic and functionality.

**Sample Runs:**
Assuming n is 3, then we have the following examples
<br>**Draw**<br>
![](https://github.com/amirzaei1367/python/blob/main/homework/project2/draw.png)
<br>**Col**<br>
![](https://github.com/amirzaei1367/python/blob/main/homework/project2/col.png)
<br>**Row**<br>
![](https://github.com/amirzaei1367/python/blob/main/homework/project2/row.png)
<br>**Bonus: (40 points)**

Design a graphical user interface (GUI) for this game using <a href="https://docs.python.org/3/library/tk.html" target="_blank">Tkinter</a> or <a href="https://streamlit.io" target="_blank"> streamlit </a> modules in python.