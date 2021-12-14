# Welcome to Arrow's wiki!

## Installation and Compilation
Make sure you have installed MPI.
```
git clone --recursive https://github.com/QMC-Cornell/shci
cd shci
make -j
```
If using intel compiler, compile with `make -f Makefile.intel -j`.

## Example Run
All you need as input are `config.json` and `FCIDUMP` files. 

Example inputs and outputs for carbon and chromium atoms and nitrogen molecule are in the `examples/` directory.

To run other systems, you will have to obtain an integrals file, `FCIDUMP`, and modify the values in `config.json` accordingly.
Many software packages can generate `FCIDUMP`, such as [`PySCF`](https://github.com/sunqm/pyscf) and [`Molpro`](https://www.molpro.net/).

If running a system with > 128 orbitals, open `shci/src/det/half_det.h` and change the line `#define N_CHUNKS 2` to a number so that N_CHUNKS * 64 >= n_orb before compiling.

Arrow uses hybrid MPI+OpenMP parallelization. Run 1 MPI process per node and number of OpenMP threads per node = # cores/ # nodes.

This command runs with one node:
```
mpirun -n 1 <path_to_executable>
```

Note: When using one node, make sure there is only one MPI process. When using multiple nodes, make sure all threads are running on each node.

## SHCI Calculations

## Orbital Optimization
The optimization routine performs orthogonal transformations among the molecular orbitals to lower the variational energy.
The arguments for orbital optimization should be specified in the `optimization` block in `config.json`.

* `natorb_iter`: number of natural orbital iterations.*  Default: 1.
* `optorb_iter`: number of iterations of full orbital optimization. Default: 20.
* `micro_iter`: number of micro-iterations where the determinants are not re-selected. Default: 0.
* `rotation_matrix`: whether to write out the orbital rotation matrix. Default: false.
* `method`: what optimization method to use. See comparison of the various methods in [this paper](https://pubs.acs.org/doi/abs/10.1021/acs.jctc.1c00385). Implementation details are in `src/chem/optimization.cc`.
> * `amsgrad`: AMSGrad method.
> * `newton`: Newton's method.
> * `appnewton`: Newton's method with the orbital Hessian matrix approximated by its diagonal.
> * `bfgs`: block matrix inversion with the BFGS method.
* `accelerate`: use overshooting to accelerate convergence in optimization, default: false. Specific to `method`: `app_newton` and `newton`.
* `parameters` block: optimization parameters specific to each `method` that can be fine tuned.

An example input that uses the accelerated diagonal Newton's method is:
~~~
  "optimization":{
          "method":"appnewton",
          "accelerate": true,
          "natorb_iter": 1,
          "optorb_iter":20
  }
~~~
An example input that uses the BFGS method with alternating macro- and micro-iterations is:
~~~
  "optimization":{
          "method":"bfgs",
          "natorb_iter": 1,
          "optorb_iter":10,
          "micro_iter": 1
  }
~~~

The FCIDUMP file is written out for natural orbitals as `FCIDUMP_natorb` and for optimized orbitals as `FCIDUMP_optorb`. By default, Arrow prints out `FCIDUMP_optorb` every 4 iterations if the energy goes down monotonically. `FCIDUMP_optorb` will not be written out if the current energy is higher than the lowest energy so far and will instead keep on iterating until it reaches some energy lower than the lowest so far. See the implementation logic in `optimization_run()` in `src/solver/solver.h`.

## Active Space Calculations
One can partition the set of orbitals into active and virtual orbitals and restrict all excitations to be within the active space. To do this, set `chem/active_space` to true and specify the number of active orbitals in each irrep in `chem/irrep_active_space` and the program will automatically set the lowest energy orbitals in each irrep to be the active orbitals.
~~~
  "chem": {
    "point_group": "D2h",
    "active_space": true,
    "irrep_active_space": [6,3,3,1,6,3,3,1]
  },
  "reorder_orbs": false,
~~~

Note that currently `reorder_orbs` needs to be set to false manually to ensure that the orbital order (based on one-determinant orbital energies) stays the same for the optimization run and the final run. 
