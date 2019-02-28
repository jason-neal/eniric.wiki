[![Python 3.6+](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/release/python-360/)
[![Build Status](https://travis-ci.org/jason-neal/eniric.svg?branch=master)](https://travis-ci.org/jason-neal/eniric) [![Coverage Status](https://coveralls.io/repos/github/jason-neal/eniric/badge.svg?branch=master)](https://coveralls.io/github/jason-neal/eniric?branch=master)
[![Codacy Badge](https://api.codacy.com/project/badge/Grade/24d3d525a79d4ae493de8c527540edef)](https://www.codacy.com/app/jason-neal/eniric?utm_source=github.com&utm_medium=referral&utm_content=jason-neal/eniric&utm_campaign=badger)
[![PyPI version](https://badge.fury.io/py/eniric.svg)](https://badge.fury.io/py/eniric)

The Documentation is moving to [ReadtheDocs](https://eniric.readthedocs.io/en/newdocs/). Stay tuned!

`Eniric` is a Python 3.6+ software written to calculate the theoretical Radial Velocity precision of Near-InfraRed (NIR) Spectra. 
`Eniric` is built upon the code initially used in [Figueria et al. 2016]() to analysis the precision of M-dwarf stars in the NIR, extending its ability to use any synthetic spectra from the PHOENIX-ACES and BT-Settl libraries, or user provided spectra, and making it easier/faster to use.

To get started see the [installation instructions](https://github.com/jason-neal/eniric/wiki/Installation), or the [basic usage](https://github.com/jason-neal/eniric/wiki/Basic-usage).

## Features:
- [Spectral broadening](https://github.com/jason-neal/eniric/wiki/Broadening): 
   Allows for Rotational and Instrumental broadening of synthetic spectra given rotation speed `vsini` and resolution `R`.
- [Atmospheric transmission](https://github.com/jason-neal/eniric/wiki/Atmospheric-Transmission) masking:
    Analyzing the RV precision attainable under 3 conditions presented in [Figueria et al. 2016]().
    - No treatment of atmospheric transmission
    - Masking all regions affected by atmospheric absorption of a given % over the course of the year.
    - Assuming perfect telluric correction in which the variance of the measured flux is impacted.
- Relative RV precision 
   The RV precision are present relative to a specified SNR per pixel in the center of a photometric band. The default as used in the Figueira et al. 2016 is a SNR of 100 at the center of the J-band.
- Re-sampling
   Allows for re-sampling of spectra to n pixels per FWHM. Default=3.
- Photometric Band selection
    - Analysis the RV precision attainable by individual photometric bands `Z`, `Y`, `J`, `H`, `K`. 
    - User definable 
- Incremental quality/precision
    As well as the photometric band precision you can determine the incremental spectral quality or RV precision on narrow wavelength slices across the entire spectrum, similar to that present in Figure 1 of [Artigau et al. 2018](http://adsabs.harvard.edu/abs/2018AJ....155..198A).

![Example relative precision](https://github.com/jason-neal/eniric/blob/paper/paper/precisions.png)
   
    Figure 1: Precision achieved with *eniric* as a function of spectral band for stars with a rotational velocity of vsini=1.0\ kms$^{-1}$ and temperatures 3900 K, 3500 K, 2800 K, 2600 K, corresponding to spectral types M0, M3, M6, and M9 respectively.
    The dashed line represents the theoretical limits imposed by condition 1, and the filled area represents the values within the limits set by conditions 2 (circles) and 3 (triangles); blue, green, and red represent the results obtained for resolutions of 60000, 80000, and 100000, respectively.
    The spectra were normalized to have a SNR of 100 per resolution element as measured at the center of the J-band.
    This is similar to Figure 1 from [@figueira_radial_2016] but with updated precision values.
