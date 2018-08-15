

[[_TOC_]]

Plants interact by competing for resources, mainly water and energy
(light via space) \[and also for nutrients, which are included in LPJmL5].  
The competitive advantage is determined by [plant traits](plant_functional_types) such as
[phenology](phenology), [mortality](mortality), [turnover](turnover), [fire_resistance](fire) and [establishment](establishment).  


## Establishment
For PFTs within their bioclimatic limits (<i>T</i><sub>c,min</sub>), each year, new woody PFT individuals and herbaceous PFTs can establish depending on available space. Woody PFTs have a maximum establishment rate <i>k</i><sub>est</sub> of 0.12 (saplings m<sup>-2</sup> <i>a</i><sup>-1</sup>), which is a medium value of tree density for all biomes (Luyssaert et al. 2007). New saplings can establish on bare ground in the grid cell that is not occupied by woody PFTs. Establishment rate of tree individuals is calculated:

<a href="https://www.codecogs.com/eqnedit.php?latex=\mathrm{EST}_\mathrm{TREE}=k_\mathrm{est}&space;\cdot&space;(1-\exp(-5&space;\cdot&space;(1-\mathrm{FPC}_\mathrm{TREE})))&space;\cdot&space;\frac{(1-\mathrm{FPC}_\mathrm{TREE})}&space;{n_{est_\mathrm{TREE}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathrm{EST}_\mathrm{TREE}=k_\mathrm{est}&space;\cdot&space;(1-\exp(-5&space;\cdot&space;(1-\mathrm{FPC}_\mathrm{TREE})))&space;\cdot&space;\frac{(1-\mathrm{FPC}_\mathrm{TREE})}&space;{n_{est_\mathrm{TREE}}}" title="\mathrm{EST}_\mathrm{TREE}=k_\mathrm{est} \cdot (1-\exp(-5 \cdot (1-\mathrm{FPC}_\mathrm{TREE}))) \cdot \frac{(1-\mathrm{FPC}_\mathrm{TREE})} {n_{est_\mathrm{TREE}}}" /></a>


The number of new saplings per unit area (EST<sub>TREE</sub> in ind m<sup>-2</sup> <i>a</i><sup>-1</sup> is proportional to <i>k</i><sub>est</sub> and to the FPC of each PFT present in the grid cell (FPC<sub>TREE</sub> resp. FPC<sub>GRASS</sub>). It declines in proportion to canopy light attenuation when the sum of woody FPCs exceeds 0.95, thus simulating a decline in establishment success with canopy closure (Prentice et al., 1993). The parameter <i>n<sub>est</i><sub>TREE</sub></sub> gives the number of tree PFTs present in the grid cell. Establishment increases the population density <i>P</i>. Herbaceous PFTs can establish if the sum of all FPCs is less than 1. If the accumulated growing degree days (GDD) reach a PFT-specific threshold GDD<sub>min</sub> the respective PFT is established.

## Background mortality
Mortality is modelled by a fractional reduction of *P*. Mortality always leads to a reduction in biomass per unit area. Similar as in Sitch et al. (2003), a background mortality rate (mort<sub>greff</sub> in *ind/m<sup>-2</sup><i>a</i><sup>-1</sup>*, the inverse of mean PFT longevity, is applied from the yearly growth efficiency (GREFF=<sub>inc</sub>/(C<sub>leaf,ind</sub> &middot; SLA))  (Waring et al. 1983) expressed as the ratio of net biomass increment (bm<sub>inc</sub>) to leaf area:

<a href="https://www.codecogs.com/eqnedit.php?latex=\mathrm{mort}_\mathrm{greff}=P&space;\cdot&space;\frac{k_\mathrm{mort1}}{1&plus;k_\mathrm{mort2}\cdot&space;\mathrm{greff}}," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathrm{mort}_\mathrm{greff}=P&space;\cdot&space;\frac{k_\mathrm{mort1}}{1&plus;k_\mathrm{mort2}\cdot&space;\mathrm{greff}}," title="\mathrm{mort}_\mathrm{greff}=P \cdot \frac{k_\mathrm{mort1}}{1+k_\mathrm{mort2}\cdot \mathrm{greff}}," /></a>

where *k*<sub>mort1</sub> is an asymptotic maximum mortality rate, and *k*<sub>mort2</sub> is a parameter governing the slope of the relationship between growth efficiency and mortality. 

## Stress mortality
Mortality from competition occurs when tree growth leads to too high tree densities (FPC of all trees exceeds > 95%). In this case,  all tree PFTs are reduced proportionally to their expansion. Herbaceous PFTs are outcompeted by expanding trees until these reach their maximum FPC of 95% or by light competition between herbaceous PFTs. Dead biomass is transferred to the litter pools.

Boreal trees can die from heat stress (mort<sub>heat</sub> in ind m<sup>-2</sup> <i>a</i><sup>-1</sup>) \citep{allen_global_2010}. It occurs in LPJmL4 when a temperature threshold (*T*<sub>mort,min</sub> in &deg;$C) is exceeded, but only for boreal trees (Sitch et al., 2003). Temperatures above this threshold are accumulated over the year (gdd<sub>tw</sub>) and this is related to a parameter value of the heat damage function (tw<sub>PFT</sub>), which is set to 400:

<a href="https://www.codecogs.com/eqnedit.php?latex=\mathrm{mort}_\mathrm{heat}=P&space;\cdot&space;\min\left(\frac{\mathrm{gdd}_\mathrm{tw}}{\mathrm{tw}_{\mathrm{PFT}}},1\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathrm{mort}_\mathrm{heat}=P&space;\cdot&space;\min\left(\frac{\mathrm{gdd}_\mathrm{tw}}{\mathrm{tw}_{\mathrm{PFT}}},1\right)" title="\mathrm{mort}_\mathrm{heat}=P \cdot \min\left(\frac{\mathrm{gdd}_\mathrm{tw}}{\mathrm{tw}_{\mathrm{PFT}}},1\right)" /></a>

*P* is reduced for both mort<sub>heat</sub> and mort<sub>greff</sub>.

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