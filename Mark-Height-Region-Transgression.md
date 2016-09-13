This script marks height region transgression.
The Source code is available here:

[Script Code](https://github.com/sts-CAD-Software/PCB-Investigator-Scripts/blob/master/Reports/MarkHeightRegionTransgression.cs)

For better understanding, the script marks all components in max. height regions of the drc_comp layer.
After that it checks each cmp over the surfaces on relevant layer with drc_max_height attribute. The user MUST edit the layer name in the script.

Here is a picture for example how the script works:

![MarkHeightRegionTransgression](https://github.com/sts-CAD-Software/PCB-Investigator-Scripts/blob/master/Tutorial-Gifs/Report/MarkHeightRegionTransgression.PNG)