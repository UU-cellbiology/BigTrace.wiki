After installation, a new menu _Plugins-> BigTrace X.X.X_ should appear in your Fiji.  

It has two commands, the main one that you need is the first: _Open 3D image_.  
It will start the plugin and request a path/file to load the data.   
Later you can read about [[Volume Render Settings]], let's skip it for now. 

Run the _Open 3D image_ and select your 3D dataset.

The plugin supports 3D [composite multicolor](https://imagej.net/imaging/color-image-processing#color-composite-images) images/stacks + (optional) timelapse stored as:
- TIFF files; 
- proprietary [BioFormats](https://www.openmicroscopy.org/bio-formats/) readable formats (.lif/.czi etc);
- HDF5/XML [BDV](https://imagej.net/plugins/bdv/) files.   

In addition, there is experimental support of on-the-fly deskew of [Zeiss LLS7](https://www.zeiss.com/microscopy/en/products/light-microscopes/light-sheet-microscopes/lattice-lightsheet-7.html) czi files.  

Images that do not fit into the computer's memory (RAM) will be "lazy-loaded", i.e. the data shown on the 3D canvas will be read from the disk "on demand". It can be slow and not very responsive, therefore it is recommended to [[Convert large dataset to BDV format]], before opening them in BigTrace.

After choosing a file, the plugin should load the dataset and show two windows: 
* [BigVolumeViewer](https://github.com/ekatrukha/bvv-playground) showing 3D volume rendering of the loaded image and 
* a control panel of BigTrace.

![initial start view of BigTrace](https://katpyxa.info/software/BigTrace/BigTrace_init_v0.2.0.png)


At this point, to get started, please refer to:
  
* **[[Display and navigation]]** page describing dataset browsing;
* **[[Creating ROIs]]** page that covers basics of working with 3D ROIs.
* **[[Panel Measure]]** gives details on different measurements and volume extraction.

### Video tutorial

Johanna M. Dela Cruz made an excellent video introduction to BigTrace, see below.  
But it does not include many recently added features,  
so please refer to this documentation.  


[![video tutorial BigTrace](http://img.youtube.com/vi/Viqf4txCCJ0/0.jpg)](http://www.youtube.com/watch?v=Viqf4txCCJ0 "BigTrace tutorial")
