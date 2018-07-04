# Mineralization of nitrogen

Mineralization of nitrogen follows that of carbon (see [src/soil/littersum.c](https://github.com/PIK-LPJmL/LPJmL /blob/master/src/soil/littersom.c). First, for each soil layer the
fluxes of carbon from the soil into the atmosphere is calculated and the
respective fluxes of nitrogen go to the soil pools of nitrate and
ammonia. Then the litter decomposition is calculated.

## Soil mineralization

Fluxes ($`F`$) of carbon and nitrogen for slow ($`s`$) and fast ($`f`$) pools
($`P`$) depending on parameters $`k_{soil10}^{f}=`$0.03 and
$`k_{soil10}^{s}=`$0.001 (per year) and the $`R(T)`$ as a function of
temperature ($`T`$) and soil moisture ($`M`$) per soil layer ($`l`$).

  - $`R(T_{l}) = T_{l} \cdot (0.04021601 - 5.00505434 \cdot M_{l}^3 +4.26937932 \cdot M_{l}^2 + 0.71890122 \cdot M_{l})`$
  - $`F_l^x = \max(0, P_l^x \cdot (1 - \exp(-k_{soil10}^{x} \cdot
    R (T_l))), x \in ~(s,f)`$
  - $`miner_{soil, l} = F_l^f + F_l^s`$

Whereas the fluxes for carbon go completely to the atmosphere,
mineralized nitrogen is going to an intermediate ammonia pool in order
to be available for [Nitrification](nitrification) with different
rates (after [Parton et
al. 2001](http://onlinelibrary.wiley.com/doi/10.1029/2001JD900101/abstract\)).

## Litter decomposition and mineralization

Decomposition of organic material should be described in the main
documentation for litter.  
The decomposition is as described in Sitch et al. 2003 and nitrogen
decomposition is linked into this. Here, the partition of the entire
decomposed material is described.

Carbon and nitrogen material that is to be decomposed ($Decom$ for C and
N) is divided between the mineralized part ($`Af`$) and the part for
humification $`(1-Af)`$.  
The mineralized carbon goes to the atmosphere and the nitrogen goes to
an intermediate NH$`_4`$ pool.  
The other part is divided between slow ($s$) and fast ($f$) carbon and
nitrogen soil pools ($P$) with parameter $Ff$ for the portion that goes
to the fast soil pool.

  - $`P_l^f = P_l^f + Ff \cdot (1-Af)\cdot Decom \cdot
    Soilshift_l^f`$
  - $`P_l^s = P_l^s + (1-Ff)\cdot (1-Af)\cdot Decom \cdot
    Soilshift_l^s`$

Net mineralized material $`miner_{litter, l}`$ is

  - $`miner_{litter, l} = Af \cdot Decom \cdot (Ff \cdot Soilshift_l^f + (1-Ff) \cdot Soilshift_l^s)`$

which adds for nitrogen to the intermediate NH4 mineralization pool as
well

  - $`miner_l = miner_{soil,~ l} + miner_{litter,~ l}`$

A fraction of $K\_{nit}=0.2$ of this pool is nitrified directly per day
to NO$\_3$ (see equation 2 in [Parton et
al. 2001](http://onlinelibrary.wiley.com/doi/10.1029/2001JD900101/abstract\))
and the fluxes are added to the soil pools for ammonia and nitrate

  - $`NH_{4\_{~l}} = NH_{4_{~l}} + (1-K_{nit}) \cdot miner_l`$
  - $`NO\_{3\_{~l}} = NO_{3_{~l}} + K_{nit} \cdot miner_l`$
