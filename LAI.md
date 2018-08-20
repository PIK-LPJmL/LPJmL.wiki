# LAI

The leaf area index (LAI) measures the leaf area per area ground. The
leaf area index thus is a measure of how efficiently the plants can
capture the incoming light. Depending on the architecture, thickness and
other properties of the leaf, almost all light (i.e. energy) is
intercepted at an LAI of 3 (e.g. maize) to 5.

The LAI is closely related to the [fpar](fpar) computations based on
Lambert and Beer’s law  

<a href="https://www.codecogs.com/eqnedit.php?latex=fpar&space;=&space;1&space;-&space;\exp&space;(-0.5&space;\cdot&space;LAI)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?fpar&space;=&space;1&space;-&space;\exp&space;(-0.5&space;\cdot&space;LAI)" title="fpar = 1 - \exp (-0.5 \cdot LAI)" /></a>

but this may not be suitable for all crops. It works well for wheat, but
not for maize.  
For maize, which basically does not ever reach LAI values of \>5, a
linear relationship of LAI and fpar has been described,  

<a href="https://www.codecogs.com/eqnedit.php?latex=fpar&space;=&space;0.2558&space;\cdot&space;LAI-0.0024" target="_blank"><img src="https://latex.codecogs.com/gif.latex?fpar&space;=&space;0.2558&space;\cdot&space;LAI-0.0024" title="fpar = 0.2558 \cdot LAI-0.0024" /></a>


![fpar_maize](https://user-images.githubusercontent.com/11943892/44329755-97c93c00-a465-11e8-9cbb-e3902ec3218b.png)

For the phenology of crops, a maximum LAI (LAImax) is prescribed,
currently at country level, which can vary between 7 (5 for maize) and
1.

See more details in the
[calibration](Scripts_for_post-processing#R-script-for-LAI-max-calibration)
of agricultural production [intensity](intensity). The current
[calibration](Scripts_for_post-processing#R-script-for-LAI-max-calibration)
of agricultural production [intensity](intensity) uses a combined calibration
of LAImax (plant performance, density), [alphaA](alphaA) (homogeneity of
the stand) and [harvest index](harvest_index) (high-yielding [varieties](varieties) in
intensely managed stands only).

## See also

\#304
