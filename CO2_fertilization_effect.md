# CO<sub>2</sub> fertilization effect

We describe the most important crop responses to atmospheric CO<sub>2</sub>
concentrations, the problems and uncertainties related to this effect
and describe how crop models include the CO<sub>2</sub> fertilization effect.
Another section is supposed to describe the problem exactly representing
the effect in LPJmL.

[[_TOC_]]

## Modelling the CO<sub>2</sub> effect

### Bio-physical plant response to elevated CO<sub>2</sub>

  - decrease in stomatal conductance (reducing crop transpiration -\>
    lower evaporative cooling -\> lower crop water use, amelioration of
    stress during periods of drought)
  - increase in net photosynthetic CO<sub>2</sub> uptake (only in C3 plants;
    RuBisCo is not saturated at current atm. CO<sub>2</sub>, and CO<sub>2</sub> inhibits
    photorespiration) (Ainsworth et al. 2008)
  - C4 plants also benefit, but at lower level (only through increased
    water use efficiency), “no yield increase would be expected for
    well-watered C4 crops” (Long et al. 2006)
  - “The response of plant production to CO<sub>2</sub> is approximately
    hyperbolic, increasing linearly at subambient concentration and
    saturating at around 800 to 2000 ppm” (Long et al., 2006)
  - “At 25°C, an increase in CO<sub>2</sub> to 550 ppm should increase
    light-saturated photosynthesis by 36. The average increase observed
    for C3 crops in FACE was 20 for the daily integral of photosynthetic
    CO<sub>2</sub> uptake, 17% for total biomass, and just 13% for yield” (Long et
    al., 2006)  
    \-\> " discrepancy is possibly related to a fact that the crop
    models usually predict with non-limited supply of water and
    nutrition and near optimum temperature for crop growth." (Mo et al.
    2009)
  - “winter wheat production is more sensitive to climatic variability
    than summer maize. … This can be interpreted in that wheat as a C3
    crop is sensitive to the CO<sub>2</sub> fertilizing effects on leaf stomatal
    conductance, which may compensate for the warming effects on ET,
    whereas maize as a C4 crop is not so sensitive to CO<sub>2</sub> fertilizing
    effects.” (Mo et al. 2009)

### CO<sub>2</sub> Fertilization in Current Crop Models (Tubiello et al. 2007)

  - **DSSAT-CERES** constant multipliers for daily total crop biomass
    under elevated CO2, equally applied to either stressed or unstressed
    conditions
  - **EPIC/CropSyst** uses multipliers for either daily biomass or final
    yield, mean enhancement factors are similar to DSSAT-CERES
  - **AEZ** multipliers of final biomass production, translated directly
    into yield via a harvest index, includes reduction under stress
    conditions
  - **DSSAT-CROPGRO** and **APSIM** simulates crop growth via
    radiation-use efficiency, transpiration efficiency and a range of
    limiting factors, which are modified under elevated CO2 using
    leaf-level mechanistic equation (von Cammerer and Farquhar, 1981)

<img src="Picture1.png" alt="Figure 1" width="80%"/>  
**Figure 1**:
Response rations for CO<sub>2</sub> crop response (Tubiello et al. 2007).

## Uncertainties and future research needs

### Chamber vs. FACE experiments

<span class="underline">Chambers:</span> plants grown in pots alter the
response of plants to elevated CO<sub>2</sub>, large environmental differences
between inside and outside the chamber like e.g. temperature and water
vapor pressure deficit -\> the effect of the chamber on plants is often
greater than that of elevated CO<sub>2</sub> (Long et al. 2006)

<span class="underline">FACE:</span> small sample size and large
standard errors (Tubiello et al. 2007, McGrath et al. 2011), most of the
FACE systems do not elevate CO<sub>2</sub> at night, elevated CO<sub>2</sub> has been
suggested to inhibit dark respiration (artifact of earlier measurement
systems) (Ainsworth et al. 2005), no FACE experiments in the tropics
(Long et al. 2006)

