###Question: Do warming and soil moisture interact to affect phenology?
To do (here):
1) Compare soil moisture by temperature treatment- start with Christy's code 
lmer(soil moisture~temptreatment + (1|site))

2) Look at effect of temperature treatment on GDDcrit with and without Precip added
lmer(GDDcrit~temptreament*preciptreatment + (1|site/spp))

3) Plot GDDcrit~soil mositure
Plot GDDcrit~soil moisture and temperature
Use GDDcrit values for soil and temperature

To do (after):
1) Eventually we'd like to use GDDcrit based only on air or surface temperature
2) Put canopy temperatures from BACE
3) Gather local climate station data- contact authors to ask (Ailene will ask Sherry, Duke), Jeff will upload Jasper data from climate station, he may also have better data for soil moisture
4) Use gap-filled data 
5) In supplement, compare local climate station data withe BEST data to get a sense of if they are comparable

##Possible analyses to do:
1) Plot time series of seasonal differences in soil moisture, soil temp, air temp .
2) For sites with measurments at multiple soil depths, look at treatment effects at all depths of soil
3) Standardize across sites to get a measure for canopy temperature for all sites
Jeff will talk to Isabelle and Anne Maria about air temperature data for their sites (Montpelier and RMBL).
4) Look at GDDcrit and CDcrit for phenological events