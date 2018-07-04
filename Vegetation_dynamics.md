

[[_TOC_]]

Plants interact by competing for resources, mainly water and energy
(light via space) \[and also for nutrients, which are included in LPJmL5].  
The competitive advantage is determined by [plant traits](plant_functional_types) such as
[phenology](phenology), [mortality](mortality), [turnover](turnover), [fire_resistance](fire) and [establishment](establishment).  


## Establishment
For PFTs within their bioclimatic limits ($`T_\mathrm{c,min}`$), each year, new woody PFT individuals and herbaceous PFTs can establish depending on available space. Woody PFTs have a maximum establishment rate $`k_\mathrm{est}`$ of 0.12 (saplings m$`^{-2}`$ $`a^{-1}`$), which is a medium value of tree density for all biomes (Luyssaert et al. 2007). New saplings can establish on bare ground in the grid cell that is not occupied by woody PFTs. Establishment rate of tree individuals is calculated:
```math
\mathrm{EST}_\mathrm{TREE}=k_\mathrm{est}  \cdot (1-\exp(-5 \cdot (1-\mathrm{FPC}_\mathrm{TREE}))) \cdot \frac{(1-\mathrm{FPC}_\mathrm{TREE})} {n_{est_\mathrm{TREE}}}
```

The number of new saplings per unit area (EST$`_\mathrm{TREE}`$ in ind m$`^{-2}`$ $`a^{-1}`$) is proportional to $`k_\mathrm{est}`$ and to the FPC of each PFT present in the grid cell ($`\mathrm{FPC}_\mathrm{TREE}`$ resp. $`\mathrm{FPC}_\mathrm{GRASS}`$). It declines in proportion to canopy light attenuation when the sum of woody FPCs exceeds 0.95, thus simulating a decline in establishment success with canopy closure (Prentice et al., 1993). The parameter $`n_{est_\mathrm{TREE}}`$ gives the number of tree PFTs present in the grid cell. Establishment increases the population density $`P`$. Herbaceous PFTs can establish if the sum of all FPCs is less than 1. If the accumulated growing degree days (GDD) reach a PFT-specific threshold $`\mathrm{GDD}_{\min}`$ the respective PFT is established.

## Background mortality
Mortality is modelled by a fractional reduction of $`P`$. Mortality always leads to a reduction in biomass per unit area. Similar as in Sitch et al. (2003), a background mortality rate (mort$`_\mathrm{greff}`$ in $`ind/m^{-2} a^{-1}`$), the inverse of mean PFT longevity, is applied from the yearly growth efficiency ($`\mathrm{greff}=bm_\mathrm{inc}/(C_\mathrm{leaf,ind} \cdot SLA)`$)  (Waring et al. 1983) expressed as the ratio of net biomass increment (bm$`_\mathrm{inc}`$) to leaf area:
```math
\mathrm{mort}_\mathrm{greff}=P \cdot \frac{k_\mathrm{mort1}}{1+k_\mathrm{mort2}\cdot \mathrm{greff}},
```
where $`k_\mathrm{mort1}`$ is an asymptotic maximum mortality rate, and $`k_\mathrm{mort2}`$ is a parameter governing the slope of the relationship between growth efficiency and mortality. 

## Stress mortality
Mortality from competition occurs when tree growth leads to too high tree densities (FPC of all trees exceeds > 95%). In this case,  all tree PFTs are reduced proportionally to their expansion. Herbaceous PFTs are outcompeted by expanding trees until these reach their maximum FPC of 95% or by light competition between herbaceous PFTs. Dead biomass is transferred to the litter pools.

Boreal trees can die from heat stress (mort$`_\mathrm{heat}`$ in ind m$`^{-2}`$ a$`^{-1}`$) \citep{allen_global_2010}. It occurs in LPJmL4 when a temperature threshold ($`T_{mort,\min}`$ in $`^{\circ}`$C) is exceeded, but only for boreal trees (Sitch et al., 2003). Temperatures above this threshold are accumulated over the year (gdd$`_\mathrm{tw}`$) and this is related to a parameter value of the heat damage function (tw$`_{\mathrm{PFT}}`$), which is set to 400:
```math
\mathrm{mort}_\mathrm{heat}=P \cdot \min\left(\frac{\mathrm{gdd}_\mathrm{tw}}{\mathrm{tw}_{\mathrm{PFT}}},1\right)  
```

