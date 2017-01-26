The purpose of this document is to outline the development priorities and ideas for Cantera. The list is organized roughly by the module to which the idea applies, and there is also a list of changes that we think might be a little easier for a new developer to take on. Although this list isn't necessarily comprehensive, we think its a pretty good idea of what is going on in Cantera development currently. In addition to this list, the [list of issues](https://github.com/Cantera/cantera/issues) is a good place to look for things to work on, and more examples in the [Cantera Jupyter Notebook repository](https://github.com/Cantera/cantera-jupyter) are always welcome.

# Thermodynamic Models - [Issues](https://github.com/Cantera/cantera/issues?q=is%3Aopen+is%3Aissue+label%3AThermo)
* Add more pure fluid models by building an interface to the [CoolProp](https://github.com/CoolProp/CoolProp) library
* Add tests for existing thermodynamic models that are not covered by the existing test suite ([#267](https://github.com/Cantera/cantera/issues/267))

---

# Equilibrium Solvers - [Issues](https://github.com/Cantera/cantera/issues?q=is%3Aopen+is%3Aissue+label%3AEquilibrium)

---

# Chemical Kinetics - [Issues](https://github.com/Cantera/cantera/issues?q=is%3Aopen+is%3Aissue+label%3AKinetics)
* Improve support for handling reduced mechanisms which require side calculations or are implemented as standalone rate evaluation functions, e.g. mechanisms based on the quasi-steady-state approximation.
* Improve reaction path diagrams to be more visually appealing and informative (rewrite in Python?)

---

# 0-D Reactors [Issues](https://github.com/Cantera/cantera/issues?q=is%3Aopen+is%3Aissue+label%3AReactors)
* Implement a wall model with inertia (i.e. acceleration proportional to the pressure difference, instead of velocity)
* Allow pressure and/or temperature to be prescribed as functions of time
* Reformulate FlowReactor to use (unnormalized) mass fractions as the state variables, [in order to resolve integrator issues, same as was done for Reactor and ConstPressureReactor before]
* Add IdealGasFlowReactor, with temperature as the independent variable for the energy equation
* Implement a version of the plug flow reactor that allows for surface chemistry - this becomes a DAE system which would need the SUNDIALS IDAS solver in order to perform the integration.
* Implement a true steady-state solver for 0-D reactors, possibly reusing the 1-D MultiNewton flame solver so that hybrid SS/time-stepping can be used for stability (in the meantime, `advance_to_steady_state` works pretty well).

---

# 1-D Flames [Issues](https://github.com/Cantera/cantera/issues?q=is%3Aopen+is%3Aissue+label%3A%221D+Flames%22) - [Project](https://github.com/Cantera/cantera/projects/2)
* Non-XML based output format for flames and solutions [Card](https://github.com/Cantera/cantera/projects/2#card-776304)
* Clear and consistent naming convention for files and classes [Card](https://github.com/Cantera/cantera/projects/2#card-776226)
* Add a unity-Lewis-number transport option

---

# C++ Base library

---

# C/Fortran Interface
* Add a test suite for the Fortran 90 interface
* Make the reactor network model (or at least a simple version of it, e.g. single, closed, constant volume and constant pressure reactors) available in the Fortran 90 interface, for use when linking to 3rd party CFD codes
* Add documentation for the Fortran interface

---

# Matlab Interface - [Issues](https://github.com/Cantera/cantera/issues?q=is%3Aopen+is%3Aissue+label%3AMatlab)
* Redesign the interface using new-style classes, and use the 'loadlibrary' interface to the Cantera library instead of the 'ctmethods' MEX interface. [Proof of concept](https://gist.github.com/speth/2043f3abc269f5e823158dab917eefab)
* Eliminate the incomplete Matlab 1D toolbox
* Make the Matlab test suite more comprehensive (ideally as part of redesigning the Matlab interface)

---

# Python Interface - [Issues](https://github.com/Cantera/cantera/issues?q=is%3Aopen+is%3Aissue+label%3APython)
* Provide enhanced integration with the IPython notebook (e.g. HTML representations of some types or phase reports, a progress indicator widgets for 1D flame integration, etc.)

---

# Documentation - [Issues](https://github.com/Cantera/cantera/issues?q=is%3Aopen+is%3Aissue+label%3Adocumentation)

---

# General
* New YAML-based input file format to replace both CTI and XML formats. See [format sandbox](https://gist.github.com/speth/3131581)
* Make objects of various types serializable (as YAML)
* Migrate legacy tests (in the `test_problems` directory) to the Google Test framework (in the `test` directory)