# Light limited photosynthesis rate $`J_E`$

Adopted after the dissertation of Stephen Sitch

$`J_E =
c_1 \cdot ~c_q \cdot~c_{mass} \cdot~daylength^{-1} \cdot~APAR`$

where

  - C3 pathway: $`c_1 = \alpha_{c3} \cdot T_{stress} \frac{p_i -
    \Gamma_*}{p_i-2\Gamma_*}`$
  - C4 pathway: $`c_1 = \alpha_{c4} \cdot T_{stress}
    \frac{\lambda}{\lambda_{mc4}}`$ 

Components are

  - $`\alpha_{c3}`$ and $`\alpha_{c4}`$ are intrinsic quantum
    efficiencies for CO$`_2`$ uptake for C3 and C4 plants, respectively
    (in source:trunk/par/param.par)
  - $`c_{mass}=12`$ molar mass of carbon, 
  - $`c_q`$ conversion factor for solar radiation at 550 $`\mu`$m from
    J/m$`^2`$ to E/m$`^2`$, 
  - $`p_i`$ is the internal partial pressure of CO$`_2`$ given as $`P_i =
    \lambda \cdot p_a`$, $`p_a`$ is ambient partial pressure, 
  - $`\lambda`$ describes the ratio of the intercellular to ambient
    CO$`_2`$ concentration
  - $`T_{stress}`$ is the PFT-specific temperature inhibition function,
    limiting photosynthesis at low and high temperatures,
  - $`\Gamma_*`$ is the carbon dioxide compensation point.
  - The factor $`\lambda/\lambda_{mc4}`$ reproduces the effect of
    reduced $`p_i`$ on C4 photosynthesis, $`\lambda_{mc4}`$ is the
    non-water-stressed value of $`\lambda`$ in C4 plants. 

Temperature stress $`T_{stress}`$ is formulated with PFT-specific
parameters $`T_1`$ to $`T_4`$: $`T_{stress} = \frac{1-0.001 \cdot
e^{T_3(T-T_4)}}{1+e^{T_1(T_2-T)}}`$ and calculated in
source:trunk/src/lpj/temp\_stress.c. This [PFT](plant_functional_types)-sepcific temperature inhibition of photosynthesis is not
part of the original description by [Haxeltine and
Prentice 1996](http://www.jstor.org/stable/2390165?seq=1#page_scan_tab_contents),
but was introduced by [Sitch et
al. 2003](http://onlinelibrary.wiley.com/enhanced/doi/10.1046/j.1365-2486.2003.00569.x/)

Carbon compensation point is determined with the partial pressure of
oxygen $`pO_2`$ and $`\tau`$: $`\Gamma_* = (pO_2)/(2\tau)`$

$`\tau$ in the code is calculated in
[photosynthesis.c[(https://github.com/PIK-LPJmL/LPJmL /blob/master/src/lpj/photosynthesis.c) as  
```math 
\tau=\tau_{25}\cdot q10_{\tau}^{(T-25)\cdot 0.1}  
``` 
and reflects the ability of Rubisco to discriminate between CO$`_2`$ and
O$`_2`$.
