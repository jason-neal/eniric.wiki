### Installation
To install eniric try the following:
 
    git clone https://github.com/jason-neal/eniric
    cd eniric
    pip install requirements
    python setup install

or

`pip install https://github.com/jason-neal/eniric`

Eventually it should also be available on `pypi`.

`pip install eniric`

##### Starfish
To calculate precision on the PHOENIX-ACES models using the `aces_precision.py` script you also need to install `Starfish`.
This can be downloaded using the following commands, more info can be found [here](https://github.com/iancze/Starfish):
   
    git clone git@github.com:iancze/Starfish.git
    cd Starfish
    python setup.py build_ext --inplace
    python setup.py develop


### Deriving Precision
To derive the full spectral quality and RV precision for a given spectrum without accounting for telluric lines on a given spectra you would do the following. 
    
    # This is still being implemented July 2018 
    from eniric import RvPrecison
    
    wavelength, flux = ... # spectrum to determine precision for.
    
    # Initialize class with given spectra
    precision = RvPrecision(wavelength, flux)
   
    # Derive spectra quality, Q
    quality = precision.Q()
    # Derive theoretical RV precision 
    rv = precision.rv_prec()

    print("Q =", quality)
    print("RV_1 =", rv)

As the presence of absorption lines in Earth's atmosphere blocks affects the spectral precision.
There are two options to handle this. Complete masking of telluric lines within 30 km/s, reduction in spectral variance by the transmission spectrum.

Two apply this to scenarios use the following...



#### Weight Masking
Three cases: 
- all 1's
- 1s and 0s
- Transmission spectrum
The masking function is squared which only affects the 3rd option, If you want to alter the weigths in a specific way you will need to account for this when deriving the mask.
 