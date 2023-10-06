After installation, first run _Plugins-> BigTrace X.X.X->Open TIF/BDV(xml) volume_ command to open an image file.

It is assumed you are going to use a 3D dataset.

The plugin supports 3D [composite multicolor](https://imagej.net/imaging/color-image-processing#color-composite-images) images/stacks + timelapse in TIFF or HDF5/XML [BDV](https://imagej.net/plugins/bdv/) format.

For images that do not fit into the computer's memory (RAM), it is recommended to first [[Convert large dataset to BDV format]], before opening them in BigTrace.

After choosing a file, the plugin should load the dataset and show two windows: 
* [BigVolumeViewer](https://github.com/ekatrukha/bvv-playground) showing 3D volume rendering of the loaded image and 
* a control panel of BigTrace.

![initial start view of BigTrace](https://katpyxa.info/software/BigTrace/BigTrace_init_v0.2.0.png)


At this point, to get started, please refer to:
  
* **[[Display and navigation]]** page describing dataset browsing;
* **[[Creating ROIs]]** page that covers basics of working with 3D ROIs.
* **[[Panel Measure]]** gives details on different measurements and volume extraction.

### Video tutorial

There is an excellent video tutorial made by Johanna M. Dela Cruz, see below.  


[![video tutorial BigTrace](http://img.youtube.com/vi/Viqf4txCCJ0/0.jpg)](http://www.youtube.com/watch?v=Viqf4txCCJ0 "BigTrace tutorial")
