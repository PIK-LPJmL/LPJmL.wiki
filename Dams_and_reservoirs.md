# Dams and Reservoirs

[[_TOC_]]

## Description

Reservoirs play a big role in the global hydrological cycle. Depending
on the size of the reservoir, they significantly change the natural
discharge pattern of rivers downstream of the dam. Moreover, reservoirs
that are build for irrigation provide additional water supply during dry
seasons. This module was developed to improve the simulation of
discharge in impacted basins, as well as the supply of irrigation water
from the reservoir to nearby irrigated areas.

## Details

### Data preparation

The information about the location, building year, capacity, area and
purposes of the reservoirs are obtained from the GRanD database (Lehner
et al, 2011). The coordinates of the reservoirs did not always fall in
the right gridcell on the 0.5 degree river network. Therefore, all
reservoir larger than 5 km<sup>3</sup> were checked and eventually relocated to
the corresponding location on the gridded network. Therefore, there are
two different input files to use with the STN network and the DDM
network (see input)

### The algorithm

A reservoir is considered in the model from the (simulation) year that
it was built. The reservoir is filled daily with discharge from upstream
and precipitation. The start of an operational year for a reservoir is
defined as the month when mean monthly inflow shifts from being higher
than the mean annual inflow to being lower than the mean annual inflow.
At the beginning of the operational year, the actual storage in the
reservoir is compared with the maximum storage capacity of the
reservoir. To adjust the reservoir release to interannual fluctuations
in inflow, a release coefficient is calculated:

<a href="https://www.codecogs.com/eqnedit.php?latex=k_{rls,y}=S_{first,y}/\alpha&space;C" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k_{rls,y}=S_{first,y}/\alpha&space;C" title="k_{rls,y}=S_{first,y}/\alpha C" /></a>

where S<sub>first,y</sub> is the actual reservoir storage at the beginning of the operational year y, C is the maximum storage capacity of the reservoir and <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha" title="\alpha" /></a> is a dimensionless constant that can be
interpreted as the preferred storage level at the start of the new
operational year. <a href="https://www.codecogs.com/eqnedit.php?latex=\alpha" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\alpha" title="\alpha" /></a> is currently set to 0.85, as in Hanasaki et
al. (2006).

A monthly ‘target release’ *r<sub>m,y</sub>* (L d<sup<-1</sup>) for month m in
operational year y can be interpreted as the optimal release of the
reservoir if reservoir capacity would not be limited. The target release
depends on the function of the reservoir: for a reservoir that is not
built primarily for irrigation (but e.g. hydropower, flood control,
navigation), the target release is assumed to be constant during the
year

<a href="https://www.codecogs.com/eqnedit.php?latex=r'_{m,y}=i_{mean}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r'_{m,y}=i_{mean}" title="r'_{m,y}=i_{mean}" /></a>
where i<sub>mean</sub> is the mean annual inflow (L d<sup>-1</sup>) over the last
20 years. The target release for irrigation reservoirs is defined as:

<a href="https://www.codecogs.com/eqnedit.php?latex=r^{'}_{m,y}=\left\{\begin{matrix}&space;\frac{i_{mean,m}}{10}&plus;&space;\frac{9}{10}\cdot&space;i_{mean}&space;\cdot&space;\frac{d_{mean,m}}{d_{mean}}&space;\quad&space;\mathrm{if}&space;\quad&space;d_{mean}\geq&space;0.5&space;i_{mean}&space;\\&space;i_{mean}&space;&plus;&space;d_{mean,m}&space;-&space;d_{mean}&space;\quad&space;\mathrm{if}&space;\quad&space;d_{mean}&space;<&space;0.5&space;i_{mean}&space;\end{matrix}\right." target="_blank"><img src="https://latex.codecogs.com/gif.latex?r^{'}_{m,y}=\left\{\begin{matrix}&space;\frac{i_{mean,m}}{10}&plus;&space;\frac{9}{10}\cdot&space;i_{mean}&space;\cdot&space;\frac{d_{mean,m}}{d_{mean}}&space;\quad&space;\mathrm{if}&space;\quad&space;d_{mean}\geq&space;0.5&space;i_{mean}&space;\\&space;i_{mean}&space;&plus;&space;d_{mean,m}&space;-&space;d_{mean}&space;\quad&space;\mathrm{if}&space;\quad&space;d_{mean}&space;<&space;0.5&space;i_{mean}&space;\end{matrix}\right." title="r^{'}_{m,y}=\left\{\begin{matrix} \frac{i_{mean,m}}{10}+ \frac{9}{10}\cdot i_{mean} \cdot \frac{d_{mean,m}}{d_{mean}} \quad \mathrm{if} \quad d_{mean}\geq 0.5 i_{mean} \\ i_{mean} + d_{mean,m} - d_{mean} \quad \mathrm{if} \quad d_{mean} < 0.5 i_{mean} \end{matrix}\right." /></a>

where i<sub>mean,m</sub> is the mean monthly inflow, and d<sub>mean</sub> and d<sub>mean,m</sub> are the mean annual and mean monthly irrigation demand to
the reservoir respectively (all in L d<sup>-1</sup> calculated over the last
20 years). This release algorithm is based on Hanasaki et al. (2006),
but has been slightly adjusted. The minimum release of a reservoir is
set to 10% of the mean monthly inflow, allowing the outflow to follow
the irrigation demand as much as possible, but always leaving 10% of the
mean monthly inflow in the river, following the natural intra-annual
flow variability.

