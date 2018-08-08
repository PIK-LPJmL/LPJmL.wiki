# Heterotrophic respiration

Rh is the sum over carbon emissions from three carbon pools (litter,
intermediate and slow soil organic matter), for each PFT. Each pool has
an assigned turnover rate (0.3, 0.03 and 0.001 a<sup>-1</sup> at 10°C, resp.) and decomposition rates are calculated as a function of turnover rate,
air and soil temperature and moisture. The temperature sensitivity of Rh
is an Arrhenius type function with decreasing Q10 values (Lloyd &
Taylor,
    1994).


## Technical Notes

### Main function(s)

[littersom.c](https://github.com/PIK-LPJmL/LPJmL/blob/master/src/soil/littersom.c)

### Input and parameters

Parameters are defined in [param.par](https://github.com/PIK-LPJmL/LPJmL/blob/master/par/param.par) or [lpjparam.js](https://github.com/PIK-LPJmL/LPJmL/blob/master/par/lpjparam.js) respectively

### References

Lloyd J, Taylor J (1994) On the temperature dependence of soil
respiration. Functional ecology, 8, 315–323.
