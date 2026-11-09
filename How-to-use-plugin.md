After installation, a new menu _Plugins-> BigTrace X.X.X_ should appear in your Fiji.  

It has two commands.  
For now, you will need the first one: **Open 3D image**.  
It will start the plugin and display a dialog to select a file with the volumetric data.   

In short, BigTrace supports 3D [composite multicolor](https://imagej.net/imaging/color-image-processing#color-composite-images) images/stacks + (optional) timelapse stored as:
- TIFF files; 
- proprietary [BioFormats](https://www.openmicroscopy.org/bio-formats/) readable formats (.lif/.czi etc);
- HDF5/XML [BDV](https://imagej.net/plugins/bdv/) files.   

In addition, there is an option for on-the-fly deskew of [Zeiss LLS7](https://www.zeiss.com/microscopy/en/products/light-microscopes/light-sheet-microscopes/lattice-lightsheet-7.html) czi files (filename should contain "LLS" in it).

If you have trouble/errors while loading your dataset, please read [[Input data]] page. 

After choosing a file, the plugin should load the dataset and show two windows: 
* [BigVolumeViewer](https://github.com/ekatrukha/bvv-playground) showing 3D volume rendering of the loaded image and 
* a control panel of BigTrace.

![initial start view of BigTrace](https://katpyxa.info/software/BigTrace/BigTrace_init_v0.2.0.png)

Congratulations. To get started, proceed to essentials:
  
* **[[Display and navigation]]** page describing dataset browsing;
* **[[Creating ROIs]]** page that covers basics of working with 3D ROIs;

and advanced topics covered in: 

* **[[Panel Measure]]** provides details on different measurements and volume extraction;
* **[[Panel Animation]]** for movies creation;
* **[[Panel Tracking]]** for timelapse analysis;

### Video tutorial

Johanna M. Dela Cruz made an excellent video introduction to BigTrace, see below.  
But it does not include many recently added features,  
so please refer to this documentation.  


[![video tutorial BigTrace](http://img.youtube.com/vi/Viqf4txCCJ0/0.jpg)](http://www.youtube.com/watch?v=Viqf4txCCJ0 "BigTrace tutorial")
