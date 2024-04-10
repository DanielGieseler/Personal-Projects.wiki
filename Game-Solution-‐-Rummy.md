This project contains both the game development of Rummy and an AI for its solution. Rummy, also called "Mexe-mexe" in Brazil, is a game of simple rules. The goal is to get rid of all cards in your hand by forming groups of at least 3 cards on the table. These groups can be sets (same numbers, different suits) or runs (ordered numbers, same suits). The table can only contain legal groups of cards and is common to all players, who take turns playing.

The development of the game was made to support its solution. It could be done without visualization, but I believe in the scaffolding value of having good visualization tools to understand what is being built. The display of the game is the following:

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/rummy/1.jpg" alt="Image 1" width="50%">
</p>

As already said, the table is the public area and the hand is the private. The two other areas on the bottom of the screen are a glimpse inside the "mind" of our hypothetical machine player. On the left, there is a list of all possible plays considering the current state of the hand and table, found by tree search limited by the game constraints and some heuristics. On the right, is the sequence of steps to carry out a selected possible play.

In the image above there was only one step in the play. Every step is represented by a set of 4 quadrants. The bottom-left quadrant is the card trying to get into a new group. Top-left are the groups or other hand cards that will aid the formation of the new groups. Top-right are the new groups. Bottom-right is the remainder. If the remainder is empty, the play is complete. If not, the remainder goes into the bottom-left quadrant of the next step. Here is a multi-step sequence:

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/rummy/2.jpg" alt="Image 2" width="50%">
</p>

The first possible play is selected, and it aims at playing 5 cards at once. In the first step, the J from the hand is rearranged with two groups from the table but yields a remainder of two 10s. The second step uses another two cards from the hand to play one of the 10s. The third step does the same with the last 10.

In complex game states, the sequence of a play can get enormous, going beyond 10 steps to play a single card from the hand. This kind of depth in tree search would elude even the best human players, yet machines can deal with this kind of task so efficiently. But this is not a surprise since the 90's when chess became dominated by AI systems, that merge world modeling of Neural Networks and symbolic reliability of tree search. While the world modeling of humans is much superior to current AI systems (especially considering more complex domains beyond discrete games), we will forever be in awe of AI superiority in symbolic search. After all, we simply didn't evolve for that.




