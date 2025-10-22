Four levels of support have been defined for the Land DA. The four testing level definitions are:

* Level 1 (Preconfigured): Libraries built and available in a central location, code builds, full testing of model
* Level 2 (Configurable): Libraries and code builds (but no central location for the libraries), full testing of model
* Level 3 (Limited test platforms): Libraries and code builds, limited testing of the model
* Level 4 (Build only platforms): Libraries and code build, no tests with running the model							

Generally, Level 1 & 2 systems are restricted to those with access through NOAA and its affiliates. These systems are named (e.g., Hera, Orion, Ursa). Level 3 & 4 systems include certain personal computers or non-NOAA-affiliated HPC systems.

## Support Level 1:  Pre-Configured Platforms

Pre-configured platforms are platforms where all of the required software libraries for building community releases of UFS models and applications are available in a central place via spack-stack. Applications and models are expected to build and run out of the box. Users must have access to these systems in order to use them.


Platform | Compiler / Compiler suite | MPI | spack-stack Installation | jedi-bundle Installation
-- | -- | -- | -- | --
Hera | intel/2021.5.0 | impi/2021.5.1 | /scratch1/NCEPDEV/nems/role.epic/spack-stack/spack-stack-1.6.0/envs/fms-2024.01/install/modulefiles/Core | /scratch2/NAGAPE/epic/UFS_Land-DA_v2.1/jedi_bundle_sync
Ursa | Intel OneAPI 2024.2.1 | impi/2021.13 | /contrib/spack-stack/spack-stack-1.9.2/envs/ue-oneapi-2024.2.1/install/modulefiles/Core | /scratch3/NAGAPE/epic/UFS_Land-DA_v2.1/jedi_bundle_ursa
Orion | intel/2021.9.0 | impi/2021.9.0 | /work/noaa/epic/role-epic/spack-stack/orion/spack-stack-1.6.0/envs/fms-2024.01/install/modulefiles/Core | /work/noaa/epic/UFS_Land-DA_v2.1/jedi_bundle_orion
Hercules | intel/2021.9.0 | impi/2021.9.0 | /work/noaa/epic/role-epic/spack-stack/hercules/spack-stack-1.6.0/envs/fms-2024.01/install/modulefiles/Core | /work/noaa/epic/UFS_Land-DA_v2.1/jedi_bundle_hercules
Gaea-C6 | intel/2023.2.0 | mpich/8.1.30 | /ncrc/proj/epic/spack-stack/c6/spack-stack-1.6.0/envs/fms-2024.01/install/modulefiles/Core | /gpfs/f6/bil-fire8/world-shared/UFS_Land-DA_v2.1/jedi_bundle_sync
Container | intel-oneapi-compilers/2021.10.0 | intel-oneapi-mpi/2021.9.0 | /opt/spack-stack/spack-stack-1.6.0/envs/unified-env/install/modulefiles/Core (inside the container) | /opt/jedi-bundle (inside the container)

\* Requires NOAA CAC or username/password access 

## Support Levels 2-4

On non-Level 1 platforms, the Land DA System can be [run within a container](https://land-da-workflow.readthedocs.io/en/develop/BuildingRunningTesting/Container.html#container) that includes the prerequisite software; otherwise, the required libraries will need to be installed as part of the Land DA build process. Once these prerequisite libraries are installed, Land DA should build and run successfully. However, users may need to perform additional troubleshooting on Level 3 or 4 systems since little or no pre-release testing has been conducted on these systems. Currently, the Land DA System is not supported on Level 2-4 systems except via a container.

