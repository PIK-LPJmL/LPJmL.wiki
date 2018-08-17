# Petpar

[[_TOC_]]

## Daylength

|            |                                                  |
| ---------- | ------------------------------------------------ |
| *u &#8804; -v*| *daylength=0*                                    |
| *-v<u<v* | *daylength=24 &middot; arccos(-u/v) &middot; 1/&pi;* |
| *u &#8805; v*  | *daylength=24*                                   |

## PAR: Photosynthetically Active Radiation

*PAR* is Photosynthetically Active Radiation *[Wm<sup>-2</sup>]*. It is
assumed to be 50% of shortwave incoming solar radiation (Prentice et
al., 1993; Haxeltine and Prentice, 1996).  
*FPAR* is the Fraction of absorbed *PAR*, dimensionless [0-1]  
*APAR = PAR &middot; FPAR*

according to Prentice et al. 1993, daily short-wave radiation is  
<a href="https://www.codecogs.com/eqnedit.php?latex=rs_{day}&space;=&space;2&space;\cdot&space;w&space;\cdot&space;(&space;u\cdot&space;\arccos(-u/v)&space;&plus;&space;v\cdot\sin(\arccos(-u/v))&space;)&space;\cdot&space;k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?rs_{day}&space;=&space;2&space;\cdot&space;w&space;\cdot&space;(&space;u\cdot&space;\arccos(-u/v)&space;&plus;&space;v\cdot\sin(\arccos(-u/v))&space;)&space;\cdot&space;k" title="rs_{day} = 2 \cdot w \cdot ( u\cdot \arccos(-u/v) + v\cdot\sin(\arccos(-u/v)) ) \cdot k" /></a>
and par is  
<a href="https://www.codecogs.com/eqnedit.php?latex=par&space;=&space;w\cdot&space;(u\cdot&space;\arccos(-u/v)&plus;v\cdot&space;\sin(\arccos(-u/v)))\cdot&space;k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?par&space;=&space;w\cdot&space;(u\cdot&space;\arccos(-u/v)&plus;v\cdot&space;\sin(\arccos(-u/v)))\cdot&space;k" title="par = w\cdot (u\cdot \arccos(-u/v)+v\cdot \sin(\arccos(-u/v)))\cdot k" /></a>,  
because <a href="https://www.codecogs.com/eqnedit.php?latex=par&space;=&space;rs_{day}&space;\cdot&space;0.5" target="_blank"><img src="https://latex.codecogs.com/gif.latex?par&space;=&space;rs_{day}&space;\cdot&space;0.5" title="par = rs_{day} \cdot 0.5" /></a>

in LPJmL code is implemented
as:

|            |                                                                              |
| ---------- | ---------------------------------------------------------------------------- |
| *u &#8804; -v* | *par=0*                                                                      |
| *-v<u<v* | *par=w &middot; (u &middot; arccos(-u/v)+v &middot; sin(arccos(-u/v))) &middot; k* |
| *u &#8805; v*  | *par=w &middot; u &middot; &pi; &middot; k*                                           |

## PET: Potential Evapotranspiration

The evapotranspiration rate from a reference surface, not short of
water, is called the reference crop evapotranspiration or reference
evapotranspiration and is denoted as ET0. The reference surface is a
hypothetical grass reference crop with specific characteristics. The use
of other denominations such as potential ET is strongly discouraged due
to ambiguities in their definitions (however in LPJmL it is called
potential ET, and in this page as well : ) ). The concept of the
reference evapotranspiration was introduced to study the evaporative
demand of the atmosphere independently of crop type, crop development
and management practices (Allen et al., 1998).

Meteorologists have developed a wide variety of formulae for estimating
Potential Evapotranspiration (e.g., Thornthwaite, 1948; Penman, 1948;
Turc, 1954; Priestley and Taylor, 1972), based entirely on weather
variables (Jarvis and McNaughton, 1986).

In LPJmL code, *pet* (*kg H<sub>2</sub>O m^<sup>-2</sup> d<sup>-1</sup> or mm d<sup>-1</sup>*)
equation is in the form of the Priestley-Taylor
equation:

