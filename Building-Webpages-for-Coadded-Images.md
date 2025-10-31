# What do we need

This contains instructions on what to do after the coadds are made for each pointing.

Basic steps:
- rename coadds in uniform way
- make sure halpha image is in the r-band image header
- measure PSF
- run getzp
- run CS using zeropoints (subtract_continuum_simple.py)
- make CS using filter ratios (needs SE catalogs)
- build webpages for each coadd

# Dev
- Current program makes a subdirectory for each pointing.  (sibdirectories already exist for MOSAIC data).
- need a program to gather all of the coadds (R, r, Halpha, and corresponding weight images) to one directory `allcoadds`