The actual reservoir release *r<subs>m,y</sub>* in month m year y (L d<sup>-1</sup>)
depends on the relative size of the reservoir:

<a href="https://www.codecogs.com/eqnedit.php?latex=r_{m,y}=\left&space;\{&space;\begin{array}{lr}&space;k_{rls,y}&space;\times&space;r'_{m,y}&space;&,&space;(c&space;>&space;0.5)&space;\\&space;\left&space;(\frac{c}{0.5}\right&space;)^2&space;k_{rls,y}\times&space;r'_{m,y}&plus;\left&space;\{&space;1-\left&space;(\frac{c}{0.5}\right&space;)^2\right&space;\}&space;i_{m,y}&space;&&space;,(0&space;\le&space;c&space;\le&space;0.5)&space;\end{array}&space;\right&space;." target="_blank"><img src="https://latex.codecogs.com/gif.latex?r_{m,y}=\left&space;\{&space;\begin{array}{lr}&space;k_{rls,y}&space;\times&space;r'_{m,y}&space;&,&space;(c&space;>&space;0.5)&space;\\&space;\left&space;(\frac{c}{0.5}\right&space;)^2&space;k_{rls,y}\times&space;r'_{m,y}&plus;\left&space;\{&space;1-\left&space;(\frac{c}{0.5}\right&space;)^2\right&space;\}&space;i_{m,y}&space;&&space;,(0&space;\le&space;c&space;\le&space;0.5)&space;\end{array}&space;\right&space;." title="r_{m,y}=\left \{ \begin{array}{lr} k_{rls,y} \times r'_{m,y} &, (c > 0.5) \\ \left (\frac{c}{0.5}\right )^2 k_{rls,y}\times r'_{m,y}+\left \{ 1-\left (\frac{c}{0.5}\right )^2\right \} i_{m,y} & ,(0 \le c \le 0.5) \end{array} \right ." /></a>

where c equals maximum storage capacity / mean annual inflow

If the reservoir is not built for irrigation purposes, the water is
released directly into the river. Otherwise, part of the released water
can be diverted to irrigated land, except for the water needed to
fulfill the environmental flow requirements (10% of the mean monthly
inflow in this case).  
The area that can be supplied from a reservoir is determined by
elevation and . All cells requesting water from a reservoir must lie at
lower altitudes than the cell with the reservoir. Further, they must
either be situated along the main river downstream of the reservoir, or
within reach of this main river at a distance of maximum 5 cells
upstream (approx 250 km at the equator). Consequently, an irrigated cell
can be supplied by two or more reservoirs, in which case the irrigation
demand of that cell is shared between the reservoirs proportional to
their mean volumes. The mean volume of water stored in a reservoir can
change from year to year, and hence shares are updated annually.

Irrigation demands vary from day to day and water that is released for
irrigation is made available for a 5 day period. If the water is not
used within these 5 days, it is released back into the river, and hence
storage possibilities in the conveyance system are simulated. A
reservoir’s total water demand is compared with the water that was
released from the reservoirs for irrigation. If the total demand can
only partly be fulfilled, all cells get the same percentage of the water
they requested.

A summary of the operational rules for water supply from reservoirs can
be found in figure 1.

<img src="figure1.jpg" width=80%>

Figure 1: Schematic representation of the reservoir and irrigation algorithm

### Results

<img src="figure10.jpg" width=80%>

Figure 2:Simulated contributions of reservoirs to total irrigation water supply (average for 1981-2000). Colors represent the additional water withdrawal for irrigation in an ILIM simulation with reservoirs compared to an ILIM simulation without reservoirs. The dots show locations of large reservoirs from which irrigation is supplied, either as a main (red) or secondary (pink) purpose.

## Technical Note

### Flags

Use flags in lpjml.conf:  
WITH\_RESERVOIRS  
RIVER\_ROUTING

The reservoirs can only be used with river routing and should be run
with limited or potential irrigation setting.

### Main function(s)

all functions in https://github.com/PIK-LPJmL/LPJmL/blob/master/src/reservoir/

### Input and parameters

The reservoirs module needs two input files:  
1\. elevation above sea level to determine which cells can get water
from a reservoir: only cells that are lower can be supplied from a
reservoir. **elevation.bin**  
2\. the information about the reservoirs: location, year they were
build, capacity (volume), area, main purpose (irrigation, hydropower, or
other). **reservoir\_info\_grand5.bin** relates to the STN river network
and **reservoirs\_grand\_DDM.bin** should be used with DDM network.

## Developer(s)

idea, concept, writing code and paper:  
Hester Biemans

additional code writing:  
Werner von Bloh, Jens Heinke

## See Also

[input](Input), [river routing](River_Routing), [irrigation](Irrigation)

## References

Biemans, H., I. Haddeland, P. Kabat, F. Ludwig, R.W.A. Hutjes, J.
Heinke, W. von Bloh, D. Gerten (2011). Impact of reservoirs on river
discharge and irrigation water supply during the 20th century. Water
Resources Research, volume 47.

Lehner, B., C. Reidy Liermann, C. Revenga, B. Fekete, C. Vörösmarty, P.
Crouzet, P. Döll, M. Endejan, K. Frenken, J. Magome, C. Nilsson, J.
Robertson, R. Rödel, N. Sindorf and D. Wisser, 2011. High resolution
mapping of global reservoirs and dams and their impact on downstream
rivers. Frontiers in Ecology and the Environment.
