# Mineralization of nitrogen

Mineralization of nitrogen follows that of carbon (see [src/soil/littersum.c](https://github.com/PIK-LPJmL/LPJmL/blob/master/src/soil/littersom.c). First, for each soil layer the
fluxes of carbon from the soil into the atmosphere is calculated and the
respective fluxes of nitrogen go to the soil pools of nitrate and
ammonia. Then the litter decomposition is calculated.

## Soil mineralization

Fluxes (*F*) of carbon and nitrogen for slow (*s*) and fast (*f*) pools
(*P*) depending on parameters *k<sub>soil10</sub><sup>f</sup>=0.03* and
*k<sub>soil10</sub><sup>s</sup>=0.001* (per year) and the *R(T)* as a function of
temperature (*T*) and soil moisture (*M*) per soil layer (*l*).

  - <a href="https://www.codecogs.com/eqnedit.php?latex=R(T_{l})&space;=&space;T_{l}&space;\cdot&space;(0.04021601&space;-&space;5.00505434&space;\cdot&space;M_{l}^3&space;&plus;4.26937932&space;\cdot&space;M_{l}^2&space;&plus;&space;0.71890122&space;\cdot&space;M_{l})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?R(T_{l})&space;=&space;T_{l}&space;\cdot&space;(0.04021601&space;-&space;5.00505434&space;\cdot&space;M_{l}^3&space;&plus;4.26937932&space;\cdot&space;M_{l}^2&space;&plus;&space;0.71890122&space;\cdot&space;M_{l})" title="R(T_{l}) = T_{l} \cdot (0.04021601 - 5.00505434 \cdot M_{l}^3 +4.26937932 \cdot M_{l}^2 + 0.71890122 \cdot M_{l})" /></a>
  - <a href="https://www.codecogs.com/eqnedit.php?latex=F_l^x&space;=&space;\max(0,&space;P_l^x&space;\cdot&space;(1&space;-&space;\exp(-k_{soil10}^{x}&space;\cdot&space;R&space;(T_l))),&space;x&space;\in&space;~(s,f)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?F_l^x&space;=&space;\max(0,&space;P_l^x&space;\cdot&space;(1&space;-&space;\exp(-k_{soil10}^{x}&space;\cdot&space;R&space;(T_l))),&space;x&space;\in&space;~(s,f)" title="F_l^x = \max(0, P_l^x \cdot (1 - \exp(-k_{soil10}^{x} \cdot R (T_l))), x \in ~(s,f)" /></a>
  - <a href="https://www.codecogs.com/eqnedit.php?latex=miner_{soil,&space;l}&space;=&space;F_l^f&space;&plus;&space;F_l^s" target="_blank"><img src="https://latex.codecogs.com/gif.latex?miner_{soil,&space;l}&space;=&space;F_l^f&space;&plus;&space;F_l^s" title="miner_{soil, l} = F_l^f + F_l^s" /></a>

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

Carbon and nitrogen material that is to be decomposed (*Decom* for C and
N) is divided between the mineralized part (*Af*) and the part for
humification *(1-Af)*.  
The mineralized carbon goes to the atmosphere and the nitrogen goes to
an intermediate *NH$<sub>4</sub>* pool.  
The other part is divided between slow (*s*) and fast (*f*) carbon and
nitrogen soil pools (*P*) with parameter *Ff* for the portion that goes
to the fast soil pool.

  - <a href="https://www.codecogs.com/eqnedit.php?latex=P_l^f&space;=&space;P_l^f&space;&plus;&space;Ff&space;\cdot&space;(1-Af)\cdot&space;Decom&space;\cdot&space;Soilshift_l^f" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^f&space;=&space;P_l^f&space;&plus;&space;Ff&space;\cdot&space;(1-Af)\cdot&space;Decom&space;\cdot&space;Soilshift_l^f" title="P_l^f = P_l^f + Ff \cdot (1-Af)\cdot Decom \cdot Soilshift_l^f" /></a>
  - <a href="https://www.codecogs.com/eqnedit.php?latex=P_l^s&space;=&space;P_l^s&space;&plus;&space;(1-Ff)\cdot&space;(1-Af)\cdot&space;Decom&space;\cdot&space;Soilshift_l^s" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_l^s&space;=&space;P_l^s&space;&plus;&space;(1-Ff)\cdot&space;(1-Af)\cdot&space;Decom&space;\cdot&space;Soilshift_l^s" title="P_l^s = P_l^s + (1-Ff)\cdot (1-Af)\cdot Decom \cdot Soilshift_l^s" /></a>

Net mineralized material *miner<sub>litter, l</sub>* is

  - <a href="https://www.codecogs.com/eqnedit.php?latex=miner_{litter,&space;l}&space;=&space;Af&space;\cdot&space;Decom&space;\cdot&space;(Ff&space;\cdot&space;Soilshift_l^f&space;&plus;&space;(1-Ff)&space;\cdot&space;Soilshift_l^s)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?miner_{litter,&space;l}&space;=&space;Af&space;\cdot&space;Decom&space;\cdot&space;(Ff&space;\cdot&space;Soilshift_l^f&space;&plus;&space;(1-Ff)&space;\cdot&space;Soilshift_l^s)" title="miner_{litter, l} = Af \cdot Decom \cdot (Ff \cdot Soilshift_l^f + (1-Ff) \cdot Soilshift_l^s)" /></a>

which adds for nitrogen to the intermediate NH4 mineralization pool as
well

  - <a href="https://www.codecogs.com/eqnedit.php?latex=miner_l&space;=&space;miner_{soil,~&space;l}&space;&plus;&space;miner_{litter,~&space;l}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?miner_l&space;=&space;miner_{soil,~&space;l}&space;&plus;&space;miner_{litter,~&space;l}" title="miner_l = miner_{soil,~ l} + miner_{litter,~ l}" /></a>

A fraction of *K<sub>nit</sub>=0.2* of this pool is nitrified directly per day
to *NO<sub>3</sub>* (see equation 2 in [Parton et
al. 2001](http://onlinelibrary.wiley.com/doi/10.1029/2001JD900101/abstract\))
and the fluxes are added to the soil pools for ammonia and nitrate

  - <a href="https://www.codecogs.com/eqnedit.php?latex=NH_{4\_{~l}}&space;=&space;NH_{4_{~l}}&space;&plus;&space;(1-K_{nit})&space;\cdot&space;miner_l" target="_blank"><img src="https://latex.codecogs.com/gif.latex?NH_{4\_{~l}}&space;=&space;NH_{4_{~l}}&space;&plus;&space;(1-K_{nit})&space;\cdot&space;miner_l" title="NH_{4\_{~l}} = NH_{4_{~l}} + (1-K_{nit}) \cdot miner_l" /></a>
  - <a href="https://www.codecogs.com/eqnedit.php?latex=NO\_{3\_{~l}}&space;=&space;NO_{3_{~l}}&space;&plus;&space;K_{nit}&space;\cdot&space;miner_l" target="_blank"><img src="https://latex.codecogs.com/gif.latex?NO\_{3\_{~l}}&space;=&space;NO_{3_{~l}}&space;&plus;&space;K_{nit}&space;\cdot&space;miner_l" title="NO\_{3\_{~l}} = NO_{3_{~l}} + K_{nit} \cdot miner_l" /></a>
