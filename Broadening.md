# Broadening
Two mechanisms are used to broaden the spectra
- Rotational broadening
    * Convolution of the spectra with a rotational broadening function with a given  `vsini` (in km/s)

- Instrumental resolution/resolving power
  * Convolution by a Gaussian with a FWHM equivalent to the resolving power `R` at each wavelength

When analyzing the spectral libraries, rotational broadening is preformed first, followed by the
 instrumental broadening.

Our convolution functions do not require uniform spacing between points, unlike in other packages.
This means our codes are likely slower but do not change the spectral spacing.

Caching of the convolution stages is performed to avoid re-computaion of this slow component when pssible using `joblib.Memory`. The caching directory defaults to `~/.joblib` but can be changed in the configuration file ´config.yaml`.
