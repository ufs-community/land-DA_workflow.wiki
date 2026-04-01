## Levels of Support

Before running the Land DA System, users should determine which of the four [levels of support](https://land-da-workflow.readthedocs.io/en/release-public-v3.0.0/BackgroundInfo/TechnicalOverview.html#supported-systems-for-running-land-da) is applicable to their system. Generally, Level 1 & 2 systems are restricted to those with access through NOAA and its affiliates. These systems are named (e.g., Ursa, Hercules). However, most users can take advantage of containers to operate Land DA on any system. 

## Get Data

Users will need data to run an experiment. Sample data for the most recent (v3.0.0) release is publicly available via the [Land DA data bucket](https://registry.opendata.aws/noaa-ufs-land-da/). Data is also prestaged on Level 1 systems (Ursa, Gaea-C6, Orion, and Hercules) at the following locations: 

| Platform | Data Location |
| :---    | :--- |
| Ursa | /scratch3/NAGAPE/epic/UFS_Land-DA_v3.0/inputs |
| Gaea-C6 | /gpfs/f6/bil-fire8/world-shared/UFS_Land-DA_v3.0/inputs |
| Orion & Hercules | /work/noaa/epic/UFS_Land-DA_v3.0/inputs |

## Steps for Building and Running Land DA

Refer to the [Land DA User's Guide](https://land-da-workflow.readthedocs.io/en/release-public-v3.0.0/BuildingRunningTesting/index.html) for the most up-to-date information on running the Land DA System. Instructions differ slightly depending on whether the user is working:
* On a [Level 1 system](https://land-da-workflow.readthedocs.io/en/release-public-v3.0.0/BuildingRunningTesting/BuildRunLandDA.html) (e.g., Ursa, Orion) or 
* In a [container](https://land-da-workflow.readthedocs.io/en/release-public-v3.0.0/BuildingRunningTesting/Container.html)