First, install the prerequisites. 

***

On macOS:

I use macports for this, but other methods may work just as well.
```bash
sudo port install gcc7 openmpi-gcc7 hdf5 gsl cmake gmp mpfr fftw-3 +gcc7
sudo port install python27 py27-virtualenv 
```

Next, set the just installed compilers to be the default.
```bash
sudo port select --set mpi openmpi-gcc7-fortran
sudo port select --set gcc mp-gcc7
sudo port select --set python2 python27
```

***

Then, make a virtual environment for Amuse.
```bash
virtualenv-2.7 Amuse2-env
```

This virtual environment ensures you are using the correct modules, and isolates them from other system-installed packages.

To activate the environment, use
```bash
. Amuse2-env/bin/activate
```

From this point, your prompt will have 'Amuse2-env ' in front of it, to indicate that you are using this virtual environment.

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

If you need to enable Cuda and/or other special options, run configure (otherwise, skip this step)
```bash
./configure [--enable-cuda] [--enable-sapporo2]
```

Finally, install Amuse
```bash
[export DOWNLOAD_CODES=1]
python setup.py install
```

Done!