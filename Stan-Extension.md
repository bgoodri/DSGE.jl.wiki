## Introduction

This wiki page is for organizing ideas about how to facilitate estimating DSGE models using Stan from Julia.
Assume that [DSGE.jl](https://github.com/FRBNY-DSGE/DSGE.jl) and [Stan.jl](https://github.com/goedman/Stan.jl) are installed from Julia. In Julia, we have a (possibly enhanced) instance of a DSGE model called `m`.

## Encoding

Julia and DSGE.jl support UTF whereas Stan only supports ASCII. This seems outdated but Stan has to work with a bunch of non-Julia interfaces and ASCII is the least common denominator. So, UTF names of things in `m` have to be mapped to ASCII names in Stan. This Julia function that demangles the LaTeX name is a start

```{Julia}
f(symbol) = replace(symbol.tex_label, Regex("[\\\\|{|}|^]"), "")
julia> f(m.parameters[54])
"sigma_mu_e"
```
although @bob-carpenter said he knew a better way.

## Observable Data 
  
The `stan` function needs a Dict of data. Also, what DSGE.jl calls "fixed parameters", Stan would call "data", with data being anything you condition on in Bayes theorem. So, conceptually in Julia we would need to create a Dict that contains

1. "count => `m.data_series.count`"
1. "T => `XXX` where `XXX` is the number of time periods in the transformed data
1. "observables => `YYY` where `YYY` is the result of looping through `m.observables` by integer, transforming each observable variable, and concatenating them together.
1. "n_states => `length(m.steady_state)`"
1. "fixed_params => `ZZZ`" where `ZZZ` is the result of loop through `m.parameters` by integer and if `m.parameters[i].fixed` is `true`, grabbing `m.parameters[i].value`
1. Append any fixed hyperparameters to the Dict. For example, if some unknown parameter, `foo`, has a standard normal prior, we need to write "foo_mean => 0" and "foo_sd => 1". Also, we need a better naming convention for hyperparameters.

## Writing a Stan Program

There should probably be a Julia function in the DSGE namespace called something like `writeStanSkeleton` that inputs `m` and writes as much of the corresponding Stan program as possible to a file called "`m.spec`.stan". At this time, it seems difficult to write a complete Stan program from the information in `m`, so "`m.spec`.stan" would have to be edited by hand afterward. Ultimately, complete Stan programs could be included in the GitHub repository.

A Stan program consists of several blocks. The `writeStanSkeleton(m)` call would write the following to "`m.spec`.stan"

* `functions{...}`: This is for user-defined functions to be called later in the Stan program. It is not yet clear what all would need to be included here but, for example, things like log-PDFs that have different parameterizations in DSGE.jl than in Stan. Also, if numerical solving will be needed to find the steady state or something we will need a user-defined function like `findSteadyState`.
* `data{...}`: For each named element of the Dict that contains the data, there should be a declaration in the `data` block of "`m.spec`.stan". It would start with
```{Stan}
data {
  int<lower=1> count; // number of observed variables
  int<lower=1> T; // number of time points
  vector[T] observables[count]; // observed variables
  int<lower=1> n_states; // number of (augmented) states
  int<lower=0> n_fixed; // number of fixed parameters
  vector[n_fixed] fixed_params; // fixed parameters
  ...
}
```
and would need to include declarations for any fixed parameters and hyperparameters.
* `transformed data{...}`: At this time, it is not clear whether we need a `transformed data` block.
* `parameters {...}`: Here we need to loop through `m.parameters` by integer and if `m.parameters[i].fixed` is `false`, write the corresponding declaration with bounds. Each line would be written as the concatenation of

    * real<lower=
    * `m.parameters[i].valuebounds[1]` which can be `negative_infinity()` in Stan
    * ,upper=
    * `m.parameters[i].valuebounds[2]` which can be `positive_infinity()` in Stan
    * > 
    * `f(m.parameters[i].key)`
    * ; //
    * `m.parameters[i].description` which can be in UTF since it is merely a comment

It would come out looking like
```{Stan}
parameters {
  real<lower=1.0e-7,upper=100> sigma_sigma_omega; // "σ_σ_ω: The standard deviation of entrepreneurs' capital productivity follows an exogenous process with standard deviation σ_σ_ω."
  ...
}
```

* `transformed parameters {...}`: Here we need to declare and define a vector called `steady_state` that contains the (augmented) steady state. This seems difficult to do in an automated fashion from within Julia because we do not have a text-based representation of the functions that characterize the steady state. And in complicated models, it has to be done numerically. So, this part is probably going to have rely on something in the `functions` block that has to be hand-written. But it could ultimately look like:
```{Stan}
transformed parameters {
  vector[n_states] steady_state;
  steady_state = findSteadyState(_param, fixed_params);
}
```
* `model {...}`: Here we need to evaluate the log-likelihood of the observables and the log-priors. In Julia and Matlab, you can have helper functions that return multiple outputs. In Stan, you can't (unless the outputs are all of the same type and size). So, we really need to add a function to the Stan library that we can call like `ll_KF_gensys` that would input whatever is needed and output the log-likelihood, internalizing the gensys step and the Kalman filtering. Finally, we would have to loop through `m.parameters` by integer and if `m.parameters[i].fixed` is `false`, write the corresponding prior to "`m_spec`.stan".
* `generated quantities {...}`: At this point, it is not clear whether we will need to utilize a `generated quantities` block. Forecasts, impulse-response functions, etc. can all be done in Julia after draws from the posterior distribution are obtained, but they could also be implemented in a `generated quantities` block.

## Settings

Stan has different settings than Random Walk Metropolis Hastings, so we need some way of initializing `m.settings` to the defaults for Stan so that they can be passed to the `stan` function.