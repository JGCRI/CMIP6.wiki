CMIP documentation is important and it is very useful to keep track of good resources. 

### Common Data Problems 
[Data_gotchas] (https://www2.cisl.ucar.edu/sites/default/files/Data_gotchas.pdf) although this document is technically for CMIP5 there I suspect that this will helpful reminder for CMIP6 when we get around to processing.

### CMIP6 an Overview of Activities
https://www.wcrp-climate.org/images/modelling/WGCM/WGCM20/documents/3b_Eyring_CMIP6Overview_WGCM_161101.pdf

### CMIP6 Variable Names Excel Workbook 
http://proj.badc.rl.ac.uk/svn/exarch/CMIP6dreq/tags/latest/dreqPy/docs/CMIP6_MIP_tables.xlsx

### The New Grid Variable 

See page 10 of this [document](https://www.earthsystemcog.org/site_media/projects/wip/CMIP6_global_attributes_filenames_CVs_v6.2.6.pdf)

> 10. The “grid” global attribute can be used to describe the horizontal grid and regridding procedure. There is no standard form used to record this information, but it is suggested that when appropriate the following be indicated: brief description of native grid and resolution, and if data have been regridded, regridding procedure and description of target grid. Here are some examples: grid = “native atmosphere T63 gaussian grid (64x128 latxlon)” grid = “data regridded to a CMIP6 standard 1x1 degree latxlon grid from the native T63 grid using an area-average preserving method.” grid = “data regridded via bilinear interpolation to a 3x3 deg latxlon grid from the native atmosphere T63 gaussian grid (64x128 latxlon)” grid = “native ocean tri-polar grid with 43200 ocean cells”
> 11. Modeling groups may choose to report their output on the model’s native grid and/or regrid it to one or more target grids. To distinguish between output reported on different grids, a “grid_label” attribute is defined. The rules for assigning grid labels should make it easy for users to select (using the ESGF search tools) CMIP output that is on a grid considered by each modeling group to best represent its model -- the so-called “primary” grid. If output is reported on the native grid, this is always deemed the “primary” grid. If output is not reported on the native grid, then modeling groups should regrid the data to some primary grid of its choosing For the “primary” grid the following labels apply: grid_label = "gn" (output is reported on the native grid) grid_label = "gr" (output is not reported on the native grid, but instead is regridded by the modeling group to a “primary grid” of its choosing) grid_label = “gm” (global mean output is reported, so data are not gridded)

### Resources About Data Request & Availability 

* [Table of CMIP6 Data Holdings](https://pcmdi.llnl.gov/CMIP6/ArchiveStatistics/esgf_data_holdings/)
* [Table of Requested Variable by MIP](http://clipc-services.ceda.ac.uk/dreq/tab01_3_3.html)
* [List of the CMIP6 Endorsed MIP](https://www.wcrp-climate.org/modelling-wgcm-mip-catalogue/modelling-wgcm-cmip6-endorsed-mips)