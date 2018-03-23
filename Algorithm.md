## Introduction

For the implementation of the Transfer-Matrix Method in tmmnlay I have followed the notation described here:

1. L.A.A. Pettersson, L.S. Roman, and O. Inganäs, "[Modeling photocurrent action spectra of photovoltaic devices based on organic thin films](https://doi.org/10.1063/1.370757)," J. Appl. Phys. 86, 487-496 (1999).

## Algorithm

Several techniques are possible in order to obtain the reflection and transmission coefficients of the electromagnetic field in multilayered structures, but probably the most elegant approaches is to employ the transfer-matrix method. Multilayer structures with isotropic and homogeneous media and parallel-plane interfaces can be described by 2&times;2 matrices due to the fact that the equations governing the propagation of the electric field are linear and that the tangential component of the electric field is continuous [1,2]. Consider a plane wave incident from left at a general multilayer structure having _m_ layers between a semi-infinite transparent ambient and a semi-infinite substrate, as schematically described in Fig. 1. Each layer _j_ ( _j_ = 1, 2, …, _m_ ) has a thickness _d<sub>j</sub>_ and its optical properties are described by its complex index of refraction _n<sub>j</sub>_ = _n<sub>j</sub>_ + _i_ _k<sub>j</sub>_ (or, alternatively, by the complex dielectric function _&epsilon;_ = _&epsilon;'<sub>j</sub>_ + _i_ _&epsilon;"<sub>j</sub>_), which is a function of the wavelength (energy) of the incident light.

The optical electric field at any point in the system can be resolved into two components corresponding to the resultant total electric field; one component propagating in the positive _x_ direction and one in the negative _x_ direction, which at a position _x_ in layer _j_ are denoted **E**<sub>0</sub><sup>+</sup>(_x_) and **E**<sub>0</sub><sup>-</sup>(_x_), respectively. An interface matrix (matrix of refraction) then describes each interface in the structure:

|<img src="https://latex.codecogs.com/gif.latex?\textbf{I}_{jk}=\frac{1}{t_{jk}}\begin{bmatrix}&space;1&space;&&space;r_{jk}\\&space;r_{jk}&space;&&space;1&space;\end{bmatrix}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(1)|
|:---|---:|

where _t<sub>jk</sub>_ and _r<sub>jk</sub>_ are the Fresnel complex transmission and reflection coefficients at interface _jk_. For light with the electric field perpendicular to the plane of incidence (s-polarized or TE waves) the Fresnel complex reflection and transmission coefficients are defined by:

|<img src="https://latex.codecogs.com/gif.latex?r_{jk}^{TE}=\frac{n_{j}\cos(\theta_{j})-n_{k}\cos(\theta_{k})}{n_{j}\cos(\theta_{j})&plus;n_{k}\cos(\theta_{k})}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(2a)|
|:---|---:|

|<img src="https://latex.codecogs.com/gif.latex?t_{jk}^{TE}=\frac{2n_{j}\cos(\theta_{j})}{n_{j}\cos(\theta_{j})&plus;n_{k}\cos(\theta_{k})}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(2b)|
|:---|---:|

and for light with the electric field parallel to the plane of incidence (p-polarized or TM waves) as:

|<img src="https://latex.codecogs.com/gif.latex?r_{jk}^{TM}=\frac{n_{j}\cos(\theta_{k})-n_{k}\cos(\theta_{j})}{n_{j}\cos(\theta_{k})&plus;n_{k}\cos(\theta_{j})}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(3a)|
|:---|---:|

|<img src="https://latex.codecogs.com/gif.latex?t_{jk}^{TM}=\frac{2n_{j}\cos(\theta_{j})}{n_{j}\cos(\theta_{k})&plus;n_{k}\cos(\theta_{j})}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(3b)|
|:---|---:|

being cos(_&theta;<sub>j</sub>_)&nbsp;=&nbsp;(1&nbsp;-&nbsp;_n<sub>0</sub>_<sup>2</sup>&nbsp;sin<sup>2</sup>(_&theta;<sub>0</sub>_)/_n<sub>j</sub>_<sup>2</sup>&nbsp;)<sup>1/2</sup>, _n<sub>0</sub>_ the refractive index of the transparent ambient, _&theta;<sub>0</sub>_ the angle of incidence, and _&theta;<sub>j</sub>_ the angle of refraction in the layer _j_. The layer matrix (phase matrix) describing the propagation through layer _j_ can be written as:

|<img src="https://latex.codecogs.com/gif.latex?\textbf{L}_{j}=\begin{bmatrix}e^{-i\xi_{j}d_{j}}&0\\0&e^{i\xi_{j}d_{j}}\end{bmatrix}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(4)|
|:---|---:|

where _&xi;<sub>j</sub>_&nbsp;=&nbsp;2&pi;_n<sub>j</sub>&nbsp;_cos(_&theta;<sub>j</sub>_)/_&lambda;_, _&lambda;_ is the wavelength of light in vacuum and _&beta;<sub>j</sub>_&nbsp;=&nbsp;_&xi;<sub>j</sub>_&nbsp;_d<sub>j</sub>_ is the phase factor of layer _j_, which represents the phase change experienced by the wave as it traverses the layer. Now, by using the interface matrix and the layer matrix described in Eqs. (1) and (4), we can obtain the total system transfer matrix (scattering matrix) **S**, which relates the electric field at ambient side and substrate side by:

|<img src="https://latex.codecogs.com/gif.latex?\begin{bmatrix}\textbf{E}_{0}^{&plus;}\\\textbf{E}_{0}^{-}\end{bmatrix}=\textbf{S}\begin{bmatrix}\textbf{E}_{m&plus;1}^{&plus;}\\\textbf{E}_{m&plus;1}^{-}\end{bmatrix}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(5)|
|:---|---:|

and **S** can be written as:

|<img src="https://latex.codecogs.com/gif.latex?\textbf{S}=\begin{bmatrix}S_{11}&S_{12}\\S_{21}&S_{22}\end{bmatrix}=\left(\prod_{l=1}^{m}\textbf{I}_{(l-1)l}\textbf{L}_{l}\right)\cdot\textbf{I}_{m(m&plus;1)}"/>|&nbsp;&nbsp;(6)|
|:---|---:|

When light is incident from the ambient side in the positive _x_ direction there is no wave propagating in the negative _x_ direction inside the substrate, which means that **E**<sup>-</sup><sub>m+1</sub>&nbsp;=&nbsp;0. For the total layered structure the resulting complex reflection and transmission coefficients can be expressed by using the matrix elements of the total system transfer matrix of Eq. (6) as:

|<img src="https://latex.codecogs.com/gif.latex?r=\frac{\textbf{E}_{0}^{-}}{\textbf{E}_{0}^{&plus;}}=\frac{S_{21}}{S_{11}}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(7a)|
|:---|---:|

|<img src="https://latex.codecogs.com/gif.latex?t=\frac{\textbf{E}_{m&plus;1}^{&plus;}}{\textbf{E}_{0}^{&plus;}}=\frac{1}{S_{11}}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(7b)|
|:---|---:|

Equation (7) is valid for both, TE and TM, polarizations and the total transmittance and reflectance can be calculated as _r_&nbsp;=&nbsp;(_r_<sup>TE</sup>&nbsp;+&nbsp;_r_<sup>TM</sup>)/2 and _t_&nbsp;=&nbsp;(_t_<sup>TE</sup>&nbsp;+&nbsp;_t_<sup>TM</sup>)/2, respectively. Now, in order to calculate the internal electric field in layer _j_, the layer system can be divided into two subsets, separated by layer _j_, which means that the total system transfer matrix can
be written as:

|<img src="https://latex.codecogs.com/gif.latex?\textbf{S}=\textbf{S}_{j}^{'}\textbf{L}_{j}\textbf{S}_{j}^{''}"/>|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(8)|
|:---|---:|

### References
1. R.M.A. Azzam and N.M. Bashara, _Ellipsometry and Polarized Light_ (North Holland, 1977).
2. A. Richter and J. Sturm, "Dielectric and optical properties of C<sub>60</sub> material studied by ellipsometry and quantitative IR and UV/VIS spectroscopy," Appl. Phys. A 61, 163-170 (1995).
