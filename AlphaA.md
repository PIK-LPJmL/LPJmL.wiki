### Parameter $`\alpha_a`$ 

$`\alpha_a`$ scales leaf-level [photosynthesis](photosynthesis) as
computed by the simplified Farquhar model (see Collatz et al. 1991 and
1992) to the biome level (or agricultural stand level). It
basically describes the fraction of the total area that is like a leaf, but at the same time it is  **the main carbon tuning factor** of the model. However, 
[Haxeltine and
Prentice 1996a](https://www.jstor.org/stable/pdf/2390165.pdf) (see mainly
page 556, therein) suggest that the scaling of [light_limited $`J_E`$](light_limited) is
not needed for agricultural systems, see also [Haxeltine and
Prentice 1996b](http://onlinelibrary.wiley.com/doi/10.1029/96GB02344/pdf).

$`\alpha_a`$ is 0.5 for natural vegetation and can reach values up to
1.0 for agricultural stands.  
The current [R-script-for-LAI-max-calibration](R-script-for-LAI-max-calibration) can be used to calibrate $`LAI_{max}`$ to data of agricultural production [intensity](intensity). It uses a combined calibration
of $`LAI_{max}`$ to describe plant performance and density, $`\alpha_a`$ to describe the homogeneity of the stand and the [harvest index](harvest_index), where the latter focusses on high-yielding [varieties](varieties) in intensely managed stands only.

## Discussion

[Haxeltine and
Prentice 1996a](https://www.jstor.org/stable/pdf/2390165.pdf)
hypothesize that this scaling is necessary because natural systems are
limited by water and nutrients, but we do model water stress and still
need that factor of 0.5. Also after implementing [nitrogen limitation](nitrogen_dynamics),
this factor is still needed (even though adjusted to 0.7 in LPJ-GUESS
and 0.6 in LPJmL). However, after implementing the GSI phenology for PFTs [cf. Forkel et al. 2014](https://www.biogeosciences.net/11/7025/2014/) a parameter optimization against remotely sensed fAPAR data was run and found PFT-specific $`\alpha_a`$ values, ranging from 0.3 for the polar herbaceous PFT to 0.65 for the tropical broadleaved evergreen PFT. 
Alternative hypothesis is that natural ecosystems are in part different
from a big leaf (with various aspects of heterogeneity) as we’re missing
all kinds of other disturbances such as herbivores… whereas intensely
managed cropland may in fact be very close to one homogeneous big leaf. Therefore, for each major model development such as the implementation of the nitrogen cycle, a new parameter optimization including $`\alpha_a`$ is recommended.

## technical implementation

[Haxeltine and
Prentice 1996b](http://onlinelibrary.wiley.com/doi/10.1029/96GB02344/pdf)
(page 695, text and table 2) describe $`alpha\_a`$ as an *’empirical
parameter that accounts for reductions in PAR utilization
efficiencies in natural ecosystems’* and assign the value of 0.5 based
on data summarized by Landsberg (1986). It is thus a scaling factor for the quantum efficiency parameters $`alpha_{C3}`$ and
$`alpha_{C4}`$ but is implemented to scale APAR in the model,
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
