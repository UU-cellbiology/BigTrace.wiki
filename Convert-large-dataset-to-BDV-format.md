To work with large datasets, exceeding the computer's memory (RAM) and GPU memory, they first need to be converted to [BDV](https://imagej.net/plugins/bdv/) XML/HDF5 format. This will create the pyramidal data structure, so only blocks of required resolution will be loaded.  
Here are some short instructions on how to do it.

1) Open your file in [FIJI](https://fiji.sc/) as a _Virtual stack_. 

> * If opening proprietary files using [BioFormat Importer](https://bio-formats.readthedocs.io/en/stable/users/imagej/load-images.html#using-bio-formats-to-load-images-into-imagej), make sure to select "_Use virtual stack_" checkbox.

> * If opening regular TIFFs, use _File->Import->TIFF Virtual Stack_ command.
2) Run the following command: _Plugins->BigDataViewer->Export Current Image as XML/HDF5_. Usually, default settings are fine.  
In the _Export path_ box choose a destination folder and file name of the converted dataset. Click _OK_.
3) It will usually take some time to export the data, follow the _Log_ window update. 
4) Once "done" is displayed in the _Log_ window, the export is finished and you can open your data in BigTrace.