### Parameter <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_a" title="\alpha_a" /></a> 

<a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_a" title="\alpha_a" /></a> scales leaf-level [photosynthesis](photosynthesis) as
computed by the simplified Farquhar model (see Collatz et al. 1991 and
1992) to the biome level (or agricultural stand level). It
basically describes the fraction of the total area that is like a leaf, but at the same time it is  **the main carbon tuning factor** of the model. However, 
[Haxeltine and
Prentice 1996a](https://www.jstor.org/stable/pdf/2390165.pdf) (see mainly
page 556, therein) suggest that the scaling of [light_limited J<sub>E</sub>](light_limited) is
not needed for agricultural systems, see also [Haxeltine and
Prentice 1996b](http://onlinelibrary.wiley.com/doi/10.1029/96GB02344/pdf).

<a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_a" title="\alpha_a" /></a> is 0.5 for natural vegetation and can reach values up to
1.0 for agricultural stands.  
The current [R-script-for-LAI-max-calibration](R-script-for-LAI-max-calibration) can be used to calibrate LAI<sub>max</sub> to data of agricultural production [intensity](intensity). It uses a combined calibration
of LAI<sub>max</sub> to describe plant performance and density, <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_a" title="\alpha_a" /></a> to describe the homogeneity of the stand and the [harvest index](harvest_index), where the latter focuses on high-yielding [varieties](varieties) in intensely managed stands only.

## Discussion

[Haxeltine and Prentice 1996a](https://www.jstor.org/stable/pdf/2390165.pdf)
hypothesize that this scaling is necessary because natural systems are
limited by water and nutrients, but we do model water stress and still
need that factor of 0.5. Also after implementing [nitrogen limitation](nitrogen_dynamics),
this factor is still needed (even though adjusted to 0.7 in LPJ-GUESS
and 0.6 in LPJmL). However, after implementing the GSI phenology for PFTs [cf. Forkel et al. 2014](https://www.biogeosciences.net/11/7025/2014/) a parameter optimization against remotely sensed fAPAR data was run and found PFT-specific <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_a" title="\alpha_a" /></a> values, ranging from 0.3 for the polar herbaceous PFT to 0.65 for the tropical broadleaved evergreen PFT. 
Alternative hypothesis is that natural ecosystems are in part different
from a big leaf (with various aspects of heterogeneity) as we’re missing
all kinds of other disturbances such as herbivores, whereas intensely
managed cropland may in fact be very close to one homogeneous big leaf. Therefore, for each major model development such as the implementation of the nitrogen cycle, a new parameter optimization including <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_a" title="\alpha_a" /></a> is recommended.

## technical implementation

[Haxeltine and
Prentice 1996b](http://onlinelibrary.wiley.com/doi/10.1029/96GB02344/pdf)
(page 695, text and table 2) describe <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_a" title="\alpha_a" /></a> as an *’empirical
parameter that accounts for reductions in PAR utilization
efficiencies in natural ecosystems’* and assign the value of 0.5 based
on data summarized by Landsberg (1986). It is thus a scaling factor for the quantum efficiency parameters <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_{C3}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_{C3}" title="\alpha_{C3}" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha_{C4}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha_{C4}" title="\alpha_{C4}" /></a> but is implemented to scale APAR in the model,
which basically does the same (see [photosynthesis](photosynthesis)).

## references

  - Haxeltine, A, and IC Prentice. 1996a, A General Model for the
    Light-Use Efficiency of Primary Production, Functional Ecology, 10,
    551-561, doi: 10.2307/2390165.
  - Haxeltine, A, and IC Prentice. 1996b, BIOME3: An equilibrium
    terrestrial biosphere model based on ecophysiological constraints,
    resource availability, and competition among plant functional types,
    Global Biogeochemical Cycles, 10, 693-709.
  - Landsberg, JJ. 1986, Physiological Ecology of Forest Production,
    Academic Press.
