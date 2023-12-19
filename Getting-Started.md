## Levels of Support

Before running the Land DA System, users should determine which of the four [levels of support](https://land-da-workflow.readthedocs.io/en/develop/BackgroundInfo/TechnicalOverview.html#supported-systems-for-running-land-da) is applicable to their system. Generally, Level 1 & 2 systems are restricted to those with access through NOAA and its affiliates. These systems are named (e.g., Hera, Orion, Cheyenne). However, most users can take advantage of containers to operate Land DA on any system. 

## Get Data

Users will also need data to run an experiment. Sample data for the most recent release is publicly available via the [Land DA data bucket](https://noaa-ufs-land-da-pds.s3.amazonaws.com/index.html#current_land_da_release_data/). Data is also prestaged on Level 1 systems (Hera and Orion) at the following locations: 

| Platform | Data Location |
| :---    | :--- |
| Hera | /scratch1/NCEPDEV/nems/role.epic/landda/inputs |
| Orion | /work/noaa/epic/role-epic/landda/inputs |

## Quick Steps for Building and Running Land DA

1. Create a directory for Land DA System experiments: 

    ```
    mkdir /path/to/landda
    cd /path/to/landda
    export LANDDAROOT=`pwd`
    ```
2. Link to the Land DA data on your system:

   ```
   ln -s  /path/to/landda/inputs .
   ```
3. Build and Run the Land DA System: (a) On Level 1 Systems or (b) Using a Singularity container

   1. On Level 1 Systems (Hera & Orion)

      Users on Level 1 systems can clone the code from the `land-da_workflow` repository and navigate to the directory containing the code: 

      ```
      git clone -b release/public-v1.1.0 --recursive https://github.com/ufs-community/land-DA_workflow.git
      cd $LANDDAROOT/land-DA_workflow
      ```

      Then, load the modulefiles: 

      ```
      % module use modulefiles
      % module load landda_<platform>.intel 
      ```

      where `<platform>` is `hera` or `orion`.

      Then, build the Land DA System:

      ```
      % mkdir build
      % cd build
      % ecbuild ..
      % make -j 8
      % cd ..
      ```

      Before submitting a job, users may need to check that the account/partition is correct in `submit_cycle.sh` and comment out line 5 in `settings_DA_cycle_gdas`.
      Then, run the experiment: 

      ```
      % ./do_submit_cycle.sh settings_DA_cycle_gdas
      ```

   2. Using a Singularity Container

      Users who do not have access to Hera or Orion can run the Land DA workflow in a container. On most NOAA RDHPCS systems, a container 
      named `ubuntu20.04-intel-ue-landda-v1.1.0.img` has already been built, and users may access the container at the following locations:

      | Machine | File Location |
      | :---    | :--- |
      | Hera | /scratch1/NCEPDEV/nems/role.epic/containers |
      | Orion | /work/noaa/epic/role-epic/contrib/containers |
      | Derecho | /glade/scratch/epicufsrt/containers |
      | Jet | /mnt/lfs4/HFIP/hfv3gfs/role.epic/containers |

      On other systems, users can download the container for the most recent release from the [Land DA data bucket](https://noaa-ufs-land-da-pds.s3.amazonaws.com/index.html#current_land_da_release_data/). The container for the v1.1.0 release is called `ubuntu20.04-intel-ue-landda-v1.1.0.img`. 

      Then, save the location of the container to an environment variable: 

      ```
      export img=/path/to/ubuntu20.04-intel-ue-landda-v1.1.0.img
      ```

      Note: This step will need to be repeated for each login session. 

      Then, load the modules and extract `land-DA_workflow` from the container: 

      ```
      % module load intel/2022.1.2 impi/2022.1.2
      % singularity exec -H $PWD $img cp -r /opt/land-DA_workflow .
      ```

      Navigate into the `land-DA_workflow` directory, alter the settings file, and run the experiment: 

      ```
      % cd land-DA_workflow/
      % sed -i 's|hera.internal|<platform>.sing|g' settings_DA_cycle_gdas
      % export USE_SINGULARITY=yes
      % source do_submit_test.sh
      ```

      where `<platform>` is replaced in the `sed` command with the platform (e.g., `gcp`, `aws`, `azure`, `jet`)
      Note that before submitting a job, users may need to navigate back to `land-DA_workflow` and check that the account/partition is correct in `submit_cycle.sh`. For Hera, Orion, and Jet, users only need to check that the `BASELINE` option is correct in `settings_DA_cycle_gdas`. The correct baselines for Hera/Orion/Jet are `hera.sing`, `orion.sing`, and 'jet.sing', respectively. 

