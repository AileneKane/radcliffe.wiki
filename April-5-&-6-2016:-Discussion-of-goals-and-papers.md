## Concept paper on what the last generation of experiments could tell us about how to do the next generation (everyone is an author)
* See below on regression designs (and interactions with other factors?) 
* See below on interactions between factors
* See below about background temperature 

### How climate varies in experiments
* Following on that, try to get projections for a couple sites across a few variables: thinking both about means and variability
* Following on that, how much and how has climate changed in observational data where your experiment is
* But remember that we don't necessarily need all experiments to replicate current or future trends, some test thresholds etc.
* Do analyses with shams
* (Dew)
* Analyses of categorical warming versus spring warming values, versus minT versus maxT

### Things everyone should report about their experiments
* Timing of warming treatment applied (e.g., summer application impacts fall events more): exact date it started and how it ran throughout seasons/years
* Day/night variation (across seasons)
* Try to collect climate data at least 2X day, ideally hourly
* Report source populations (in situ, if planted then where collected, germinated where etc.) 
* Manipulations of plots
* Shams (yes, no?)

### Easy things everyone should try to do with/in experiments
* Measure before and after experiments
* Have shams (effects of perching birds, snowfall etc., intercepted light) and ambient controls, compare them before not having them!

### Say somewhere:
* Community standards for climate and phenology (Chuine et al. 2017): How to measure both (climate models forecast air temperature ...)
* Should mention: Monitoring of temperature that is more useful _across_ designs and that is closest to what plants experience

### Other
* Useful designs that are not crazy expensive
* Useful in design vs. useful in data collection
* Regression designs for nonlinearity

### Phenology-specific
* Try to get data on early stages -- which are more informed by climate drivers
* Be sure to pick best phenological stage for what you are interested in, be expansive -- budset etc.
* What temperatures to measure for phenology (bud temperature, air etc.) 
* Phenology as sentinel of how well we manipulate and measure climate in experiments
* Phenology can be observed across scales
* Impacts of different methods on different physiologies (for different species) and how some things may impact chilling versus avoiding frost but not max temp
* Know your system -- have data on what drives phenology over time and space (hopefully first) 

# (Why do experiments and observational findings disagree: THREE ideas)
* Comparing GDD and Chill Days (CD) between observations and experiments
* Something broad enough that doesn't include the reason for the discrepancy

## PAPERS WE WILL WRITE
(1) Background climate: Yann*, Isabelle, Lizzie, Christy
* Background temperature, including at least a discussion (or maybe analyses) of species ranges and why they matter
* To do: Adding climate from species ranges and using gap filled experimental climate
*

(2) Interactions & isolating factors: Jeff, Christy, Lizzie, Ailene* (1) , Miriam
* Differences in soil moisture between experimental treatments (and maybe observations)
* GDD and CD across moisture bins/treatments
* Interactions between factors and troubles in isolating factors
* comparing soil, air, surface temperatures and estimates of GDDs- are they comparable? use bace, force to compare


(3) Nonstationarity: Duration of experiment, lags: Aaron, Anne Marie*, Ben, (Ailene)
* What we need: GDDcrit for each species, each site, plot- someone needs to calculate this this for observations and experiments. We should all use the same values.(This will be our measure of temperature sensitivity; as GDD goes up, temperature sensitivity goes down.)
* Anne Marie & Aaron are focusing on RMBL obs vs experimental data
* Use simulated data to ask how much data we would need to see lag effects in phenology data

Some useful Rpackages for simulating climate data using weather station data (manuals, docs, etc. in \Simulations and null models:
* RMAWGEN 
* RClimMAWGEN
* See code snippets at https://github.com/ecor/RMAWGENCodeCorner
* FedData to easily access US fed data

For the first pass, we should focus on the Gothic site- best apples to apples comparison.
* Main question: does temperature sensitivity change over duration of warming?
* Hypothesis1 (experimental):Temp sens. increases with the duration of experimental warming (see figure).
* Hypothesis2 (observational):The number of years you need to see a smooth relationship between time and Ts is longer than the duration of contemporary warming experiments.
* Predictions- see figures

Other notes: 
* Use nonparametric statistical tests for moving window method
* We are limited to the longer-term studies to address these questions: Gothic, maybe BACE (if we can get herbaceous flowering data from Jeff)
* Ideas about lag effects and duration effects are very related.
* Lag effects (see notes from yesterday: lagged climate versus lagged phenology) 
* We did not address:
* Extreme years in observations: GDDs, nonlinearities, seasonalities (Harvard, UWM, Gothic, Konza)
* 'Extreme years' in experiments (and just GDD across experiments)
* Intraspecific variation 

(4) Synthesis paper: How does warming experiments actually affect microclimate? EVERYONE! (Ailene*, Christy*, Lizzie, Yann, Isabelle, Ben, Aaron, Anne Marie, Jeff, Miriam)
* daily/seasonal min and max across treatments
* variability, covariance across treatments
* compare accumlation of gdd and chilling days, by treatment & data type (soil vs air vs surface)
* Put in context of phenology, through growing degree days (phenology as a case study)


(5) Extreme years: Ben*, Anne Marie, Aaron
* Synchronicity in climate and phenology in extreme years in observational studies
* Focusing on gothic, harvard, konza, UWM
* try to add in experimental data? 

