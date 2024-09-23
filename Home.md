# Project Description

ben-sci-tools (bst) is a set of python tools that allows for more streamlined interaction with some of the computational chemistry tools we use in the Vyas research lab. Much of this package is developed to interact with Gaussian16 at the moment but it is hoped that we add tools for ORCA as we transition. It should be noted that [cclib](https://cclib.github.io/) has many base features already and it is encouraged to use them for file scraping when possible. There is also some functionality for LAMMPS as well as some quality of life tools for making plots and processing data.

I encourage you to fork this project and add stuff you use regularly and are tired of dragging around.

# Installing ben-sci-tools

bst is published on pypi which means it is a pip installable package. Activate the environment you would like to install bst into use the command:

`pip install ben-sci-tools`

because this is a small package that is designed to fit needs as needed it will receive updates fairly often. To update simply use the command:

`pip install --upgrade ben-sci-tools`

# Current Features and Tools

xyz_atom

xyz_molecule

g16_input

orca_input

outfile_scrapers

Lammps_output_reading

plotting_formatting

Color_Dictionaries

# Contributing