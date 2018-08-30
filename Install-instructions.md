#### OS
Eniric has been tested to work on both  **Linux** and **Windows**.

### Installation
You can install *eniric* using `pip`:

    pip install eniric

or to get the current `master` branch

`pip install https://github.com/jason-neal/eniric`

It is recommended to use a conda or virtualenv environment.
To use the most up-to-date packages install requirements from the `requirements.txt` file

    git clone https://github.com/jason-neal/eniric
    cd eniric
    pip install -r requirements.txt

#### Starfish
Eniric makes use of `Starfish`s' `GridTools` to load the synthetic library PHOENIX-ACES/BT-Settl models.
`Starfish` is only a requirement if using the `eniric.utilities.load_aces_spectrum`, `eniric.utilities.load_btsettl_spectrum` functions or the `aces_precision.py` script.

`Starfish` can be downloaded and installed using the following commands, more info can be found [here](https://github.com/iancze/Starfish):
   
    git clone git@github.com:iancze/Starfish.git
    cd Starfish
    python setup.py build_ext --inplace
    python setup.py develop

If are using Windows you will need to clone my fork of `Starfish` and checkout the `windows` branch

    git https://github.com/jason-neal/Starfish
    cd Starfish
    git checkout windows
    python setup.py build_ext --inplace
    python setup.py develop

#### Requirements
The requirements for eniric are:
- astropy
- joblib
- matplotlib
- multiprocess
- numpy
- pandas
- pyyaml
- scipy
- Starfish*
- tqdm

Other requirements required for Starfish are:
- corner
- cython
- emcee
- h5py
- scikit-learn

There are no specific version requirements but the most recent version are pinned in `requirements.txt`
to install these you will need to run
     `pip install -r requirements.txt` 
from the cloned repo.
