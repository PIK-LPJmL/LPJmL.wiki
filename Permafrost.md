# Permafrost

[[_TOC_]]

## The thermal soil module

LPJmL has an energy balance model, including one-dimensional heat
conduction, convection of latent heat. Freezing and thawing has been
added to better account for soil ice dynamics. The one-dimensional heat
conduction equation is:  

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\partial&space;T_{(x,t)}}{\partial&space;t}=\alpha\cdot\frac{\partial^2T}{\partial&space;x^{2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\partial&space;T_{(x,t)}}{\partial&space;t}=\alpha\cdot\frac{\partial^2T}{\partial&space;x^{2}}" title="\frac{\partial T_{(x,t)}}{\partial t}=\alpha\cdot\frac{\partial^2T}{\partial x^{2}}" /></a>

where:

<a href="https://www.codecogs.com/eqnedit.php?latex=\alpha=\frac{\lambda}{c}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha=\frac{\lambda}{c}" title="\alpha=\frac{\lambda}{c}" /></a>


*&alpha;* is thermal diffusivity, *&lambda;* thermal conductivity, *c*
heat capacity. Soil temperature *T* at position *x* and time *t* is
solved in its finite difference form following Bayazıtoğlu, Yıldız and Özişik,
M. Necati. (1988):
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{&space;T_{m}^{i&plus;1}-T_m^{i}&space;}{\Delta&space;t}=\alpha\cdot\frac{T^i_{m-1}&plus;T^i_{m&plus;1}-2\&space;T^i_m}{(\Delta&space;x)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{&space;T_{m}^{i&plus;1}-T_m^{i}&space;}{\Delta&space;t}=\alpha\cdot\frac{T^i_{m-1}&plus;T^i_{m&plus;1}-2\&space;T^i_m}{(\Delta&space;x)^2}" title="\frac{ T_{m}^{i+1}-T_m^{i} }{\Delta t}=\alpha\cdot\frac{T^i_{m-1}+T^i_{m+1}-2\ T^i_m}{(\Delta x)^2}" /></a>

for soil layers *m*, including a snow layer, and time step *i* with the
following boundary conditions:

<a href="https://www.codecogs.com/eqnedit.php?latex={T_{(m=0,i=0)}=&space;air-temperature,}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?{T_{(m=0,i=0)}=&space;air-temperature,}" title="{T_{(m=0,i=0)}= air-temperature,}" /></a>
  
<a href="https://www.codecogs.com/eqnedit.php?latex={T_{(m=n&plus;1,i)}=T_{(n,i)},}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?{T_{(m=n&plus;1,i)}=T_{(n,i)},}" title="{T_{(m=n+1,i)}=T_{(n,i)},}" /></a>

We assume a heatflux of zero below the lowest soil layer. The largest
possible, numerically still stable time step *&Delta;t* is calculated
depending on *&Delta;x*, which is given by soil layering and soil
thermal diffusivity *&alpha;* (Bayazıtoğlu, Yıldız and Özişik, M. Necati. 1988): 
with  

<a href="https://www.codecogs.com/eqnedit.php?latex=r=\frac{\alpha&space;\Delta&space;t}{(\Delta&space;x)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r=\frac{\alpha&space;\Delta&space;t}{(\Delta&space;x)^2}" title="r=\frac{\alpha \Delta t}{(\Delta x)^2}" /></a>

equation for temp_change becomes:  

<a href="https://www.codecogs.com/eqnedit.php?latex=T_m^{i&plus;1}=r\cdot(T_{m-1}^i&plus;T_{m&plus;1}^i&plus;(1-2r)T_m^i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?T_m^{i&plus;1}=r\cdot(T_{m-1}^i&plus;T_{m&plus;1}^i&plus;(1-2r)T_m^i)" title="T_m^{i+1}=r\cdot(T_{m-1}^i+T_{m+1}^i+(1-2r)T_m^i)" /></a>

For numerical stability, (*1-2r*) needs to be *> 0*, so that *r &#8804;
0.5* as *&Delta;x* is given from soil depth and *&alpha;* can be
calculated from soil properties. The maximum stable *&Delta;t* can be
calculated:

<a href="https://www.codecogs.com/eqnedit.php?latex={\Delta&space;t}&space;\le&space;\frac{(\Delta&space;x)^2}{2\cdot\alpha}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?{\Delta&space;t}&space;\le&space;\frac{(\Delta&space;x)^2}{2\cdot\alpha}" title="{\Delta t} \le \frac{(\Delta x)^2}{2\cdot\alpha}" /></a>

For the diurnal temperature range after Parton and Logan, 1981, at least
4 time steps per day are calculated and the maximum time steps are
defined to be 40 per day.  
Heat capacity (*c* in *J/K*) of the soil is calculated as the sum of the
volumetric-specific heat capacities (in *J/(m^3 \cdot K*)) of soil
minerals *c<sub>m</sub>=1.9259 x 10<sup>6</sup>*, soil water content *c<sub>w</sub>=4.2 x
10^6* and soil ice content *c<sub>i</sub>=2.1 x 10<sup>6</sup>* and their
corresponding shares (in *m<sup>3</sup>*) of the soil bucket:  

<a href="https://www.codecogs.com/eqnedit.php?latex=c=c_m\cdot&space;m_m&plus;c_w\cdot&space;m_w&plus;c_i\cdot&space;m_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c=c_m\cdot&space;m_m&plus;c_w\cdot&space;m_w&plus;c_i\cdot&space;m_i" title="c=c_m\cdot m_m+c_w\cdot m_w+c_i\cdot m_i" /></a>

The heat capacity of air is neglected because of its comparatively low
value. Thermal conductivity *&lambda;* is calculated following Johansen,
1977. Sensible and latent heat fluxes are calculated explicitly for the
snow layer by assuming a constant snow density of *0.3 t/m<sup>3</sup>* and the
resulting thermal diffusivity of *3.17 x 10<sup>-7</sup> m<sup>2</sup>/s*.
Sublimation is assumed to be 0.1 mm/d. The active layer thickness
represents the depth of maximum thawing of the year. Freezing depth is
calculated by assuming that the fraction of frozen water is congruent
with the frozen soil bucket. The 0°C-isotherme within a layer is
estimated by assuming a linear temperature gradient within the layer and
this fraction of heat is assumed to be used for the thawing respectively
freezing process. Temperature represents the amount of thermal energy
available, whereas heat transport represents the movement of thermal
energy into the soil by rain and melt water. Precipitation and
percolation energy and energy which is determined by the temperature
difference of the temperature of the above layer or the air temperature
for the upper layer and the temperature of the below layer is assumed to
be used for conversion of latent heat fluxes first and the residual
energy is used to increase soil temperature. The soil temperature is
initialized at the beginning of the spinup simulation by the mean annual
temperature.

## Technical Notes

### Main function(s)

source:trunk/src/soil/soiltemp.c

### Input and parameters

Parameters are defined in source:trunk/par/soil_new.par


## References:  

Bayazıtoğlu, Yıldız and Özişik, M. Necati. (1988):, ‘Elements of heat
transfer’, McGraw-Hill, New York, 1988. ISBN 0070041547.

Parton, W.~J. & Logan, J.~A., 1981, \`A model for diurnal variation in
soil and air temperature’, Agricultural Meteorology, 23(0),~205—216.

Johansen, O.. 1977, ‘Thermal conductivity of soils’, PhD thesis,
University of Trondheim, Trondheim, Norway.