<a href="https://www.codecogs.com/eqnedit.php?latex=pet=\frac{s}{(s&plus;\gamma_t(T))}\cdot\frac{(2\cdot&space;par)}{\lambda(T)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?pet=\frac{s}{(s&plus;\gamma_t(T))}\cdot\frac{(2\cdot&space;par)}{\lambda(T)}" title="pet=\frac{s}{(s+\gamma_t(T))}\cdot\frac{(2\cdot par)}{\lambda(T)}" /></a>

Where *&gamma;<sub>t</sub>* (*Pa K<sup>-1</sup>*) is the psychrometer constant,
approximately *65 Pa K<sup>-1</sup>*; *&lambda;* (*J kg<sup>-1</sup>*) is the latent
heat of vaporization of water, approximately *2.5 times 10^6 J
kg<sup>-1</sup>*; *par* (*MJ d<sup>-1</sup>*) is multiplied by 2, because it is assumed
to be 50% of shortwave incoming solar radiation (*2 &middot; par =
rs<sub>day</sub>, daily total net radiation flux*); *s* (*Pa K<sup>-1</sup>*) is the
rate of increase of saturated vapor pressure with temperature *T*,
computed as:

<a href="https://www.codecogs.com/eqnedit.php?latex=s=2.503\times&space;10^6\cdot\exp((17.269\cdot&space;T)/(237.3&plus;T))\cdot(1/(237.3&plus;T)^2&space;)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?s=2.503\times&space;10^6\cdot\exp((17.269\cdot&space;T)/(237.3&plus;T))\cdot(1/(237.3&plus;T)^2&space;)" title="s=2.503\times 10^6\cdot\exp((17.269\cdot T)/(237.3+T))\cdot(1/(237.3+T)^2 )" /></a>

## Technical notes

source:trunk/src/numeric/petpar.c

## Developer(s)

## See also

source:trunk/src/soil/waterbalance.c  
source:trunk/src/lpj/interception.c

[Evapotranspiration](Evapotranspiration) about actual evapotranspiration (AET)


## References

Priestley, C. H. B., & Taylor, R. J. (1972). On the assessment of
surface heat flux and evaporation using large-scale parameters. Monthly
weather review, 100(2), 81-92.

Jarvis, P.G., McNaughton, K.G. (1986). Stomatal control of
transpiration: scaling up from leaf to region. Advances in ecological
research 15, 49.

Prentice, I. C., Sykes, M. T., & Cramer, W. (1993). A simulation model
for the transient effects of climate change on forest landscapes.
Ecological modelling, 65(1), 51-70.

Monteith, J. L. (1995). Accommodation between transpiring vegetation and
the convective boundary layer. Journal of Hydrology, 166(3), 251-263.

Haxeltine, A., & Prentice, I. C. (1996). BIOME3: An equilibrium
terrestrial biosphere model based on ecophysiological constraints,
resource availability, and competition among plant functional types.
Global Biogeochemical Cycles, 10(4), 693-709.

Allen, R. G., Pereira, L. S., Raes, D., & Smith, M. (1998). Crop
evapotranspiration-Guidelines for computing crop water requirements-FAO
Irrigation and drainage paper 56. FAO, Rome, 300(9), D05109.
(http://www.fao.org/docrep/x0490e/x0490e04.htm).

Sitch, S., Smith, B., Prentice, I. C., Arneth, A., Bondeau, A., Cramer,
W., … & Venevsky, S. (2003). Evaluation of ecosystem dynamics, plant
geography and terrestrial carbon cycling in the LPJ dynamic global
vegetation model. Global Change Biology, 9(2), 161-185.

Gerten, D., Schaphoff, S., Haberlandt, U., Lucht, W., Sitch, S. (2004).
Terrestrial vegetation and water balance—hydrological evaluation of a
dynamic global vegetation model. Journal of Hydrology 286, 249–270.
doi:10.1016/j.jhydrol.2003.09.029
