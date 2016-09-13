This script calculates the finishing area.
The Source code is available here:

[Script Code](https://github.com/sts-CAD-Software/PCB-Investigator-Scripts/blob/master/Reports/CalculateFinishingArea.cs)

For better understanding, the script copies elements on an extra layer and makes objects negative to subtract mask form top or bot copper, than calculates the area. An exception is a drillconnection of two Components.

Here is a GIF for example how the script works:

![CalculateFinishingArea](https://github.com/sts-CAD-Software/PCB-Investigator-Scripts/blob/master/Tutorial-Gifs/Report/CalculateFinishingArea.gif)
