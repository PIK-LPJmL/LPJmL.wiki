# Light limited photosynthesis rate *J<sub>E</sub>*

Adopted after the dissertation of Stephen Sitch

<a href="https://www.codecogs.com/eqnedit.php?latex=J_E&space;=&space;c_1&space;\cdot&space;~c_q&space;\cdot~c_{mass}&space;\cdot~daylength^{-1}&space;\cdot~APAR" target="_blank"><img src="https://latex.codecogs.com/gif.latex?J_E&space;=&space;c_1&space;\cdot&space;~c_q&space;\cdot~c_{mass}&space;\cdot~daylength^{-1}&space;\cdot~APAR" title="J_E = c_1 \cdot ~c_q \cdot~c_{mass} \cdot~daylength^{-1} \cdot~APAR" /></a>

where

  - C3 pathway: <a href="https://www.codecogs.com/eqnedit.php?latex=c_1&space;=&space;\alpha_{c3}&space;\cdot&space;T_{stress}&space;\frac{p_i&space;-&space;\Gamma_*}{p_i-2\Gamma_*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_1&space;=&space;\alpha_{c3}&space;\cdot&space;T_{stress}&space;\frac{p_i&space;-&space;\Gamma_*}{p_i-2\Gamma_*}" title="c_1 = \alpha_{c3} \cdot T_{stress} \frac{p_i - \Gamma_*}{p_i-2\Gamma_*}" /></a>
  - C4 pathway: <a href="https://www.codecogs.com/eqnedit.php?latex=c_1&space;=&space;\alpha_{c4}&space;\cdot&space;T_{stress}&space;\frac{\lambda}{\lambda_{mc4}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_1&space;=&space;\alpha_{c4}&space;\cdot&space;T_{stress}&space;\frac{\lambda}{\lambda_{mc4}}" title="c_1 = \alpha_{c4} \cdot T_{stress} \frac{\lambda}{\lambda_{mc4}}" /></a>

Components are

  - *&alpha;<sub>c3</sub>* and *&alpha;<sub>c4</sub>* are intrinsic quantum
    efficiencies for CO<sub>2</sub> uptake for C3 and C4 plants, respectively
    (in source:trunk/par/param.par)
  - *c<sub>mass</sub>=12* molar mass of carbon, 
  - *c<sub>q</sub>* conversion factor for solar radiation at 550 *&mu;m* from
    *J/m<sup>2</su>* to *E/m<sup>2</sup>*, 
  - *p<sub>i</sub>* is the internal partial pressure of CO<sub>2</sub> given as *P<sub>i</sub>* =
    *&lambda;* *&middot;* *p<sub>a</sub>*, *p<sub>a</sub>* is ambient partial pressure, 
  - *&lambda;* describes the ratio of the intercellular to ambient
    CO<sub>2</sub> concentration
  - *T<sub>stress</sub>* is the PFT-specific temperature inhibition function,
    limiting photosynthesis at low and high temperatures,
  - &Gamma;<sub>*</sub> is the carbon dioxide compensation point.
  - The factor *&lambda;/&lambda;<sub>mc4</sub>* reproduces the effect of
    reduced *p<sub>i</sub>* on C4 photosynthesis, *&lambda;<sub>mc4</sub>* is the
    non-water-stressed value of *&lambda;* in C4 plants. 

Temperature stress *T<sub>stress</sub>* is formulated with PFT-specific
parameters *T<sub>1</sub>* to *T<sub>4</sub>*: $<a href="https://www.codecogs.com/eqnedit.php?latex=T_{stress}&space;=&space;\frac{1-0.001&space;\cdot&space;e^{T_3(T-T_4)}}{1&plus;e^{T_1(T_2-T)}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?T_{stress}&space;=&space;\frac{1-0.001&space;\cdot&space;e^{T_3(T-T_4)}}{1&plus;e^{T_1(T_2-T)}}" title="T_{stress} = \frac{1-0.001 \cdot e^{T_3(T-T_4)}}{1+e^{T_1(T_2-T)}}" /></a> and calculated in
source:trunk/src/lpj/temp\_stress.c. This [PFT](plant_functional_types)-sepcific temperature inhibition of photosynthesis is not
part of the original description by [Haxeltine and
Prentice 1996](http://www.jstor.org/stable/2390165?seq=1#page_scan_tab_contents),
but was introduced by [Sitch et
al. 2003](http://onlinelibrary.wiley.com/enhanced/doi/10.1046/j.1365-2486.2003.00569.x/)

Carbon compensation point is determined with the partial pressure of
oxygen *pO<sub>2</sub>* and *&tau;*: &Gamma;<sub>*</sub> = (*pO<sub>2</sub>*)/(*&tau;)

*&tau;* in the code is calculated in
[photosynthesis.c[(https://github.com/PIK-LPJmL/LPJmL/blob/master/src/lpj/photosynthesis.c) as  

<a href="https://www.codecogs.com/eqnedit.php?latex=\tau=\tau_{25}\cdot&space;q10_{\tau}^{(T-25)\cdot&space;0.1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\tau=\tau_{25}\cdot&space;q10_{\tau}^{(T-25)\cdot&space;0.1}" title="\tau=\tau_{25}\cdot q10_{\tau}^{(T-25)\cdot 0.1}" /></a>

and reflects the ability of Rubisco to discriminate between  CO<sub>2</sub> and
 O<sub>2</sub>.
