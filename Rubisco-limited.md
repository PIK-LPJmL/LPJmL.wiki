# Rubisco-limited photosynthesis rate $`J_C`$

Adopted after the dissertation of Stephen Sitch

$`J_C = \frac{1}{24} c_2~\cdot~V_R`$

where

  - C3 pathway: $`c_2 = (p_i - \Gamma_*)(p_i K_C (1 + \frac{pO_2}{K_O}))^{-1}`$
  - C4 pathway: $`c_2 = 1`$ 

Carboxylation capacity of Rubisco $`V_R`$ will be calculated by
optimizing daily assimilation $`A_{nd}`$ (see [Photosynthesis](Photosynthesis)).

This is based on the ‘strong optimality hypothesis’ by Haxeltine (1996),
Dewar (1996) and Prentice (2000) that nitrogen content and Rubisco
activity of leaves vary both seasonally and with canopy position in such
a way as to maximize net photosynthesis.

Components are

  - $`\theta = 0.7`$ is a constant, 
  - $`K_O`$ and $`K_C`$ are Michaelis-Menten half-saturation constants, 
  - $`p_i`$ is the internal partial pressure of CO$`_2`$ given as $`P_i =
    \lambda\cdot p_a`$, $`p_a`$ is ambient partial pressure, 
  - $`\Gamma_*`$ is the carbon dioxide compensation point.

The kinetic parameters $`K_O`$, $`K_C`$ and $`\tau`$ are temperature
dependent; their temperature dependence is computed as

$`k=k_{25}\cdot {Q_{10}}^{(T-25)/10}`$

where $`k_{25}`$ is the value of the parameter at 25°C and $`Q_{10}`$ is
the relative change in the parameter for a 10°C increase in temperature
(T). ([Haxeltine & Prentice, 1996](http://www.jstor.org/stable/2390165?seq=1#page_scan_tab_contents\))

Carbon compensation point is determined with the partial pressure of
oxygen $`pO_2`$ and $`\tau`$: $`\Gamma_* = (pO_2)/(2\tau)`$

$`\tau`$ in the code is calculated in
source:trunk/src/lpj/photosynthesis.c as  
```math
\tau=\tau_{25}\cdot q10_{\tau}^{(T-25)\cdot 0.1}  
```
and reflects the ability of Rubisco to discriminate between CO$`_2`$ and
O$`_2`$.