Contrasting conclusions: “chamber studies might be inadequate for
predicting future yields” (Long et al. 2006) ?  
„crop yield responses to elevated CO<sub>2</sub> are similar across FACE and
non-FACE experimental data” (Tubiello et al. 2007)

### Stress factors

<span class="underline">Nitrogen:</span> “the CO<sub>2</sub> fertilization effect
may be small without large additions of N” (Long et al. 2006),“low N
tended to reduce the response of light-saturated CO<sub>2</sub> uptake to elevated
CO2” (Ainsworth et al. 2005)

<span class="underline">Water:</span> „Under wet conditions \[for C4
crops\], there was no increase in yield with elevated CO<sub>2</sub>” (Ainsworth et
al. 2005)

<span class="underline">Temperature:</span> Interactions of increased
temperatures and elevated CO<sub>2</sub> remain yet to be quantified, e.g. heat
stress, shorter growing season, temperature optimum

<span class="underline">Ozone:</span> “Chamber studies suggest that
elevated CO<sub>2</sub> may provide some protection against elevated O<sub>3</sub> and
therefore the effects will not be additive, but this has yet to be
verified for any crop under open-air field conditions.” (Long et al.
2006)

### Future research needs

Tubiello et al. (2007):

  - “…necessary to assess response of crops other than the key cereal
    grains, and in climate regimes other than temperate, especially
    those of importance to developing countries in the sub-tropics”
  - “…more research is needed to increase understanding of the
    interactions of elevated CO<sub>2</sub> with increasing temperatures, worsening
    air pollution, changes in moisture availability and mineral
    nutrition, and altered incidence of pests, diseases and weeds.”

Ainsworth et al. (2005):

  - “…more extensive FACE experimentation with the major crops and
    within the major growing zones”
  - “Future FACE experiments should also consider multiple levels of
    elevated CO<sub>2</sub>, ranging from 50 ppm above current ambient to double
    current ambient CO<sub>2</sub>”

## CO<sub>2</sub> fertilization in LPJmL

### Key problems

  - relation between the stomatal conductance and the transpiration rate
  - on the stomata level transpiration regulation is well documented,
    but it’s role could progressively
  - decrease if we consider leaf ? plant ? canopy.
  - there is often a correlation between photosynthetic capacity and
    stomatal conductance which tends to keep the ratio of internal to
    external CO<sub>2</sub> constant

<!-- end list -->

  - inceasing leaf area can offset the effect of reduced stomatal
    conductance

<!-- end list -->

  - leaf temperature influences Vmax
  - an effect of temperature on the relative reduction in midday
    stomatal conductance at elevated CO<sub>2</sub> has been examined (not for
    maize)

<!-- end list -->

  - “… Simulations, and measurements in free air carbon dioxide
    enrichment systems both indicate that the relatively large
    reductions in stomatal conductance in crops would translate into
    reductions of \<10% in evapotranspiration, partly because of
    increases in temperature and decreases in humidity in the air around
    crop leaves.” Bunce (2004)
  - The concept of coupling between leaves and atmosphere is described
    in terms of the water vapour saturation deficit. Leaves are
    considered to be well-coupled to the atmosphere if the atmospheric
    saturation deficit is imposed on the leaf surface without local
    adjustment
  - They are poorly-coupled to the atmosphere, if the surface saturation
    deficit finds its own value by local equilibration.
  - Many crops are very poorly-coupled to the atmosphere because they
    are not very tall ? transpiration from the crops is likely to depend
    strongly on radiation
  - Tall crops are generally well-coupled to the atmosphere ?
    transpiration is likely to respond sensitively to small changes in
    stomatal conductance
  - Reduction in evapotranspiration in crops is similar to that in other
    types of vegetation which have smaller relative reductions in
    stomatal conductance, because of the poorer aerodynamic coupling of
    the canopy to the atmosphere in crops

### Simulated CO<sub>2</sub> effect so far (06/2012)

