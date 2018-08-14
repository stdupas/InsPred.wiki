# Introduction 
InsPred is an S4 R library for bayesian inference of insect environmental response models from species occurence and environmental historical grids. The user informs on data historical environmental layers and occurence, and parameters priors related to environmental niche, and dispersion parameters across age class transitions and reproduction. 

Use main.R as an example 

##  EcoDay 
A class containing arrays of adundance values across 3 dimensions, the demes, the dates, and the age classes. It includes methods to estimate reproduction, development rate, survival and migration across dates from model and EnvTimeSeries. All these method use the generic method myOperation that allow to build non linear functions.
## EnvTimeSeries 
A class containing a list of EnvTimeSerie for each variable of the model
## EnvTimeSerie
A class containing time series of environmental data grids
## model 
A class containing model parameters