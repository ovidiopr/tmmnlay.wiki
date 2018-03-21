# Introduction

Tmmnlay implements the Transfer-Matrix Method for a multilayer structure as defined in:

1. L.A.A. Pettersson, L.S. Roman, and O. Inganäs, "[Modeling photocurrent action spectra of photovoltaic devices based on organic thin films](https://doi.org/10.1063/1.370757)," J. Appl. Phys. 86, 487-496 (1999).

# Algorithm

Several techniques are possible in order to obtain the reflection and transmission coefficients of the electromagnetic field in multilayered structures, but one of the most elegant approaches is to employ the transfer-matrix method. Multilayer structures with isotropic and homogeneous media and parallel-plane interfaces can be described by 2x2 matrices due to the fact that the equations governing the propagation of the electric field are linear and that the tangential component of the electric field is continuous [1,2]. Consider a plane wave incident from left at a general multilayer structure having _m_ layers between a semi-infinite transparent ambient and a semi-infinite substrate, as schematically described in Fig. 1. Each layer _j_ (_j_ = 1, 2, …, _m_) has a thickness dj and its optical properties are described by its complex index of refraction _&ntilde;<sub>j</sub>_ = _n<sub>j</sub>_ + _i_ _k<sub>j</sub>_ (or, alternatively, by the complex dielectric function _&epsilon;_ = _&epsilon;'<sub>j</sub>_ + _i_ _&epsilon;"<sub>j</sub>_), which is a function of the wavelength (energy) of the incident light.

<a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;\textbf{I}_{jk}=\frac{1}{t_{jk}}\begin{bmatrix}&space;1&space;&&space;r_{jk}\\&space;r_{jk}&space;&&space;1&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\large&space;\textbf{I}_{jk}=\frac{1}{t_{jk}}\begin{bmatrix}&space;1&space;&&space;r_{jk}\\&space;r_{jk}&space;&&space;1&space;\end{bmatrix}" title="\large \textbf{I}_{jk}=\frac{1}{t_{jk}}\begin{bmatrix} 1 & r_{jk}\\ r_{jk} & 1 \end{bmatrix}" /></a>