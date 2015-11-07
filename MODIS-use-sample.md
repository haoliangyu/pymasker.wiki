# Making masks from Quality Control bits of MODIS land products in PythonMODIS QC/QA bits

The QC/QA bits of MODIS is a binary number, of which each section represents the state of certain condition. Just take the 250m resolution land surface reflectance product (MOD09GQ) as example. The QC band (maybe called QA band in other products) is the fourth band of the HDF dataset. It is a unsigned 16-bit band. Each value on the pixel indicates a combination of pixel conditions. We can interpret the value by separating its binary form.

![bitstructure](https://github.com/haoliangyu/haoliangyu.github.io/blob/content/images/GIS/masking_modis_pymasker/bitstructure.png)

The individual bits within a binary number are read from let to right as described in the following table.

![bittable](../images/GIS/masking_modis_pymasker/bittable.png)

Therefore when we put the interpretation back to the bit string, we are able to know what it indicates.

![bitsample](https://github.com/haoliangyu/haoliangyu.github.io/raw/content/images/GIS/masking_modis_pymasker/bittable.png)

As this binary number is 4096 in integer, all pixels having value 4096 in the QC band are high quality and cloud free with atmosphere correction, but no adjacency correction.

The structure of QC/QA bits vary in different MODISO products and different data collection. For full detail for each product, please have a look at 

* [MODIS Land Products QA Tutorial](https://lpdaac.usgs.gov/products/modis_products_table)

In the next sections, I will show how to make masks based on the QC/QA bits in python.

## Preparation

Before getting started, you need to do the following preparations:

* Download and install **[pymasker](https://github.com/dz316424/pymasker)**.

* Know the band number of QC/QA band in your HDF dataset.

* Know the QC/QA bit structure of your dataset. If you only want the mask of quality level, you don't have to know the bit structure. Please go bottom and read the new update.

## Maksing for MODIS product

I will continue to use MOD09GQ in the sample. First you need to load the QC Band

``` python
from pymasker import masker

# the band number of QC/QA band in your HDF dataset.
bandnum = 3

# Directly load from file, require GDAL
modismasker = masker('MOD09GQ.A2015025.h12v04.005.2015027064556.hdf', bandnum)

# Or you just load the dataset somewhere and get the band data as numpy array
import gdal

hdfdataset = gdal.Open('MOD09GQ.A2015025.h12v04.005.2015027064556.hdf')
subdataset = hdfdataset.GetSubDatasets()[bandnum][0]
bandarray = gdal.Open(subdataset).ReadAsArray()

modismasker = masker(bandarray)
```

You need to know the bit information to generate certain masks. For example, we want a  mask only wit high quality pixels. In the previous section we have known that the quality bits start at the beginning (position 0) and the length is 2. We also know that *'00'* indicate corrected product produced at ideal quality in all bands. Therefore, the high quality mask could be made with

``` python
# Get high quality mask
hqmask = modismasker.getmask(bitpos = 0, bitlen = 2, value = '00')

# Save the mask as a TIF file
modismasker.savetif(hqmask, 'result.tif')
```

Then you can get a binary mask where 1 represents the high quality pixel.

![hqmask](https://github.com/haoliangyu/haoliangyu.github.io/raw/content/images/GIS/masking_modis_pymasker/hqmask.png)

## Update

*Pyamsker* has provided a new class for producing QA mask since version 0.2.2. So you don't have to look for and remember those binary bits (Well I don't like them, too).

I have wrapped quality levels for MODIS land products.

``` python
from pymasker import modisquality

# Corrected product produced at ideal quality for all bands.
quality = modisquality.high

# Corrected product produced at less than ideal quality for some or all bands.
quality = modisquality.medium

# Corrected product not produced due to some reasons for some or all bands.
quality = modisquality.low

# Corrected product not produced due to cloud effects for all bands.
quality = modisquality.low_cloud
```

Therefore, the masking code would be very intuitive and readable.

``` python
# Create a MODIS QA masker, similar to creating a masker above
from pymasker import modisqamasker

qamasker = modisqamasker('MOD09GQ.A2015025.h12v04.005.2015027064556.hdf', bandnum)
qamask = qamasker.getqamask(modisquality.high)
```