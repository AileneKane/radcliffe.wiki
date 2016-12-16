# How climate change and warming experiments push species from their climatic ranges
# And does it explain differences in sensitivities in observational and experimental phenology studies

## By _Yann, & Isabelle_, Ben, Christy, Lizzie

## Calculate climate distance from observational site and experimental site (with treatments)

### Get the following variables from each species' climatic range:
* Core climate: Core of climate within distribution
* Southern climate: Climate of warmest quantile

### From Duputíe et al. 2015, GCB, pg 3066 towards top:
* mean temperature of the coldest month (C)
* mean temperature of the warmest month (C)
* number of chilling days
* a drought index 
* GDD above 5
* total amount of precipitation (mm)
* amount of precipitation during the growing season (mm) 
* CV of precipitations among seasons

### What we actually want to try to get (Ben will do this)
* mean temperature of the coldest month (C)
* mean temperature of the warmest month (C)
* number of chilling days (1 Sept - 31 Dec of previous year)
* GDD above 5 from 1 Jan (calculate to 31 Dec, but pick a cutoff)
* total amount of precipitation: April-Sept (mm)
* total amount of precipitation: Oct-March (mm)

(1) Christy gets daily GLDAS data for ranges -- and all observational and experimental sites

(2) Ben makes it into our variables above using GLDAS for all gridcells in all ranges -- and experimental climate data

(3) Ailene calculates the climate in (a) the southern range (measured as the warmest quartile of cells in the range, using the 4 temp variables we have) and (b) the core climate (measured at the centroid (using the 4 temp variables we have) or ...?)

(4) Isabelle calculates the PCAs and distances (each year x site x treatment (or plot?) to climatic distance from southern climate and coreclimate)

(5) (Lizzie) Plots of how much observational data have moved (alone), each experiment alone in climate space, all species colored by functional type or some way of examinming trends among functional type and genus or family

(6) (Lizzie) GDD_critical per species per year (per treatment) ~ Climatic distance * obsORexp with SPECIES as random effect; maybe add SITE as random effect

(7) Yann or Isabelle write the paper!


### Needs
* Functional type per species (herb, shrub, conifer, evergreen, deciduous, tree, grass)
* Experimental precip data (we believe we can get this)
* Air temps for each experiment 
* Check temp from local weather station how similar it is to air temp reported from controls experimental temperature
* (EMW - done) Check how many experiment have air temps for the overlapping species list
* (EMW - done) Check what we lose by going to 1981 
* (Christy) Get PRISM daily data (1981) for each observational and experimental site (as well as the ranges)
* (EMW) Range of phenology per spp
