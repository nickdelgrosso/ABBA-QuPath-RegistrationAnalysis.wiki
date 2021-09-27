## Welcome to the CellScope wiki!

### What is CellScope?

CellScope is a tool to visualize registered RNAScope data in 3D. This data consists of cell and subcellular spot detections. CellScope can filter the cells by brain region and/or by number of subcellular spots, and export the filtered data for downstream analysis and plotting.  

### Typical workflow

Most of the work comes before you can visualize your data with CellScope.  
Cells and subcellular spots (from in situ hybridization) are detected in [QuPath](https://github.com/qupath/qupath) for each section. The sections are then registered to the Allen CCFv3 atlas using [ABBA](https://github.com/BIOP/ijp-imagetoatlas). Finally, the output ABBA transform files are used to convert the 2D QuPath cell coordinates into 3D atlas coordinates that can be visualized in CellScope.

0. Install all relevant software
1. Create QuPath project with 1 brain's sections
2. Perform cell and subcellular spot detection
3. Register sections with ABBA
4. Transform cell coordinates to 3D
5. Visualize with CellScope
6. Analyze exported data 
