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
Orion | intel/2021.9.0 | impi/2021.9.0 | /work/noaa/epic/role-epic/spack-stack/orion/spack-stack-1.6.0/envs/fms-2024.01/install/modulefiles/Core | /work/noaa/epic/UFS_Land-DA_v2.1/jedi_bundle_orion
Hercules | intel/2021.9.0 | impi/2021.9.0 | /work/noaa/epic/role-epic/spack-stack/hercules/spack-stack-1.6.0/envs/fms-2024.01/install/modulefiles/Core | /work/noaa/epic/UFS_Land-DA_v2.1/jedi_bundle_hercules
Gaea-C6 | intel/2023.2.0 | mpich/8.1.29 | /ncrc/proj/epic/spack-stack/c6/spack-stack-1.6.0/envs/fms-2024.01/install/modulefiles/Core | /gpfs/f6/bil-fire8/world-shared/UFS_Land-DA_v2.1/jedi_bundle_sync
Container | intel-oneapi-compilers/2021.10.0 | intel-oneapi-mpi/2021.9.0 | /opt/spack-stack/spack-stack-1.6.0/envs/unified-env/install/modulefiles/Core (inside the container) | /opt/jedi-bundle (inside the container)

</body></html><!--EndFragment-->
</body>
</html>

\* Requires NOAA CAC or username/password access

Please note that although Jet modulefiles are still present, Jet is no longer supported by EPIC. 

## Support Level 2:  Configurable Platforms

Configurable platforms are platforms where HPC-Stack or spack-stack are not available in a centralized location but are expected to install successfully. Applications and models are expected to build and run once the required software stack is built. Users must have access to these systems in order to use them.  

| Platform            | Compilers used          | System Documentation                                                |
|---------------------|-------------------------|---------------------------------------------------------------------|
|           |             |                        |

## Support Level 3:  Limited Test Platforms

On limited-test platforms, the required libraries and the model are built, but only limited testing has been done with running the model.
 
| Platform                          | Compilers used                      | MPI |
|-----------------------------------|-------------------------------------|-----|
|                                   |                                     |     |



## Support Level 4:  Build Only Platforms

On build-only platforms, the required libraries and model are built, but there has been no further testing.
| Platform                  | Compilers used                        |
|---------------------------|---------------------------------------|
|                           |                                       |
