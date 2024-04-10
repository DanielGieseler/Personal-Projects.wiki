This case study is about the importance of specialization, or making assumptions about the problem. And to illustrate it, I present my humble attempt at turning an intuition into a formal pathfinding algorithm. This is a specialized algorithm that exploits a certain assumption. I contrast it with its more general counterpart, the most famous pathfinding algorithm, A*.

A* is not only in every computer science curriculum, but it is also behind every pathfinding application you might use. It makes little assumption about the problem, and it is very efficient. So, it is frequently regarded as the best solution in many cases. But not all, as I will show.

The following GIFs shows A* in action. The background image is the map, white pixels being open space, and black pixels, closed. A* expands in a circular pattern, checking the pixel at the frontier that is currently estimated to be on the optimal path. As it does, checked pixels become red and the frontier pixels become green.

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/A1.gif" alt="GIF" width="270px" />
</p>

The intuition to be explored is that there are vast areas of pixels that are pointlessly explored. So, an interesting assumption to be made has something to do with the sparseness of maps. And the algorithm to do it I will aptly name C*. Here it is in action on the same maps.

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/A1-E.gif" alt="GIF" width="270px" />
</p>

The ‘C’ stands for contour, reflecting the strategy of moving in straight lines towards the objective and contouring around objects when its path is blocked. Whereas A* only knows the grid of pixels, C* operates on a higher abstraction, that of objects (black pixel clusters). When C* is blocked by an object, it checks only the pixels contouring the object. As it contours, it also keeps track of potential tangent pixels (blue), which are the starting and ending pixels for optimal curves around the object. Here are more examples (notice that the GIF runtime is only illustrative; comparing the amount of red pixels is more informative):

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/A2.gif" alt="GIF" width="270px" />
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/A2-E.gif" alt="GIF" width="270px" />
</p>
<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/A3.gif" alt="GIF" width="270px" />
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/A3-E.gif" alt="GIF" width="270px" />
</p>

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/B1.gif" alt="GIF" width="270px" />
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/B1-E.gif" alt="GIF" width="270px" />
</p>

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/B2.gif" alt="GIF" width="270px" />
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/B2-E.gif" alt="GIF" width="270px" />
</p>

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/C1.gif" alt="GIF" width="270px" />
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/pathfinding/C1-E.gif" alt="GIF" width="270px" />
</p>

All these cases were purposefully selected to be favorable for C*, matching the assumption of open areas. But we can imagine the contrary cases that would make A* superior. For instance, a tightly packed maze would be terrible for C*. That is because the two algorithms would end up checking a similar amount of pixels, but C* operations are much more costly. It has to keep track of object contours and tangent pixels, whereas A* has to compute a simple pixel score.

To conclude, it is valuable to recapitulate the No Free Lunch Theorem: there is no universally best algorithm. Only by acquiring prior knowledge about the problem can one develop a preference for specific algorithms. It involves aligning the strengths of an algorithm with the inherent characteristics of the problem.
