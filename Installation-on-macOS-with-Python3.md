First, install the prerequisites. 

***

On macOS:

I use macports for this, but other methods may work just as well.
```bash
sudo port install gcc7 openmpi-gcc7 hdf5 gsl cmake gmp mpfr fftw-3 +gcc7
sudo port install python36 py36-virtualenv 
```

Next, set the just installed compilers to be the default.
```bash
sudo port select --set mpi openmpi-gcc7-fortran
sudo port select --set gcc mp-gcc7
sudo port select --set python3 python36
```

---

On Ubuntu (17.10): (INCOMPLETE)

sudo apt-get install python3 python3-dev python3-venv openmpi-bin

---

With Anaconda:

TBA

***

Then, make a virtual environment for Amuse.
```bash
python3 -m venv Amuse-env
```

This virtual environment ensures you are using the correct modules, and isolates them from other system-installed packages.

To activate the environment, use
```bash
. Amuse-env/bin/activate
```

From this point, your prompt will have 'Amuse-env ' in front of it, to indicate that you are using this virtual environment.

Install the python modules required by Amuse:
```bash
pip install numpy scipy matplotlib nose docutils mpi4py h5py
```

Also, install any additional modules you might want to use, like Astropy:
```bash
pip install astropy jupyter
```

Modules needed for some of the textbook examples:

```bash
pip install pandas seaborn
```

Now, go to your Amuse repository
```bash
cd $AMUSEDIR
```

Run configure to set the paths correctly
```bash
./configure [--enable-cuda] [--enable-sapporo2]
```

Finally, install Amuse
```bash
[export DOWNLOAD_CODES=1]
python setup.py install
```

Done!