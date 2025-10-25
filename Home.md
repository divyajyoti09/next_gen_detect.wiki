Welcome to the next_gen_detect wiki!

Steps to run population inference for BBH population for A# or XG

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