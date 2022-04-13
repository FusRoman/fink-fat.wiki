Fink-Fat behavior can be modified thanks to a configure files. This config file can be given to fink-fat with the --config options in the cli.
We present you here a description of the configurarion files of fink-fat and how to write your own.

The configuration files of fink-fat are parse with the configparser library of python and you can find the documentation [here](https://docs.python.org/3/library/configparser.html)

The config file is divided in section and each section contains some entries. An example of config file can be found [here](https://github.com/FusRoman/fink-fat/blob/issue/64/trajectories_merger/fink_fat/data/fink_fat.conf). It is also the default config file read by fink-fat.

## Description of each sections and their corresponding entries
### TW_PARAMS
* trajectory_keep_limit: The time (in day) during a trajectories are keep for the associations process since the last update of the trajectory. After this periods, the trajectories are removed from the set of trajectories candidates.
* old_observation_keep_limit: The time (in day) during an old observations are keep in order to extend a trajectories.
* trajectory_2_points_keep_limit: The time (in day) during a trajectories of only two points are keep in the set of trajectories candidates.
This parameters is mainly for performance reasons.

### ASSOC_PARAMS
* intra_night_separation: The separation maximum limit (in arcsecond) to associates two alerts in the same nights.
* intra_night_magdiff_limit_same_fid: The difference of magnitude limit between two alerts of the same filters to be associated
* intra_night_magdiff_limit_diff_fid: The difference of magnitude limit between two alerts of different filters to be associated
* inter_night_separation: The separation maximum limit (in degree) to associates two alerts of different nights.
* inter_night_magdiff_limit_same_fid: The difference of magnitude limit between two alerts of the same filters and not in the same nights.
* inter_night_magdiff_limit_diff_fid: The difference of magnitude limit between two alerts of different filters and not in the same nights.
* maximum_angle: The maximum angle (in degree) between the two previous alerts of the trajectories and the new one we want to associates.

### ASSOC_PERF
* store_kd_tree: If set to true, store the kd-tree used for the alerts associations during the associations process.
(Should be always False)

### SOLVE_ORBIT_PARAMS
* orbfit_limit: The minimum number of points to send a trajectories candidates to the orbit fitting.
* cpu_count: The number of cpu core used for the parallel computation of OrbFit
* ram_dir: The path to the ram filesystem if was created during the installation.

### ASSOC_SYSTEM
*tracklets_with_trajectories: If set to false, deactivate the associations between the tracklets and the trajectories
*trajectories_with_new_observations: If set to false, deactivate the associations between the trajectories and the single alerts
*tracklets_with_old_observations: If set to false, deactivate the associations between the tracklets and old single alerts
*new_observations_with_old_observations: If set to false, deactivate the associations between two single alerts.

### OUTPUT
*association_output_file: Path where to store the products of fink-fat
