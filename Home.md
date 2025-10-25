Welcome to the next_gen_detect wiki!

Steps to run population inference for BBH population for A# or XG

## I. Create GW signals from simulated events
1. Create simulated events with [create_pop.ipynb](https://github.com/divyajyoti09/next_gen_detect/blob/main/create_pop.ipynb) using `GWForge`. An example config file is [bbh2.ini](https://github.com/divyajyoti09/next_gen_detect/blob/main/bbh_config_files/bbh2.ini)
> Run time ~ 5 minutes for 1 year of BBH data
2. Calculate SNR for the events created above using the script [gen_WF_calc_SNR.py](https://github.com/divyajyoti09/next_gen_detect/blob/main/gen_WF_calc_SNR.py). This can be done by launching the job in the background (using `nohup`) with a shell script such as [run_gen_WF_calc_SNR_bbh_nsbh.sh](https://github.com/divyajyoti09/next_gen_detect/blob/main/run_gen_WF_calc_SNR_bbh_nsbh.sh)
> Run time ~ 3 hours for 22k events on 16 CPUs (on Hawk cluster)

## II. 