$`P`$ is reduced for both $`\mathrm{mort}_\mathrm{heat}`$ and $`\mathrm{mort}_\mathrm{greff}`$.

## Fire disturbance and mortality

Two different fire modules can be applied in the LPJmL4 model: the simple Glob-FIRM model (Thonicke et al., 2001) and the process-based SPITFIRE model (Thonicke et al., 2010). In Glob-FIRM, [fire](fire) disturbance is calculated as an exponential probability function dependent on soil moisture in the top 50 cm and a fuel load threshold. The sum of the daily probability determines the length of the fire season. Burnt area is assumed to increase nonlinearly with increasing length of fire season. The fraction of trees killed within the burnt area depends on a PFT-specific fire resistance parameter for woody plants, while all litter and live grasses are consumed by fire. Glob-FIRM does not specify fire ignition sources and assumes a constant relationship between fire season length and resulting burnt area. The PFT-specific fire resistance parameter implies that fire severity is always the same, an approach suitable for model applications to multi-century time scales or paleo-climate conditions.
The [SPITFIRE](spitfire) module is more complex and described on its [own page](spitfire).

## References

* Luyssaert, S., Inglima, I., Jung, M., Richardson, A. D., Reichstein, M., Papale, D., Piao, S. L., Schulze, E. D., Wingate, L., Matteucci, G., Aragao, L., Aubinet, M., Beer, C., Bernhofer, C., Black, K. G., Bonal, D., Bonnefond, J. M., Chambers, J., Ciais, P., Cook, B., Davis, K. J., Dolman, A. J., Gielen, B., Goulden, M., Grace, J., Granier, A., Grelle, A., Griffis, T., Grünwald, T., Guidolotti, G., Hanson, P. J., Harding, R., Hollinger, D. Y., Hutyra, L. R., Kolari, P., Kruijt, B., Kutsch, W., Lagergren, F., Laurila, T., Law, B. E., Le Maire, G., Lindroth, A., Loustau, D., Malhi, Y., Mateus, J., Migliavacca, M., Misson, L., Montagnani, L., Moncrieff, J.,
Moors, E., Munger, J. W., Nikinmaa, E., Ollinger, S. V., Pita, G., Rebmann, C., Roupsard, O., Saigusa, N., Sanz, M. J., Seufert, G., Sierra, C., Smith, M. L., Tang, J., Valentini, R., Vesala, T., and Janssens, I. A.: CO2 balance of boreal, temperate, and tropical forests derived from a global database, Global Change Biology, 13, 2509–2537, doi:[10.1111/j.1365-2486.2007.01439.x](http://dx.doi.org/10.1111/j.1365-2486.2007.01439.x), 2007.
* Prentice, C. I., Sykes, M. T., and Cramer, W.: A simulation model for the transient effects of climate change on forest landscapes, Ecological Modelling, 65, 51–70, doi:[10.1016/0304-3800(93)90126-D](http://dx.doi.org/10.1016/0304-3800(93)90126-D), 1993.
* Sitch, S., Smith, B., Prentice, I. C., Arneth, A., Bondeau, A., Cramer, W., Kaplan, J. O., Levis, S., Lucht, W., Sykes, M. T., Thonicke, K., and Venevsky, S.: Evaluation of ecosystem dynamics, plant geography and terrestrial carbon cycling in the LPJ dynamic global vegetation model, Global Change Biology, 9, 161–185, doi:[10.1046/j.1365-2486.2003.00569.x](http://dx.doi.org/10.1046/j.1365-2486.2003.00569.x), 2003.
* Thonicke, K., Venevsky, S., Sitch, S., and Cramer,W.: The role of fire disturbance for global vegetation dynamics: coupling fire into a Dynamic Global Vegetation Model, Global Ecology and Biogeography, 10, 661–677, doi:[10.1046/j.1466-822X.2001.00175.x](http://dx.doi.org/10.1046/j.1466-822X.2001.00175.x), 2001.
* Thonicke, K., Spessa, A., Prentice, I. C., Harrison, S. P., Dong, L., and Carmona-Moreno, C.: The influence of vegetation, fire spread and fire behaviour on biomass burning and trace gas emissions: results from a processbased model, Biogeosciences, 7, 1991–2011, doi:[10.5194/bg-7-1991-2010](http://dx.doi.org/10.5194/bg-7-1991-2010), 2010.