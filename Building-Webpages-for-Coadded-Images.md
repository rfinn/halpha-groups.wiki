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

# Rename Coadds

# Add halpha image to r-band header

# Measure PSF

# Run getzp

# Make CS image using filter ratios

# Build webpages

```
python ~/github/halpha-groups/python/build_web_coadds.py --help
usage: build_web_coadds.py [-h] [--laptop LAPTOP] [--coaddir COADDIR] [--psfdir PSFDIR] [--oneimage ONEIMAGE]

Build a webpage to show diagnostic plots for a pair of coadded R and Halpha images, zp calibration, and psf. Run this from the html directory, like: /home/rfinn/research/Virgo-
dev/html-dev

options:
  -h, --help           show this help message and exit
  --laptop LAPTOP      set if working on laptop
  --coaddir COADDIR    set to coadd directory
  --psfdir PSFDIR      directory containing psf images
  --oneimage ONEIMAGE  give full path to the r-band image name to run on just one image
```

## Testing on Laptop
Running from coadd directory
```
/Users/rfinn/research/HalphaGroups/coadd_webpage_test/testweb
```

Testing on one image:
```
python ~/github/halpha-groups/python/build_web_coadds.py --coaddir /Users/rfinn/research/HalphaGroups/coadd_webpage_test/testweb --psfdir /Users/rfinn/research/HalphaGroups/coadd_webpage_test/allpsf --oneimage UAT-172.179+09.063-HDI-20150418-NRGb137-h01-R.fits
```

The output directory is set automatically to be `html_dev/coadds`, one directory up from coadd directory:

```
outpathbase = os.path.abspath(os.path.join(coadd_dir, os.pardir))
outdir = outpathbase+'/html_dev/coadds/'
```

### Viewing results
```
open ../html_dev/coadds/UAT-172.179+09.063-HDI-20150418-NRGb137-h01/UAT-172.179+09.063-HDI-20150418-NRGb137-h01.html
```
# Dev
- Current program makes a subdirectory for each pointing.  (sibdirectories already exist for MOSAIC data).
- need a program to gather all of the coadds (R, r, Halpha, and corresponding weight images) to one directory `allcoadds`


