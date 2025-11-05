Steps to run population inference for BBH population for A# or XG

Packages needed
```
pip install gwpopulation
git clone git@github.com:koustavchandra/gwforge.git
git checkout gwforge
pip install .
```

# A. Total population analysis

## I. Create GW signals from simulated events
1. Create simulated events with [create_pop.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/create_pop.ipynb) using `GWForge`. An example config file is [bbh2.ini](https://github.com/divyajyoti09/next_gen_detect/blob/main/bbh_config_files/bbh2.ini)
> Run time ~ 5 minutes for 1 year of BBH data

> Output: `file.h5` containing all the event parameters. Used in the next step.

2. Calculate SNR for the events created above using the script [gen_WF_calc_SNR.py](https://github.com/divyajyoti09/next_gen_detect/blob/main/gen_WF_calc_SNR.py). This can be done by launching the job in the background (using `nohup`) with a shell script such as [run_gen_WF_calc_SNR_bbh_nsbh.sh](https://github.com/divyajyoti09/next_gen_detect/blob/main/run_gen_WF_calc_SNR_bbh_nsbh.sh)
> Run time ~ 3 hours for 22k events on 16 CPUs (on Hawk cluster)

> Output: `file.h5` containing optimal and matched filter SNRs in addition to all the event parameters from the input file. Used in the next step.

## II. Create posteriors for GW events
1. Run Fisher Matrix analysis (with parallelization) using `gwfish` on detected events using the notebook [gwfish_err_calc.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwfish_err_calc.ipynb)
> Run time ~ 40 minutes for 5k events on 8 cores (on local laptop with parallelization)

> Output: `fisher_matrices.npy`, `inverse_fisher_matrices.npy`, and `results.h5` containing injection parameters, anaysis parameters, covariance matrices, derivative variables, 1-sigma errors on parameters, SNRs and sky localization calculated with `gwfish`. `results.h5` is used in the next step.

2. Convert Fisher matrices into gaussian posteriors using the notebook [create_posteriors_from_gwfish.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/create_posteriors_from_gwfish.ipynb)
> Run time ~ 30 minutes for 5k events on 8 cores (on local laptop with parallelization)

> Output: `new_means.h5` file containing the new mean values (after introducing noise) around which the gaussians are drawn, `all_posteriors.h5` which contains posterior samples for all parameters, and `z_posteriors.pkl` which contain redshift posteriors and priors. The `.pkl` file will be used in `gwpopulation`.

## III. Create injections for `gwpopulation`
1. Simulate a few million events. To speed up the process, redshift and mass are interpolated and then fed into the main script. Use outputs from [create_z_distribution.py](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/sample_injection_scripts/create_z_distribution.py) and [create_mass_distribution.py](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/sample_injection_scripts/create_mass_distribution.py) to create injections using [run_create_injections.py](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/sample_injection_scripts/run_create_injections.py).
> Run time ~ 20 minutes to create 4M events (on local laptop)

> Output: `inj_part#.h5` files with each file containing 10K events. Hence 400 files for 4M injections.

2. Calculate SNR for these injections using the same script as events but with condor submit files. Eg. [Files in this folder](https://github.com/divyajyoti09/next_gen_detect/tree/main/A-sharp_z_peak_mapping/SNR_calc_condor_workflow/A-sharp) are for A# to be submitted on the igwn grid.
> Run time ~ a few hours depending on how busy the IGWN grid is.

> Output: `result_part#.h5` files corresponding to the input files.

3. Combine injection result files into one file which can be fed to `gwpopulation` using the script [combine_injection_files_for_gwpop.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/combine_injection_files_for_gwpop.ipynb)
> Run time ~ 1 minute (on local laptop)

> Output: `inj.pkl` file containing redshift points and prior probabilities for detected injections. This will be fed to `gwpopulation`.

## IV. Population inference using `gwpopulation`
Using the `z_posterior.pkl` file from step II.2. and `inj.pkl` file from step III.3., use [gwpop_analysis.py](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/gwpop_analysis.py) to perform population inference. This file can be run (using `nohup`) via a shell script eg. [run_gwpop_analysis_Asharp.sh](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/run_gwpop_analysis_Asharp.sh). The script requires GPU to run.
> Run time ~ 5 hours for 5k events on `ldas-pcdev12` GPU node of CIT cluster

> Output: `hyper_posterior.hdf5` along with other plots and files.

## V. Post-processing
1. [post_proc_checks.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/post_proc_checks_gwpop.ipynb) can be used to create corner plots with truths.
2. [plot_gwpop_results.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/plot_gwpop_results.ipynb) can be used to reconstruct the redshift distribution from the hyper-posterior.

# B. Divide the population into mass bands

## I. Create posteriors
1. Divide the main population FM errors into mass bands with [divide_gwfish_err_into_mass-bands.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/divide_gwfish_err_into_mass-bands.ipynb)
> Run time ~ A few seconds

> Output: `mass_band.h5` file with the same keys as the input files.

2. Convert Fisher matrices into gaussian posteriors using the notebook [create_posteriors_from_gwfish_mass_bands.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/create_posteriors_from_gwfish_mass_bands.ipynb)
> Run time ~ 30 minutes for 5k events on 8 cores (on local laptop with parallelization)

> Output: `new_means.h5` file containing the new mean values (after introducing noise) around which the gaussians are drawn, `all_posteriors.h5` which contains posterior samples for all parameters, and `z_posteriors_mass_band.pkl` which contains redshift posteriors and priors. The `.pkl` file will be used in `gwpopulation`.

## II. Divide injection files into mass bands for `gwpopulation`
Divide the combined injection file into mass bands with [divide_inj_files_for_gwpop_mass_bands.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/divide_inj_files_for_gwpop_mass_bands.ipynb)
> Run time ~ 1 minute (on local laptop)

> Output: `inj_mass_band.pkl` file containing redshift points and prior probabilities for detected injections. This will be fed to `gwpopulation`.

## III. Population inference using `gwpopulation`
Using the `z_posterior_mass_band.pkl` file from step I.2. and `inj_mass_band.pkl` file from step II., use [gwpop_analysis.py](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/gwpop_analysis.py) to perform population inference. This file can be run (using `nohup`) via a shell script eg. [run_gwpop_analysis_mass_bands.sh](https://github.com/divyajyoti09/next_gen_detect/blob/main/A-sharp_z_peak_mapping/gwpopulation/run_gwpop_analysis_mass_bands.sh). The script requires GPU to run.
> Run time ~ 5 hours for 5k events on `ldas-pcdev12` GPU node of CIT cluster

> Output: `hyper_posterior.hdf5` along with other plots and files.