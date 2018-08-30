[![Build Status](https://travis-ci.org/jason-neal/eniric.svg?branch=master)](https://travis-ci.org/jason-neal/eniric) [![Coverage Status](https://coveralls.io/repos/github/jason-neal/eniric/badge.svg?branch=master)](https://coveralls.io/github/jason-neal/eniric?branch=master)

Welcome to the eniric wiki!

*Eniric* can be used to  (photon-noise limited) Radial Velocity precision of stellar spectra.


Eniric is a Python 3 software written to calculate the theoretical Radial Velocity precision of Near-InfraRed (NIR) Spectra. 
Eniric is built upon the code initially used in [Figueria et al. 2016]() to analysis the precision of M-dwarf stars in the NIR, extending its ability to use any synthetic spectra from the PHOENIX-ACES and BT-Settl libraries, or user provided spectra, and making it easier/faster to use.


## Features:
- [Spectral broadening](https://github.com/jason-neal/eniric/wiki/Broadening): 
   Allows for Rotational and Instrumental broadening of synthetic spectra given rotation speed `vsini` and resolution `R`.
- [Atmospheric transmission](https://github.com/jason-neal/eniric/wiki/Atmospheric-Transmission) masking:
 Analysing the RV precision attainable under 3 conditions presented in [Figueria et al. 2016]().
    - No treatment of atmospheric transmission
    - Masking all regions affected by atmospheric absorption of a given % over the course of the year.
    - Assuming perfect telluric correction in which the variance of the measured flux is impacted.
- Relative RV precision 
   The RV precision are present relative to a specified SNR per pixel in the center of a photometric band. The default as usesd in the Figueira et al. 2016 is a SNR of 100 at the center of the J-band.
- Re-sampling
   Allows for re-sampling of spectra to n pixels per FWHM. Default=3.
- Band selection
  Analysis the RV precision attainable by the individual photometric bands `Z`, `Y`, `J`, `H`, `K` in the NIR.   
- Incremental quality/precision
    As well as the photometric band precision you can determine the incremental spectral quality or RV precision on narrow wavelength slices across the entire spectrum, similar to that present in Figure 1 of [Artigau et al. 2018](http://adsabs.harvard.edu/abs/2018AJ....155..198A).


To get started see the [installation instructions](https://github.com/jason-neal/eniric/wiki/Install-instructions), or the basic usage.