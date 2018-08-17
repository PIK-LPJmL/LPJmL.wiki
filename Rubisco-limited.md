# Rubisco-limited photosynthesis rate *J*<sub>C</sub>

Adopted after the dissertation of Stephen Sitch

<a href="https://www.codecogs.com/eqnedit.php?latex=J_C&space;=&space;\frac{1}{24}&space;c_2~\cdot~V_R" target="_blank"><img src="https://latex.codecogs.com/gif.latex?J_C&space;=&space;\frac{1}{24}&space;c_2~\cdot~V_R" title="J_C = \frac{1}{24} c_2~\cdot~V_R" /></a>

where

  - C3 pathway: <a href="https://www.codecogs.com/eqnedit.php?latex=c_2&space;=&space;(p_i&space;-&space;\Gamma_*)(p_i&space;K_C&space;(1&space;&plus;&space;\frac{pO_2}{K_O}))^{-1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_2&space;=&space;(p_i&space;-&space;\Gamma_*)(p_i&space;K_C&space;(1&space;&plus;&space;\frac{pO_2}{K_O}))^{-1}" title="c_2 = (p_i - \Gamma_*)(p_i K_C (1 + \frac{pO_2}{K_O}))^{-1}" /></a>
  - C4 pathway: <a href="https://www.codecogs.com/eqnedit.php?latex=c_2&space;=&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_2&space;=&space;1" title="c_2 = 1" /></a> 

Carboxylation capacity of Rubisco *V<sub>R</sub>* will be calculated by
optimizing daily assimilation *A<sub>nd</sub>* (see [Photosynthesis](Photosynthesis)).

This is based on the ‘strong optimality hypothesis’ by Haxeltine (1996),
Dewar (1996) and Prentice (2000) that nitrogen content and Rubisco
activity of leaves vary both seasonally and with canopy position in such
a way as to maximize net photosynthesis.

Components are

  - *&theta;* = 0.7 is a constant, 
  - *K<sub>O</sub>* and *K<sub>C</sub>* are Michaelis-Menten half-saturation constants, 
  - *p<sub>i</sub>* is the internal partial pressure of CO<sub>2</sub> given as *P<sub>i</sub>* =
    &lambda;&middot; *p<sub>a</sub>*, *p<sub>a</sub>* is ambient partial pressure, 
  - &Gamma;<sub>*</sub> is the carbon dioxide compensation point.

The kinetic parameters *K<sub>O</sub>*, *K<sub>C</sub>* and &tau; are temperature
dependent; their temperature dependence is computed as

<a href="https://www.codecogs.com/eqnedit.php?latex=k=k_{25}\cdot&space;{Q_{10}}^{(T-25)/10}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k=k_{25}\cdot&space;{Q_{10}}^{(T-25)/10}" title="k=k_{25}\cdot {Q_{10}}^{(T-25)/10}" /></a>

where *k<sub>25</sub>* is the value of the parameter at 25°C and *Q<sub>10</sub>* is
the relative change in the parameter for a 10°C increase in temperature
(T). ([Haxeltine & Prentice, 1996](http://www.jstor.org/stable/2390165?seq=1#page_scan_tab_contents\)))

Carbon compensation point is determined with the partial pressure of
oxygen *pO<sub>2</sub>* and &tau;: <a href="https://www.codecogs.com/eqnedit.php?latex=\Gamma_*&space;=&space;(pO_2)/(2\tau)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\Gamma_*&space;=&space;(pO_2)/(2\tau)" title="\Gamma_* = (pO_2)/(2\tau)" /></a>

&tau; in the code is calculated in
source:trunk/src/lpj/photosynthesis.c as  

<a href="https://www.codecogs.com/eqnedit.php?latex=\tau=\tau_{25}\cdot&space;q10_{\tau}^{(T-25)\cdot&space;0.1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\tau=\tau_{25}\cdot&space;q10_{\tau}^{(T-25)\cdot&space;0.1}" title="\tau=\tau_{25}\cdot q10_{\tau}^{(T-25)\cdot 0.1}" /></a>

and reflects the ability of Rubisco to discriminate between CO<sub>2</sub> and
O<sub>2</sub>.
