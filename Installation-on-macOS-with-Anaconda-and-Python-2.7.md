This works only partially, since the Anaconda version of OpenMPI was built without support for Fortran. As a result, Fortran codes will fail to build.

Download miniconda from https://conda.io/miniconda.html and install it:

```bash
sh Miniconda2-latest-MacOSX-x86_64.sh
```

We will assume you use the default path (/Users/{USERNAME}/miniconda2), but any path is fine.

Please make sure you add Conda to your path, as the installer suggests you to do.

Then, install the AMUSE prerequisites:

```bash
conda install gcc
conda install mpi4py numpy h5py nose docutils \
    matplotlib ipython jupyter cython gsl gmp mpfr

conda install -c conda-forge fftw 
```

Clone the AMUSE repository, configure, and install:

```bash
git clone https://github.com/amusecode/amuse.git

./configure
make
```