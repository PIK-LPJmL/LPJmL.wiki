# Plant functional types (PFTs)

[[_TOC_]]

## the plant functional type concept

Representation of vegetation in LPJ: The concept of Plant Functional
Types (PFTs).

Classification of plants based on functional differences (PFTs, CFTs,
BFTs and sub-classes).  
Representation of plants types based on functional structures (pools)
and traits ([parameters](parameter)).

The idea of plant functional types (PFTs) is to represent the various
plant species as a small number of discrete representatives, which
captures the most important differences in terms of plant strategies
(evergreen vs. deciduous). All differences between species grouped
within a PFT are assumed to be unimportant for the dynamics modeled
(vegetation dynamics, carbon and water cycle). [Boris may have
something to add here]. A paper on the idea of plant functional types
and their limitations can be found here:  
http://onlinelibrary.wiley.com/doi/10.1029/2010JG001430/full

## 9 PFTs in LPJmL

9 plant functional types are defined in the parameter file
source:trunk/par/pft.par (in directory LPJROOT/par) in the following
order:

1.  Tropical broadleaved evergreen tree
2.  Tropical broadleaved raingreen tree
3.  Temperate needleleaved evergreen tree 
4.  Temperate broadleaved evergreen tree 
5.  Temperate broadleaved summergreen tree 
6.  Boreal needleleaved evergreen tree 
7.  Boreal broadleaved summergreen tree
8.  C3 perennial grass
9.  C4 perennial grass

They are differentiated by physiological, morphological, phenological,
bioclimatic and fire-response attributes.  
Photosynthesis is calculated daily, while PFT population densities are
updated annually.  
PFTs can be mixed within a stand.

## 3 BFTs in LPJmL

BFT = Bioenergy Functional Type

1.  Bioenergy tropical tree
2.  Bioenergy temperate tree
3.  Bioenergy C4 grass

## 12 CFTs in LPJmL

CFT = Crop Functional Type

1.  Temperate cereals
2.  Rice
3.  Maize
4.  Tropical cereals
5.  Pulses
6.  Temperate roots
7.  Tropical roots
8.  Oil crops sunflower
9.  Oil crops soybean
10. Oil crops groundnut
11. Oil crops rapeseed
12. Sugarcane

## PFT parameters and their meaning

see [[parameter|here]]

## PFT-specific outputs

PFT-specific output files defined in source:trunk/par/outputvars.par
are:

|               |               |                      |                           |          |           |
| ------------- | ------------- | -------------------- | ------------------------- | -------- | --------- |
| **id**        | **name**      | **variable(NetCDF)** | **description**           | **unit** | **scale** |
| PFT_NPP      | pft_npp      | NPP                  | PFT-specific NPP          | gC/m2/yr | 1.0       |
| PFT_GCGP     | pft_gcgp     | GCGP                 | PFT-specific water stress |          | 1.0       |
| PFT_HARVEST  | pft_harvest  | harvest              | harvested carbon          | gC/m2/yr | 1.0       |
| PFT_RHARVEST | pft_rharvest | rharvest             | harvested residual carbon | gC/m2/yr | 1.0       |
| PFT_AIRRIG   | pft_airrig   | PFT_irrig           | CFT-specific irrigation   | mm/yr    | 1.0       |

These can be grid-scaled or not. For grid-based output, set
WITH_GRIDBASED in the LPJmL .conf file. Then the stand fraction (for
PFTs) and the cftfrac (for CFTs) is multiplied with the output data.

Note that the output file for the fractional projective cover **fpc.nc**
contains the following 10 PFT types (**10 bands**):

1 fraction natural vegetation (\<1 when with landuse)  
2 Tropical broadleaved evergreen tree  
3 Tropical broadleaved raingreen tree  
4 Temperate needleleaved evergreen tree  
5 Temperate broadleaved evergreen tree  
6 Temperate broadleaved summergreen tree  
7 Boreal needleleaved evergreen tree  
8 Boreal broadleaved summergreen tree  
9 C3 perennial grass  
10 C4 perennial grass

So there are 10 natural PFTs (the first band in fpc.nc is total frac
natural vegetation).

In the pft_harvest.SUFFIX.nc, the order of the PFTs is as follows:

**pft_harvest.grid.nc** is harvested carbon and contains **32 bands**
comprising 16 rainfed and 16 irrigated cfts

Rainfed CFTs  
1 Temperate cereals (wheat, rye, barley; wheat)  
2 Rice (paddy rice; rice)  
3 Maize (maize for food; maize)  
4 Tropical cereals (millet, sorghum; millet)  
5 Pulses (pulses; field peas)  
6 Temperate roots (sugar beet; sugar beet)  
7 Tropical roots (cassava; cassava)  
8 Sunflower (sunflower; sunflower)  
9 Soybean (soybean; soybean)  
10 Groundnuts (groundnuts; groundnuts)  
11 Rapeseed (rapeseed; rapeseed)  
12 Sugarcane (sugarcane: sugarcane)  
13 others (potatoes, oil palm, citrus, date palm, grapes/vine, cotton,
cocoa, coffee, other perennial crops, other annual crops; managed
grassland)  
14 managed grasslands (pastures; managed grasslands)  
15 bio-energy grass  
16 bio-energy tree  
Number 17 until 32 are in the same order as 1-16 and contain the
irrigated CFTs

So, 16 rainfed + 16 irrigated cfts = 32 variables.

**pft_npp.grid.nc** contains **41 bands** = 9 PFT + 32 CFTs
