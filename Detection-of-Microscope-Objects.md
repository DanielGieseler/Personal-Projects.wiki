### What to do?

Detect and measure the radius of capsules from microscope images, like the pair of results below:


<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/cells/1.jpeg" alt="Image 1" width="35%">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/cells/1_.jpeg" alt="Image 2" width="35%">
</p>

<p align="center">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/cells/2.jpeg" alt="Image 1" width="35%">
  <img src="https://github.com/DanielGieseler/Personal-Projects/wiki/Media/cells/2_.jpeg" alt="Image 2" width="35%">
</p>

### Why?

To help a friend who is a molecular biology researcher trying to assess the production quality of the capsules. These capsules would then play the critical role of encapsulating transplanted pancreatic cells in diabetic patients. Encapsulation protects these cells against the new host's immune system. 


### How?

Despite the drastic variation in lighting conditions, the capsules are simple objects with predictable geometry (radius range and roundness). This suggests that traditional computer vision techniques could suffice. Sure enough, the Hough Circles Transform performed near flawlessly when fine-tuned for this case. This simpler approach also ensures that non-technical molecular biologists, who use the script, can easily maintain and update the programming logic. This solution exemplifies the value of simplicity.


### Insight

Avoid complexity when simpler approaches suffice.