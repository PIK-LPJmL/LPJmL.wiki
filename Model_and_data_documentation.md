[[_TOC_]]

LPJmL4 requires a number of technical steps before you can get started. An overview is provided on this page. Since the model simulates a substantial amount of processes, the aim of this wiki is to provide a decent model description. Please help to update and improve it regularly and be part of the LPJmL community -many thanks!

## Technical documentation   
The [LPJmL technical documentation](LPJmL_technical_documentation) lists quite a number of [HowTo](HowTo) find   

a) the best programming software for you:    
* [Compilation-on-Windows](Compilation-on-Windows)
* [Configuration files](Configuration_files)
* [Configure Eclipse](Configure_Eclipse)
* [Configure visual studio 2010](Configure_visual_studio_2010)
* [Configure visual studio 2015](Configure_visual_studio_2015)   

b) How-To run the model   
* [Debugging](Debugging)
* [Doxygen](Doxygen)
* [Linux-Terminal-Commands](Linux-Terminal-Commands)
* [Lpjcheck](Lpjcheck)
* [Lpjsubmit](Lpjsubmit)
* [Running LPJmL locally](Running_LPJmL_locally)   

If you start larger model developments this is how you [Create new branch](Create_new_branch) or  [Merge SVN branches](Merge_branches).

## Model evaluation and data I/O   
Model quality, i.e. [Benchmarking](Benchmarking), is maintained via these scripts
* [LandMark](LandMark)
* [PIKTools](PIKTools)
  * [LPJmLBenchmark](LPJmLBenchmark)
* [Script lpj benchmark](Script_lpj_benchmark)   

See also out list of [Validation data](Validation_data) used. 

The following list describes existing [Input](Input) data or how new ones can be created. Note that none of these are included in the LPJmL code release and they are not accessible outside of the PIK infrastructure. The LandInG toolbox (https://github.com/PIK-LPJmL/LandInG) can be used to generate all basic inputs required to run LPJmL except for climate inputs.
   
* [Adding new input files](Adding_new_input_files)
* [Bias-corrected monthly CMIP3 data](Bias-corrected_monthly_CMIP3_data)
* [Bias-corrected monthly CMIP5 data](Bias-corrected_monthly_CMIP5_data)
* [Compilation of land use datasets](Compilation_of_land_use_datasets)
* [Country-specific input files](Country-specific_input_files)
* [Country code](Country_code)
* [CRU](CRU)
* [Grid cell mapping](Grid_cell_mapping)
* [HAPPI Input Data Conversion](HAPPI_Input_Data_Conversion)

The following LPJmL variables can be written into the [Output](Output).

## Model Documentation   
This is an alphabetical list of pattern and processes in LPJmL4 for its [Model documentation](Model_documentation).   
 
* [Allocation and phenology](Allocation_and_phenology)
   * [Phenology](Phenology)
  * [Bioenergy](Bioenergy)
* [Carbon pools](Carbon_pools)
* [Crop functional types](Crop_functional_types)
* [Grid cells](Grid_cells)
* [LAI](LAI)
* [Land-use change](Land-use_change)
  * [Reclaim land](Reclaim_land)
* [Nitrogen dynamics](Nitrogen_dynamics)
  * [N2O emission from nitrification](N2O_emission_from_nitrification)
  * [N Input](N_Input)
  * [N output](N_output)
  * [N leaching](N_leaching)
  * [N volatilization](N_volatilization)
  * [N Transformation](N_Transformation)
     * [Denitrification](Denitrification)
     * [Immobilization](Immobilization)
     * [Mineralization](Mineralization)
     * [Nitrification](Nitrification)
  * [N Fire](N_Fire)
  * [N stress](N_stress)
  * [N allocation](N_allocation)
  * [N demand](N_demand)
  * [N uptake](N_uptake)
* [Parameter](Parameter)
* [Permafrost](Permafrost)
* [Petpar](Petpar)
* [Photosynthesis](Photosynthesis)
  * [AlphaA](AlphaA)
  * [CO2 fertilization effect](CO2_fertilization_effect)
  * [Light limited](Light_limited)
  * [Rubisco-limited](Rubisco-limited)
* [Plant functional types](Plant_functional_types)
* [Production management](Production_management)
   * [Harvest](Harvest)
   * [Harvest index](Harvest_index)
   * [Intensity](Intensity)
   * [Intercrops](Intercrops)
   * [Irrigation](Irrigation)
   * [Land-use patterns](Land-use_patterns)
   * [Maps](Maps)
   * [Multiple cropping](Multiple_cropping)
   * [Pastures and meadows](Pastures_and_meadows)
     * [Grazing](Grazing)
   * [Residue management](Residue_management)
   * [Setaside](Setaside)
   * [Sowing_dates](Sowing dates)
   * [Varieties](Varieties)
* [Soil](Soil)
   * [Heterotrophic respiration](Heterotrophic_respiration)
* [Vegetation dynamics](Vegetation_dynamics)
   * [Establishment](Establishment)
   * [Fire](Fire)
   * [Light competition](Light competition)
   * [Mortality](Mortality)
   * [Spitfire](Spitfire)
     * [Spitfire on managed grassland](Spitfire_on_managed_grassland)
   * [Turnover](Turnover)
* [Water dynamics](Water_dynamics)
   * [Cell water balance](Cell_water_balance)
   * [Dams and reservoirs](Dams_and_reservoirs)
   * [Evapotranspiration](Evapotranspiration)
   * [Global water balance](Global_water_balance)
   * [River routing](River_routing)
   * [Soil water routine](The_soil_water_routine)
   * [Water-vegetation interactions](Water-vegetation_interactions)
* [Weather generator](Weather_generator)



