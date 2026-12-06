# mlpy
MLPY is a Molecular Dynamics, Crystal Structure Search and Phonon calculations Library with Fair-Chem machine learning poteintial

## Features
- Geometry optimization
- Molecular dynamics
- Phonon calculations
- Search for Crystal structure 
- Future
  - NEB calculations

## Usages
see ```test/```

## Installation

```shell
conda create -n mlplib_env python=3.10
conda activate mlplib_env
pip install torch==2.4.1
pip install phonopy==2.33.4
pip install setuptools setuptools_scm
pip install \
  "scikit-build-core<0.10" \
  "nanobind<2.10" \
  cmake ninja wheel
pip install phonopy==3.11.2
pip install ninja
pip install torch-scatter==2.1.2 --no-build-isolation
pip install torch-sparse==0.6.18 --no-build-isolation
git clone https://github.com/nkitamuraQC/mlplib.git
cd mlplib
pip install -e .
pip install -r requirements.txt
```
