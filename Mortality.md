# Mortality

## Description

Tree mortality in LPJmL results from light competition, low growth
efficiency, heat stress and fire. Mortality from light competition
occurs as a reduction of FPC for PFTs when a maximum value of 0.95 is
exceeded. Mortality from low growth efficiency is determined from the
ratio between NPP and LAI and inversely related to growth efficiency.
Mortality from heat stress occurs, when a temperature threshold is
exceeded. Fire mortality is described in detail in the chapter
“spitfire”.

Mortality results in a loss of tree individuals thus reducing the
biomass of a PFT. The killed biomass is transferred to the litter pool,
and with fire mortality, to the atmosphere.

For a detailed description see Sitch et al. 2003

## Details

In [src/tree/mortality_tree.c](https://github.com/PIK-LPJmL/LPJmL /blob/master/src/tree/mortality_tree.c) :  
Growth efficiency mortality:  

$`bm_{\delta}=\frac{bm_inc}{nind}-turnover_{ind}`$ 

if($`bm_{\delta}<0`$)  
   $`bm_{\delta}=0`$

$`mort=\frac{mort_{max}}{(1+k_{mort} \cdot bm_{\delta}/ind.leaf/sla)}`$

Mortality from heat stress:  
<code>
if(mtemp\_max\>pft~~<span style="text-align:right;">par</span>~~\>twmax)  
{  
 heatstress=tree-\>gddtw/ramp\_gddtw;  
 if(heatstress\>1)  
  heatstress=1;  
 mort+=heatstress;  
}  
</code>

Mortality from light competition: in [src/lpj/light.c](https://github.com/PIK-LPJmL/LPJmL /blob/master/src/lpj/light.c)
