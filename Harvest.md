# Harvest

[[_TOC_]]

## Description

Harvest is the annual carbon removed from managed land either as yields
or as residuals. Harvested carbon leaves the LPJmL carbon cycle and is
assumed to respire to the atmosphere.

## Details

Daily assimilation is [allocated](Allocation_and_phenology) to
harvestable storage organs (e.g. cereal grain) and three other pools
(roots, leafs, stems). Heat units (hsum) are accumulated daily for each
CFT until maturity is reached, i.e. when [hsum](Parameter) equals
the CFT-specific prescribed Phenologocal Heat Units
[PHU](Parameter) or if the maximum length of growing period
[hlimit](Parameter) is reached (winter crops are allowed to grow
90 days more) (see [CFT-Phenology](Allocation_and_phenology)).
Harvest occurs at maturity, the storage organs are removed and their
carbon content is assumed to respire within the same year. The carbon of
the roots is added to the belowground litter pool. The actual date is
fixed as harvest date (hdate), the harvested [CFT](Crop_functional_types) is deleted from the pftlist and stored irrigation water is
returned to the river system.

Residue management:  
At harvest, 10% of leaf and stem litter are directly assigned to above
ground litter pool. Remaining residue carbon pools can be told to be
removed (bool parameter in param.par), but by default they remain on the
field as aboveground biomass.

## Related Outputs

CFTFRAC (code variable: cftfrac): [CFT](Crop_functional_types) cell
fraction, is written to output in harvest.c  
PFT\_HARVEST (code variable: pft\_harvest.harvest): CFT-specific
harvested carbon from storage organs \[gC/m²/yr\], 16 rainfed, 16
irrigated bands  
PFT\_RHARVEST (code variable: pft\_harvest.residual): CFT-specific
harvested residual carbon \[gC/m²/yr\]

HARVEST (code variable: flux\_harvest): total harvested carbon
\[gC/m²/yr\], including storage organs, harvested residuals,
residuals\_burnt and residuals\_burntinfield  
RHARVEST\_BURNT (code variable: flux\_rharvest\_burnt): residuals burnt
carbon \[gC/m²/yr\]  
RHARVEST\_BURNT\_IN\_FIELD (code variable:
flux\_rharvest\_burnt\_in\_field): residuals field burnt
carbon\[gC/m²/yr\]

## Technical Note

Residue Management:  
RESIDUES\_FIRE is a bool macro defined in crop.h, \# TO DO \# should be
extracted from the code and redirected to lpjml.conf or param.par if
this is actually still in use by anyone.  
If RESIDUALS\_FIRE is FALSE (current default), residuals\_burnt and
residuals\_burntinfield are set to 0. Otherwise, a fraction (code
comment: “Yevich’s data”) of leaf and stem carbon pool is assigned.

## Code Snippet

src/crop/harvest\_crop.c:

```ruby
    void harvest_crop(Output *output,        /* Output data */
                      Stand *stand,          /* pointer to crop stand */
                      Pft *pft,              /* PFT variables */
                      int npft,              /* number of natural PFTs */
                      int ncft,              /* number of crop PFTs */
                      Bool pft_output_scaled /* pft-specific output scaled with
                                                stand->frac (TRUE/FALSE) */
                     )
    {
      Pftcroppar *croppar;
      Harvest harvest;
      Pftcrop *crop;
      Irrigation *data;
      Real fuelratio,bifratio,factor;
      data=stand->data;
      crop=pft->data;
      stand->soil.litter.ag[pft->litter].trait.leaf+=(crop->ind.leaf+crop->ind.pool)*RESIDUES_IN_SOIL;
      if(!RESIDUES_FIRE)
      {
        harvest.residuals_burnt=harvest.residuals_burntinfield=0;
        factor=(1-RESIDUES_IN_SOIL);
      }
      else
      {
        fuelratio=stand->cell->ml.manage.regpar->fuelratio; /* burn outside of field */
        bifratio=stand->cell->ml.manage.regpar->bifratio; /* burn in field */
        if(bifratio+fuelratio>(1-RESIDUES_IN_SOIL))
        {
          bifratio*=(1-RESIDUES_IN_SOIL);
          fuelratio*=(1-RESIDUES_IN_SOIL);
        }
        factor=1-RESIDUES_IN_SOIL-fuelratio-bifratio;
        harvest.residuals_burnt=(crop->ind.leaf+crop->ind.pool)*fuelratio;
        harvest.residuals_burntinfield=(crop->ind.leaf+crop->ind.pool)*bifratio;
      }
      if(param.remove_residuals)
        harvest.residual=(crop->ind.leaf+crop->ind.pool)*factor;
      else
      {
        stand->soil.litter.ag[pft->litter].trait.leaf+=(crop->ind.leaf+crop->ind.pool)*factor;
        harvest.residual=0;
      }
      harvest.harvest=crop->ind.so;
      stand->soil.litter.bg[pft->litter]+=crop->ind.root;
      if(pft_output_scaled)
      {
        output->pft_harvest[pft->par->id-npft+data->irrigation*(ncft+NGRASS+NBIOMASSTYPE)].harvest+=harvest.harvest*stand->frac;
        output->pft_harvest[pft->par->id-npft+data->irrigation*(ncft+NGRASS+NBIOMASSTYPE)].residual+=(harvest.residual+harvest.residuals_burnt+harvest.residuals_burntinfield)*stand->frac;
      }
      else
      {
        output->pft_harvest[pft->par->id-npft+data->irrigation*(ncft+NGRASS+NBIOMASSTYPE)].harvest+=harvest.harvest;
        output->pft_harvest[pft->par->id-npft+data->irrigation*(ncft+NGRASS+NBIOMASSTYPE)].residual+=(harvest.residual+harvest.residuals_burnt+harvest.residuals_burntinfield);
      }
      /* harvested area */
    
      output->cftfrac[pft->par->id-npft+data->irrigation*(ncft+NGRASS+NBIOMASSTYPE)]+=stand->frac;
    
      output->flux_harvest+=(harvest.harvest+harvest.residual+harvest.residuals_burnt+harvest.residuals_burntinfield)*stand->frac;
      output->flux_rharvest_burnt+=harvest.residuals_burnt*stand->frac;
      output->flux_rharvest_burnt_in_field+=harvest.residuals_burntinfield*stand->frac;
      croppar=pft->par->data;
      if(data->irrigation)
        stand->cell->ml.cropdates[pft->par->id-npft].fallow_irrig=croppar->fallow_days;
      else
        stand->cell->ml.cropdates[pft->par->id-npft].fallow=croppar->fallow_days;
    } /* of 'harvest_crop' */
    
```

## Developers

Werner von Bloh, Sibyll Schaphoff

## See Also

[allocation and phenology](allocation_and_phenology), [residue management](residue_management), [carbon
pools](carbon_pools), [bioenergy](bioenergy), [harvest index](harvest_index)
