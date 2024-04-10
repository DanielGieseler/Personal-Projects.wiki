This project contains both the game development of Columns and an AI for its solution. Columns is a game from the 90s in the same tile-matching family that Tetris belongs. Points are awarded by aligning same-color blocks. Lines are of length 3+ and can be diagonal, vertical, or horizontal. Pieces (sets of 3 blocks) fall from above, similar to Tetris. Likewise, the game is lost when blocks are placed above a certain height.

The game was developed in Unity, along with the game solution itself. So, in contrast to the majority of projects in this repository that were made in Python, this one was made in C#. It was my first time messing with Unity, so the visuals are not smooth at times, but the logic of the game is perfectly sound, which is what matters for the solution to work. The final product can be seen in the video below, where I briefly play and then turn on the "Agent", which is considerably faster and more precise than me. It eventually loses because the pieces are falling so fast, that it can't move them to the desired column fast enough.

<p align="center">
<a href="http://www.youtube.com/watch?feature=player_embedded&v=w7J7PikYz_A" target="_blank"><img src="http://img.youtube.com/vi/w7J7PikYz_A/0.jpg" alt="IMAGE ALT TEXT HERE" width="480" height="360" border="10" /></a>
</p>


The solution starts by mapping all scenarios for the placement of a piece. A piece can be rotated in 3 ways, and positioned in 9 columns. But, from the side menu, you also have information about the next piece as well. So there are (3x9)x(3x9) = 729 scenarios to be considered for every new falling piece.

The tricky next step is how to determine the value of each scenario, that is, a game state evaluator. Obviously, if we know the most valuable scenario, then just play the steps that lead to it. In chess, the evaluator's knowledge is acquired through millions of hours of self-play that is embodied in the weight of neurons. We go for a humbler heuristic approach that is actually very effective for this game. Check the simple list of heuristics for the evaluation of a scenario:
1. Maximize the size and number of lines that were completed.
1. Maximize the size and number of lines lacking 1 block to be completed.
1. Miminize the height of the highest column.
1. Miminize the height of the center columns.

With only these, the evaluator already can make sense of 1) past rewards, 2) future rewards, and 3) the game-losing condition. The 4th helps when the game starts going fast and you need the center area free to maneuver the falling piece. It causes the AI to prefer placing pieces on the side columns.