<img src="Picture2.png" alt="Figure 2" width="80%"/>  
**Figure 2**:
Change in annual crop harvest in gC/m2 in year x compared to year y
**with** CO<sub>2</sub> fertilization effect (prepared from S.Schaphoff).

<img src="Picture3.png" alt="Figure 3" width="80%"/>  
**Figure 3**:
Change in annual crop harvest in gC/m<sup>2</sup>  in year x compared to year y
**without** CO<sub>2</sub> fertilization effect (prepared from
S.Schaphoff).

### Effects which are likely to lessen the impact of a variation in stomatal conductance on transpiration

  - Effect of the water vapour diffusion: the damping effect
    (physiological)  
    (stomatal conductance and going through the boundary layer)
  - thermal negative feedback effect (physical) -\> canopy loses latent
    heat by transpiration  
    \-\> These two effects are the decoupling between the plant and the
    environmental conditions

<!-- end list -->

  - hydrological negative feedback effects (physical)

<img src="Picture4.png" alt="Figure 4" width="80%"/>  
**Figure 4**: Boundary layer conductance, a air layer depends on the
geometry of the surface Assumption: here the effect of a change in
stomatal conductance on transpiration is less.  
Stomatal conductance and corresponds to the physiological regulation
relation of Adt to stomatal conductance keeps constant.

  - Experiments have shown that the control exerted by stomata on the
    transpiration of a crop is poor when the stomatal conductance is
    large,
  - the control of water losses by stomata is effective for small
    conductance

## Key publications

1.  Ainsworth, E.A., & Long, S. P. (2005). What have we learned from 15
    years of free?air CO2 enrichment (FACE)? A meta?analytic review of
    the responses of photosynthesis, canopy properties and plant
    production to. New Phytologist. Retrieved from
    http://onlinelibrary.wiley.com/doi/10.1111/j.1469-8137.2004.01224.x/full
2.  Ainsworth, Elizabeth A, Beier, C., Calfapietra, C., Ceulemans, R.,
    Durand-Tardif, M., Farquhar, G. D., Godbold, D. L., et al. (2008).
    Next generation of elevated \[CO2\] experiments with crops: a
    critical investment for feeding the future world. Plant, cell &
    environment, 31(9), 1317-24.
    http://onlinelibrary.wiley.com/doi/10.1111/j.1365-3040.2008.01841.x/abstract
3.  Hickler, T., Smith, B., Prentice, I. C., Mjöfors, K., Miller, P.,
    Arneth, A., & Sykes, M. T. (2008). CO2 fertilization in temperate
    FACE experiments not representative of boreal and tropical forests.
    Global Change Biology, 14(7), 1531-1542. WILEY-BLACKWELL.
    http://onlinelibrary.wiley.com/doi/10.1111/j.1365-2486.2008.01598.x/abstract
4.  Long, S. P., Ainsworth, E. a, Leakey, A. D. B., Nösberger, J., &
    Ort, D. R. (2006). Food for thought: lower-than-expected crop yield
    stimulation with rising CO2 concentrations. Science (New York,
    N.Y.), 312(5782), 1918-21. doi:10.1126/science.1114722
5.  Mo, X., Liu, S., Lin, Z., & Guo, R. (2009). Regional crop yield,
    water consumption and water use efficiency and their responses to
    climate change in the North China Plain. Agriculture, Ecosystems &
    Environment, 134(1-2), 67-78.
    http://www.sciencedirect.com/science/article/pii/S0167880909001674
6.  Tubiello, F. N., Amthor, J. S., Boote, K. J., Donatelli, M.,
    Easterling, W., Fischer, G., Gifford, R. M., et al. (2007). Crop
    response to elevated CO2 and world food supply: A comment on “Food
    for Thought…” by Long et al., Science 312:1918–1921, 2006. European
    Journal of Agronomy, 26(3), 215-223.
    http://www.sciencedirect.com/science/article/pii/S1161030106001341
