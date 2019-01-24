On "lstar2", the prerequisites for AMUSE are already installed.

To install AMUSE, first make a virtual environment.
```bash
python3 -m venv Amuse3
```

This virtual environment ensures you are using the correct modules, and isolates them from other system-installed packages.

To activate the environment, use
```bash
. Amuse3/bin/activate
```

From this point, your prompt will have 'Amuse3 ' in front of it, to indicate that you are using this virtual environment.

Install the python modules required / recommended for use with Amuse:
```bash
pip install numpy scipy matplotlib nose docutils mpi4py h5py astropy \
  ipython jupyter pandas seaborn healpy cython
```

Next, change to the environment dir and download AMUSE:
```bash
cd Amuse3
git clone https://github.com/amusecode/amuse.git
```

Now, go to your Amuse repository and run configure to set the paths correctly
```bash
cd amuse
./configure
```

Finally, install Amuse
```bash
[export DOWNLOAD_CODES=1]
python setup.py install
```

Done! You can now run Amuse from this virtual environment. For interactive mode, please use either `jupyter-notebook` (for a web interface) or `ipython` (for a terminal interface).