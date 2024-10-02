# Section Description

input_file_maker is the section of bst that handles creating and modifying common input files. Currently it is implemented for Gaussian 16 input files with some functionality for Orca input files

# xyz_atom
xyz_atom is a python class that is meant to hold xyz atom data. Each instance is a single atom. its application is mainly in higher complexity classes.

## Attributes

### atom_type (str)
This contains information of the atom type. for example "C" would correspond to a carbon atom.
### x_val (float)
This contains the x position
### y_val (float)
This contains the y position
### z_val (float)
This contains the z position

## Methods
### as_string
returns a formatted string in the format:

   "{self.atom_type} {self.x_val} {self.y_val} {self.z_val}"

### as_array
returns a numpy array in the format:

[[self.atom_type],
 [self.x_val,
  self.y_val,
  self.z_val]]

###