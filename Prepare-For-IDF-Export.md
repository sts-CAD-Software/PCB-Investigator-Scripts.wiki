This script prepares the open job for IDF export.
The Source code is available here:

[Script Code](https://github.com/sts-CAD-Software/PCB-Investigator-Scripts/blob/master/Export/PrepareForIDFExport.cs)

For better understanding, all active layers will be polygonize without flatten of arcs, this is necessary for IDF export to get smaller elements. This script change the layer data, if you save changes it will remove many elements and replace it with surfaces.