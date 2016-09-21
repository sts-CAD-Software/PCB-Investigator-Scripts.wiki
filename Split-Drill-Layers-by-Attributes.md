
We have prepared a script to check all drills and sort them by drilling attributes to different layers. The source code is available here:

[Script Code](https://github.com/sts-CAD-Software/PCB-Investigator-Scripts/blob/master/Editing/SplitDrillsByAttributes.cs)

To understand better how this script is working we explain some important parts here:

In the first part of the script the objects are sorted in plated, unplated, via and rout lists. For each of this lists with elements inside a new layer will be created.
All objects with the correct attribute are moved to the new layers, the script checks also the name for existing layers.

This script is a perfect startup worker to change all datasets by opening them.
Here is a example screenshot to show what is the result in layerlist:

![Overview Split Drill Script](https://github.com/sts-CAD-Software/PCB-Investigator-Scripts/tree/master/Tutorial-Gifs/Editing/splitDrillOverview.JPG)