# Applying the Benchmark Models using Matlab

One possibility for applying the presented benchmark models is based on Matlab. On this page we describe how the models can be used in the Matlab programming environment. 

An alternative strategy based on Data2Dynamics (which also runs in Matlab) is decribed here.

Another alternative is using SBML (described here).


## Loading the models in Matlab
The following functions are providedfor loading models and data in Matlab:
* `ReadBenchmarks` can be used for loading the whole benchmark model including all data sets. This function calls all three functions briefly described in the following.
* `ReadModelFiles` only loads a model file as found in the folders 
* `ReadInfoFiles` only loads the model information as stored in 
* `ReadDataFiles` can be used to load specific data sets.


