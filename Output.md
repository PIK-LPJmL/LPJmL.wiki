# Output

[[_TOC_]]

## Output files

There are three different types of output files:

  - annual outputs, one value per pixel or CFT/PFT specific (61 files)
  - monthly outputs (54 files)
  - daily outputs (43 files)

You find information in

  - source:trunk/include/conf.h listing the variables
  - source:trunk/par/outputvars.par giving the variables, units and
    description

### File format of the main outputs

| **file name**                                          | **data type\[size\]** | **content**                                                | **data unit\[scaled\]**                  | **dimension**                       | **comment**                                  |  
|---|---|---|---|---|---|  
| <span class="underline">general</span>                 |
| grid.bin                                               | short \[2 bytes\]     | coordinates                                                | deg\*100                                 | 2(lon,lat)\*[grid cells](grid_cells)      |                                              |
| vegc.bin                                               | float \[4 bytes\]     | vegetation carbon pool                                     | gC/m²                                    | c([grid cells](grid_cells), nyears)       |                                              |
| litc.bin                                               | float \[4 bytes\]     | litter carbon pool                                         | gC/m²                                    | c([grid cells](grid_cells), nyears)       |                                              |
| soilc.bin                                              | float \[4 bytes\]     | soil carbon pool                                           | gC/m²                                    | c([grid cells](grid_cells), nyears)       |                                              |
| firec.bin                                              | float \[4 bytes\]     | carbon released by fire                                    | gC/m²                                    | c([grid cells](grid_cells), nyears)       |                                              |
| mprec.bin                                              | float \[4 bytes\]     | monthly precipitation                                      | mm                                       | c([grid cells](grid_cells), 12, nyears)   | valid for all output files starting with “m” |
| mnpp.bin                                               | float \[4 bytes\]     | monthly net primary production                             | gC/m²                                    | c([grid cells](grid_cells), 12, nyears)   |                                              |
| mrh.bin                                                | float \[4 bytes\]     | monthly respiration                                        | gC/m²                                    | c([grid cells](grid_cells), 12, nyears)   |                                              |
| **natural vegetation**     |
| fpc.bin                                                | float \[4 bytes\]     | foliage projected cover of natural vegetation in grid cell | % |   c(ncell, [ncft](https://github.com/PIK-LPJmL/LPJmL/wikis/Crop_functional_types)*2+9                      | 1.band in (npft+1): total fraction of natural vegetation, 2. to last band: pfts follow in the order they occur in pft.par
| firef.bin (?)                                          | float \[4 bytes\]     | fire return interval                                       | 1/fraction of grid cell burned this year |                                     |                                              |
| **agricultural vegetation** |
| sdates.bin                                             | short \[2 bytes\]     | sowing date                                                | dayofyear \[1:365\]                      | c([grid cells](grid_cells), 24, nyears)   | 12 crops irrigated/rainfed                   |
| hdates.bin                                             | short \[2 bytes\]     | harvest date                                               | dayofyear \[1:365\]                      | c([grid cells](grid_cells), 24, nyears)   | 12 crops irrigated/rainfed                   |
| growing\_period.bin                                    | float \[4 bytes\]     | length of growing period                                   | length of growing period in days         | c([grid cells](grid_cells), 28, nyears)   | (12 ncfts + grass) \*2                       |
| pft\_harvest.pft.bin                                   | float \[4 bytes\]     | crop yield                                                 | gC/m²                                    | c(ncell, \[\[Crops                  | ncft\]\]\*2 , nyears)                        |
| pft\_rharvest.pft.bin                                  | float \[4 bytes\]     | [crop residue](https://github.com/PIK-LPJmL/LPJmL/wikis/Residue_management) yield                              |       gC/m²           |               c(ncell, [ncft](https://github.com/PIK-LPJmL/LPJmL/wikis/Crop_functional_types)*2, nyears)                  |cfts: rainfed/irrigated                             |
| pft\_npp.bin                                           | float \[4 bytes\]     |                                                            |                   gC/m²                           | c(ncell, [ncft](https://github.com/PIK-LPJmL/LPJmL/wikis/Crop_functional_types)*2+9, nyears)            |cfts: rainfed/irrigated  |

all output files in plain binary (BSQ)

### Grid-based vs. PFT-based

Some PFT/CFT-specific outputs (see list below for examples) are
available as output per grid cell (grid-based) or per pft (pft-based).
The grid-based output is internally multiplied with the stand fraction
in a grid cell and will be generated if WITH\_GRIDBASED is defined in
lpjml.conf. If this line is not enabled (the default setting) the output
will be pft\_based. To convert back, multiply with stand\_frac and
cellarea.

  - pft\_harvest
  - pft\_npp
  - cft\_nir 
  - cft\_airrig
  - cft\_consump\_water\_g

### How to handle output files

a) if lpj has been run in distributed mode, use output\_bsq.ksh to join
the output parts to one file  
all following steps will be the same  
b) creating a rectangular binary image from the output  
use the program grd2bsq (call it with \[-h\] to get help)  
don’t forget to use the output grid, not input grid … ;-)  
c) see next point on how to read binary data

### Reading binary files

\- quite simple with any programming language, once you know how the
data is stored (as described under point 8b, but see below for byte
order issues)

\- most image processing programs have an option to import binary data
(but they usually need it in a rectangular grid, see point 9 b)

\- R can read binary data. We now offer the [lpjmlkit](https://github.com/PIK-LPJmL/lpjmlkit) R package to help with reading both LPJmL input and output files. If you want to use lpjmlkit consider changing the output format from `RAW` to `CLM` in `lpjml.conf`/`lpjml.js` so that the necessary metadata about number of cells, number of bands etc. are included in files.

\- ArcView / ArcGIS: they DO read binary input data, but the online help
system will not tell you … You need to specify a header with data type,
coordinates etc, there should be information on the web about the
specifications for the version you are using. It seems to cause problems
to read negative values, though.  
\- if you have problems importing binary data to the software you are
using for analysis, you might need to write a program that converts the
output data to ASCII (or use the respective function of a different
software package)

### About byte ordering / endianness

If you get strange errors (such as really unsensible values for your
output data) when reading binary data, one reason might be that the data
has been written on a different system architecture than the one you are
using for reading it, and that those systems - just bad luck - store
data internally in a different byte order. You might use the functions
in src/tools/swap.c to change the byte order if you are programming in
C, and there are many examples in other languages on the web. Those
functions should work fine for all integer data types (i.e.
short/int/long in C/C<span class="underline"></span>), and you don’t
need to think about char data, as it is one byte only. Things get more
complicated if you look at floating point data types: additionally to
byte order issues the internal representation of the number might be
different. You are on the safe side if you avoid reading binary floating
point data from a different architecture. However, most systems seem to
follow the IEEE floating point standard, so you might be lucky using the
integer byte swapping functions.

## Adding new output


In order to add new outputs, you’ll have to take care of several things.
There are in principle 4 different output types available.

  - annual outputs per pixel
  - annual outputs per PFT/CFT
  - monthly outputs per pixel
  - daily outputs per pixel for 1 single CFT

There are currently 158 different outputs defined in LPJmL, see
include/conf.h. Additional output — even if not written away during the
run, will increase the memory requirements of the model. Please consider
this, when adding new outputs. You can search the code for existing
outputs (e.g. ‘MIRRIG’ AND ‘mirrig’) and use this as a guideline. Unless
you plan to implement a new type of output, you can copy/paste existing
structures and functions.

  - Create a unique identifier in include/conf.h  
    (\!) Daily outputs need to be IN BETWEEN D\_LAI and D\_PET. Keep
    order as in include/output.h

<!-- end list -->

  - Increment NOUT in include/conf.h by the number of new outputs
    created

<!-- end list -->

  - Define units, scale, description of new output in outputvars.par

<!-- end list -->

  - Add new elements to the structure Output in include/output.h  
    (\!) Monthly outputs need to be added to the structure Output and
    also to the structure Outputmonth.  
    (\!) Daily outputs have to be added to the structure Daily\_outputs
    only, they need to be IN BETWEEN D\_LAI and D\_PET
    *<span class="undefined be will output the otherwise"></span>*  
    (\!) Daily outputs should be in the order of daily output
    identifiers in include/conf.h
    *<span class="undefined be will output the otherwise"></span>*

<!-- end list -->

  - Add output variable (including: id, name, variable(NetCDF),
    description, unit, scale) to list of files in par/outputvars.par  
    (\!) Daily outputs should be in the same order as in include/conf.h
    and include/output.h.

<!-- end list -->

  - For PFT/CFT-specific outputs: allocate memory to element in
    src/lpj/initoutput.c

<!-- end list -->

  - For PFT/CFT-specific outputs: free memory of element in
    src/lpj/freeoutput.c

<!-- end list -->

  - Initialize new output elements in corresponding init function (e.g.
    initoutput\_monthly.c)

<!-- end list -->

  - MONTHLY outputs only: Add output identifier to function that checks
    type of output (i.e. src/lpj/ismonthlyoutput.c)

<!-- end list -->

  - MONTHLY outputs only: Add new output structure element(s) to
    function that allocates memory: src/lpj/newoutputmonthly.c

<!-- end list -->

  - Add output identifier to src/lpj/outputbuffersize.c (mind the
    correct position\!)

<!-- end list -->

  - Write away output in corresponding fwriteoutput\_\* function (e.g.
    fwriteoutput\_monthly.c & fwriteoutput\_monthly2.c)  
    (\!) There are 2 functions for monthly and daily outputs, both are
    needed (one for with river routing, the other for without)

<!-- end list -->

  - Fill output structure with values wanted at the appropriate place in
    the code. Pay attention to the difference between + and += and that
    the output works for all options (e.g. with and without river
    routing) and land use types.

<!-- end list -->

  - MONTHLY outputs only: add new output to
    src/lpj/update\_outputmonthly.c and free output memory after it is
    written to file at end of year in src/lpj/freeoutputmonthly.c

<!-- end list -->

  - Finally, call new output variable in lpjml.conf in order to write it
    to file
