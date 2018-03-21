## Introduction

Tmmnlay implements the Transfer-Matrix Method for a multilayer structure as defined in:

1. L.A.A. Pettersson, L.S. Roman, and O. Inganäs, "[Modeling photocurrent action spectra of photovoltaic devices based on organic thin films](https://doi.org/10.1063/1.370757)," J. Appl. Phys. 86, 487-496 (1999).

## Algorithm

Several techniques are possible in order to obtain the reflection and transmission coefficients of the electromagnetic field in multilayered structures, but one of the most elegant approaches is to employ the transfer-matrix method. Multilayer structures with isotropic and homogeneous media and parallel-plane interfaces can be described by 2x2 matrices due to the fact that the equations governing the propagation of the electric field are linear and that the tangential component of the electric field is continuous [1,2]. Consider a plane wave incident from left at a general multilayer structure having _m_ layers between a semi-infinite transparent ambient and a semi-infinite substrate, as schematically described in Fig. 1. Each layer _j_ ( _j_ = 1, 2, …, _m_ ) has a thickness _d<sub>j</sub>_ and its optical properties are described by its complex index of refraction _&ntilde;<sub>j</sub>_ = _n<sub>j</sub>_ + _i_ _k<sub>j</sub>_ (or, alternatively, by the complex dielectric function _&epsilon;_ = _&epsilon;'<sub>j</sub>_ + _i_ _&epsilon;"<sub>j</sub>_), which is a function of the wavelength (energy) of the incident light.

The optical electric field at any point in the system can be resolved into two components corresponding to the resultant total electric field; one component propagating in the positive _x_ direction and one in the negative _x_ direction, which at a position _x_ in layer _j_ are denoted **E**<sub>0</sub><sup>+</sup>(_x_) and **E**<sub>0</sub><sup>-</sup>(_x_), respectively. An interface matrix (matrix of refraction) then describes each interface in the structure:

|<img src="https://latex.codecogs.com/gif.latex?\textbf{I}_{jk}=\frac{1}{t_{jk}}\begin{bmatrix}&space;1&space;&&space;r_{jk}\\&space;r_{jk}&space;&&space;1&space;\end{bmatrix}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(1)|
|:---|---:|

where _t<sub>jk</sub>_ and _r<sub>jk</sub>_ are the Fresnel complex transmission and reflection coefficients at interface _jk_. For light with the electric field perpendicular to the plane of incidence (s-polarized or TE waves) the Fresnel complex reflection and transmission coefficients are defined by:

|<img src="https://latex.codecogs.com/gif.latex?r_{jk}^{TE}=\frac{q_{j}-q_{k}}{q_{j}&plus;q_{k}}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(2a)|
|:---|---:|

|<img src="https://latex.codecogs.com/gif.latex?t_{jk}^{TE}=\frac{2q_{j}}{q_{j}&plus;q_{k}}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(2b)|
|:---|---:|

and for light with the electric field parallel to the plane of incidence (p-polarized or TM waves) as:

|<img src="https://latex.codecogs.com/gif.latex?r_{jk}^{TM}=\frac{\tilde{n}_{j}^{2}q_{k}-\tilde{n}_{k}^{2}q_{j}}{\tilde{n}_{j}^{2}q_{k}&plus;\tilde{n}_{k}^{2}q_{j}}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(3a)|
|:---|---:|

|<img src="https://latex.codecogs.com/gif.latex?t_{jk}^{TM}=\frac{2\tilde{n}_{j}\tilde{n}_{k}q_{j}}{\tilde{n}_{j}^{2}q_{k}&plus;\tilde{n}_{k}^{2}q_{j}}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(3b)|
|:---|---:|


