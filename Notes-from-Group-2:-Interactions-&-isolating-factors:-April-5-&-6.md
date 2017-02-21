###Question: Do warming and soil moisture interact to affect phenology?
To do (here at Radcliffe):

* Compare soil moisture by temperature treatment- start with Christy's code- Miriam
lmer(soil moisture~temptreatment + (1|site))

* Look at effect of temperature treatment on GDDcrit with and without Precip added- Ailene
lmer(GDDcrit~temptreament*preciptreatment + (1|site/spp))

* Plot GDDcrit~soil moisture and temperature- Ailene

To do (after we leave):
* Get air or surface temperature for as many sites as possible (eventually we'd like to use GDDcrit based only on air or surface temperature)- Christy
* Add canopy temperatures and estimates from BACE- Ailene - DONE!!!
* Gather local climate station data- contact authors to ask (Ailene will ask Sherry, Duke), Jeff will upload Jasper data from climate station, he may also have better data for soil moisture- DONE!!
* Compile gap-filled climate data- Christy- DONE! MIGHT NEED TO BE REDONE NOW THAT EXPCLIM.CSV FILE HAS BEEN UPDATED/FIXED.
* In supplement, compare local climate station data withe BEST data to get a sense of if they are comparable- Ailene
* Analyze soil moisture differences across Treatments: Miriam - DONE, but should probably be updated now that explclim has changed
* Analyze GDDcrit differences across treatments (including comparing same spp across sites): Ailene

##Possible analyses to do:
* Plot time series of seasonal differences in soil moisture, soil temp, air temp .
* For sites with measurements at multiple soil depths, look at treatment effects at all depths of soil
* Standardize across sites to get a measure for canopy temperature for all sites
Jeff will talk to Isabelle and Anne Marie about air temperature data for their sites (Montpelier and RMBL).
* Look at GDDcrit and CDcrit for phenological events