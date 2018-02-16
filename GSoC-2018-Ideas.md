# Introduction

The page contains a list of ideas for students applying to Google Summer of Code 2018. Cantera is participating under the NumFOCUS umbrella, so students should apply to the NumFOCUS organization. The NumFOCUS organization has several tips for your application, see [here](https://github.com/numfocus/gsoc/blob/master/CONTRIBUTING-students.md).

The following ideas are not organized in any particular fashion at the moment. Each idea lists the work to be done, the difficulty, any required basic knowledge, and the project mentors so you can contact them.

---

## Re-implement the Matlab interface

**Idea**

We currently have a Matlab interface to the C++ core library, based on the "mex" extension interface, but it is difficult to maintain. We would like to look at ways of replacing this interface. Options under consideration include using the "loadlibrary" interface to more directly call Cantera's C wrapper functions, or by using Matlab to import/call the Python interface.

**Difficulty**

Medium

**Required Knowledge**

C/C++/Matlab or Matlab/Python, depending on which option is pursued.

**Mentors**

[@bryanwweber][bww]

## Implement GPU solver for reactor simulations using SUNDIALS 3.1 interface

**Idea**

The matrices representing the systems of equations in Cantera are generally solved using SUNDIALS. Newer versions of [SUNDIALS][SUNDIALS] have a better interface to integrate with heterogeneous computing environments. This project will add GPU support to Cantera for reactor network integration.

**Difficulty**

Medium

**Required Knowledge**

C++, CUDA/OpenCL

**Mentors**

[@kyleniemeyer][ken]

## Implement GPU solver for 1D flame simulations

**Idea**

Solving 1D flame problems in Cantera requires the solution of linear systems with large, banded matrices. This problem is well-suited to GPUs, but current GPU libraries do not implement algorithms for this particular matrix structure. This project involves the implementation of standard algorithms for solving such systems on the GPU, and then using this algorithm within Cantera's 1D flame solver.

**Difficulty**

Hard

**Required knowledge**

C++, CUDA/OpenCL, Linear algebra/matrix computations

**Mentors**

[@speth][speth]
[@kyleniemeyer][ken]

## Implement a steady-state solver for 0-D systems

**Idea**

Cantera can solve systems of equations representing physically zero-dimensional (i.e., time dependent-only) or one-dimensional (i.e., time + space) systems. The solution of the 1-D problems is done under the assumption of steady state, resulting in a differential-algebraic system of equations to solve. There is a solver implemented in Cantera as part of the 1-D code that solves these problems. 0-D systems can either be transient or steady state, represented by an ODE or algebraic equation respectively; at the moment, the only way to achieve solutions of the steady state problem is to integrate the transient problem until properties stop changing. We would like to modify or implement the existing steady-state 1-D solver for 0-D systems

**Difficulty**

Medium-Hard

**Required Knowledge**

C++

**Mentors**

[@bryanwweber][bww]

# Fix up Mixmaster

**Idea**

Mixmaster is our (very simple) GUI to access a limited subset of Cantera's functionality. It would be useful if this GUI were... well, useful. At the moment, it may be broken (not sure, haven't tried it recently), it cannot be installed on user systems very easily (it is a Python package, but missing the installation infrastructure), and it would be nice if it were extended with a bit more functionality

**Difficulty**

Easy

**Required Knowledge**

Python

**Mentors**

[@bryanwweber][bww]

## Reproducible packaging

**Idea**

We target all three major platforms with a variety of binary packages for people to install. This includes Homebrew and (although it's currently broken) Macports on macOS, a PPA on Ubuntu, MSI installers for Windows, and conda packages for all platforms. The infrastructure to build these packages needs help to be more reproducible and be upgraded, potentially to work with CI services. We would also like a pip package, which should be possible but hasn't been tried yet.

**Difficulty**

Easy

**Required Knowledge**

Python, conda (bonus)

**Mentors**

[@bryanwweber][bww]

## Improve Jupyter notebook integration

There is room to provide more integration between Cantera and Jupyter notebooks to enhance the interactive user experience in this environment. This project could start with things like HTML representations phase "reports", and extend to things like progress indicator widgets for reactor network or 1D flame integration. Another possibility would be generating notebook examples with slider based UIs for running common calculations.

**Difficulty**
Easy

**Required Knowledge**

Python

**Mentors**

[@bryanwweber][bww]

# Implement a plug flow reactor model with surface chemistry

The existing plug flow reactor model does not allow for surface reactions. The first step of this project would be to derive a general set of governing equations for such a model. The implementation of the solver for this model would then be the first application of the [SUNDIALS][SUNDIALS] IDA solver for differential-algebraic equations within Cantera.

**Difficulty**
Medium-Hard

**Required Knowledge**

C++, Fluid Mechanics, Combustion Chemistry (bonus)

**Mentors**

[@rwest][rwest]


## Implement an interface to the CoolProp library

Cantera currently provides equations of state for a limited number of pure substances covering the liquid/vapor/supercritical regions. The goal of this project would be to introduce a new class to wrap the [CoolProp](https://coolprop.org) library and provide access to its large range of equations of state within Cantera.

**Difficulty**
Medium

**Required Knowledge**

C++

**Mentors**



[SUNDIALS]: https://computation.llnl.gov/projects/sundials
[bww]: https://github.com/bryanwweber
[speth]: https://github.com/speth
[ken]: https://github.com/kyleniemeyer
[rwest]: https://github.com/rwest