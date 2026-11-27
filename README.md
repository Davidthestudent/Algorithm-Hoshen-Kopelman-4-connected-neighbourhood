# Hoshen-Kopelman cluster labelling and percolation

Notebook `Clasters ver 1.ipynb`: a random binary lattice is generated with occupation probability `p`, clusters of occupied cells are labelled with the Hoshen-Kopelman algorithm using a 4-connected neighbourhood (union-find over left and top neighbours), and the lattice is tested for percolation, that is whether one cluster connects the top edge to the bottom edge.

Pure NumPy. Written for a computational-physics exercise; the archived repository `Perculate-or-not-` held an earlier copy of the same notebook.
