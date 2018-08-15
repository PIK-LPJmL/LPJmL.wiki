# The soil water routine

[[_TOC_]]

## Description of the 5-layer soil hydrology

### Infiltration

Infiltration is a key component to hydrological process. We have
introduced a simple infiltration model where infiltration rate (*infil*
in mm) depends on the soil water content of the first layer as
following:  

<a href="https://www.codecogs.com/eqnedit.php?latex=infil=P&space;\cdot&space;\sqrt{1-\frac{SW_{(0)}-WPW_{(0)}}{UL_{(0)}-WPW_{(0)}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?infil=P&space;\cdot&space;\sqrt{1-\frac{SW_{(0)}-WPW_{(0)}}{UL_{(0)}-WPW_{(0)}}}" title="infil=P \cdot \sqrt{1-\frac{SW_{(0)}-WPW_{(0)}}{UL_{(0)}-WPW_{(0)}}}" /></a>

*SW*<sub>(0)</sub> is the total soil water content and *UL*<sub>(0)</sub> is the soil
water content at saturation of the first layer in mm. *WPW*<sub>(0)</sub> is
the soil water content at wilting point in mm. *P* is the precipitation
of the day in mm. The surplus water, which has not infiltrated is
assumed as surface runoff.

In the code, Sibyll also implemented the GREEN_AMPT approach, which she
considers to be better. However it is commented in the code
[waterbalance.c (line 121)](https://github.com/PIK-LPJmL/LPJmL/tree/master/src/soil/waterbalance.c\#L121) and
[waterbalance.c (line 159)](https://github.com/PIK-LPJmL/LPJmL/tree/master/src/soil/waterbalance.c\#L159) because it requires data on
duration of rain and rain intensity, which are not available in
sufficient quality at the global scale. This approach, however, can be
used for regional applications, where better data may be available.

### Evaporation

Daily evaporation from bare soil *E*<sub>S</sub>) occurs at the simulated
fraction of the grid cell (1-*f*<sub>v</sub>) not covered by vegetation
(determined annually), which may extend towards the plant-covered area
according to the daily status of PFT-specific leaf phenology.
Evaporation declines linearly as the soil dries, a simple approach that
is suitable for large scales (Huang et al., 1996).  

<a href="https://www.codecogs.com/eqnedit.php?latex=E_{S}=E_q&space;\cdot&space;\alpha&space;\cdot&space;wr30^2&space;\cdot&space;(1-f_{v})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?E_{S}=E_q&space;\cdot&space;\alpha&space;\cdot&space;wr30^2&space;\cdot&space;(1-f_{v})" title="E_{S}=E_q \cdot \alpha \cdot wr30^2 \cdot (1-f_{v})" /></a>

where *wr30* represents the relative moisture in the upper 30 cm of the
soil column, where soil moisture is taking into account to 2/3 and the
second layer to 1/3. The evaporated water is taken to 2/3 from the first
layer and to one third from the second layer, while it changes the soil
moisture of the whole layer. *&alpha;* represents the
Priestley-Taylor-coefficient of 1.32. *E*<sub>S</sub> is limited by the energy
which is already used by interception, sublimation and transpiration see
[Evapotranspiration](Evapotranspiration).

### Percolation

We have introduced a new percolation scheme to be able to simulate the
free water in the soil bucket. Percolation is calculated by the storage
routine technique (Arnold et al., 1990) as used in regional hydrological
models e.g. SWIM.  

<a href="https://www.codecogs.com/eqnedit.php?latex=FW_{(t&plus;1,i)}=FW_{(t,i)}&space;\cdot&space;\exp&space;\left(&space;-&space;\frac{\Delta&space;t}{TT_{(i)}}&space;\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?FW_{(t&plus;1,i)}=FW_{(t,i)}&space;\cdot&space;\exp&space;\left(&space;-&space;\frac{\Delta&space;t}{TT_{(i)}}&space;\right)" title="FW_{(t+1,i)}=FW_{(t,i)} \cdot \exp \left( - \frac{\Delta t}{TT_{(i)}} \right)" /></a>
 
where *FW*<sub>(t,i)</sub> and *FW*<sub>(t+1,i)</sub> are the soil water content
between saturation and field capacity at the beginning and the end of
the day for all soil layers *i*. &Delta;*t* is the time interval 24 h
here and *TT*<sub>(i)</sub> determines the travel time through the soil layer
in hours:  

<a href="https://www.codecogs.com/eqnedit.php?latex=TT_{(i)}=\frac{FW_{(i)}}{HC_{(i)}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?TT_{(i)}=\frac{FW_{(i)}}{HC_{(i)}}" title="TT_{(i)}=\frac{FW_{(i)}}{HC_{(i)}}" /></a>

where *HC*<sub>(i)</sub> is the hydraulic conductivity of the layer in mm
h<sup>-1</sup>:

<a href="https://www.codecogs.com/eqnedit.php?latex=HC_{(i)}=SC_{(i)}&space;\cdot&space;\left(&space;\frac{SW&space;_{(i)}}{UL_{(i)}}&space;\right)^{\beta_{(i)}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?HC_{(i)}=SC_{(i)}&space;\cdot&space;\left(&space;\frac{SW&space;_{(i)}}{UL_{(i)}}&space;\right)^{\beta_{(i)}}" title="HC_{(i)}=SC_{(i)} \cdot \left( \frac{SW _{(i)}}{UL_{(i)}} \right)^{\beta_{(i)}}" /></a>

where *SC*<sub>(i)</sub> is the saturated conductivity in mm h<sup>-1</sup> and
*SW*<sub>(t, i)</sub> is the total soil water content of the layer in mm and
*UL*<sub>(i)</sub> is the soil water content at saturation in mm. Thus
percolation can be calculated by subtracting *FW*<sub>(t,i)</sub> from
*FW*<sub>(t+1,i)</sub> for all soil layer:

<a href="https://www.codecogs.com/eqnedit.php?latex=perc_{(i)}=FW_{(i)}\cdot&space;\left[&space;1-\exp\left(&space;\frac{-\Delta&space;t}{TT_{(i)}}&space;\right)&space;\right]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?perc_{(i)}=FW_{(i)}\cdot&space;\left[&space;1-\exp\left(&space;\frac{-\Delta&space;t}{TT_{(i)}}&space;\right)&space;\right]" title="perc_{(i)}=FW_{(i)}\cdot \left[ 1-\exp\left( \frac{-\Delta t}{TT_{(i)}} \right) \right]" /></a>

Percolation is limited by soil moisture of the lower layer similar to the infiltration approach.  

<a href="https://www.codecogs.com/eqnedit.php?latex=perc_{(i)}=perc_{(i)}&space;\cdot&space;\sqrt{1-\frac{SW_{(i)}-WPW_{(i)}}{UL_{(i)}-WPW_{(i)}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?perc_{(i)}=perc_{(i)}&space;\cdot&space;\sqrt{1-\frac{SW_{(i)}-WPW_{(i)}}{UL_{(i)}-WPW_{(i)}}}" title="perc_{(i)}=perc_{(i)} \cdot \sqrt{1-\frac{SW_{(i)}-WPW_{(i)}}{UL_{(i)}-WPW_{(i)}}}" /></a>

Excess water over the saturation produce lateral runoff and at the base
the seepage can be assumed as groundwater runoff (output MSEEPAGE).

### Output variables

  - MSWCi is the fractional saturation of soil water content *swc* in
    layer i per month.  
    This fraction is the portion of the waterholding capacity *whc* (=
    field capacity *fc* - permanent wilting point *pwp*).  
    To have the fraction of the pore space filled with water *pwf*, take
    *swc &middot; whc + pwp*.  
    The volumentric water content *vwc* can be calculated by dividing
    the pore water fraction by the water content at saturation *wsat*:
    *vwc = pwf / wsat*. 
  - MDISCHARGE is monthly discharge in hm3/d
  - MRUNOFF is monthly runoff in mm/month.  
    It is the sum of the three components:
      - MRUNOFF\_SURF, the surface runoff (mm/month) that occurs when
        the upper soil layer is saturated and,
      - MRUNOFF\_LAT, the lateral runoff from all layers (mm/month) that
        occur when the respective soil layer is saturated
      - MSEEPAGE, the seepage water (mm/month) that percolates through
        the lowest soil layer. This contributes to groundwater recharge
        but is not identical to that.

## Details

[Soilwater](Soilwater) describes the routine:

[waterbalance.c](https://github.com/PIK-LPJmL/LPJmL/tree/master/src/soil/waterbalance.c)

## Technical Note

There is still not all published, see #Evaporation

## Developer(s)

Sibyll Schaphoff, Jens Heinke

## See Also

[Evapotranspiration](Evapotranspiration)

## References
