## Levels of Support

Before running the Land DA System, users should determine which of the four [levels of support](https://land-da-workflow.readthedocs.io/en/develop/BackgroundInfo/TechnicalOverview.html#supported-systems-for-running-land-da) is applicable to their system. Generally, Level 1 & 2 systems are restricted to those with access through NOAA and its affiliates. These systems are named (e.g., Hera, Orion). However, most users can take advantage of containers to operate Land DA on any system. 

## Get Data

Users will need data to run an experiment. Sample data for the most recent (v1.2.0) release is publicly available via the [Land DA data bucket](https://registry.opendata.aws/noaa-ufs-land-da/). Data is also prestaged on Level 1 systems (Hera, Orion, and Hercules) at the following locations: 

| Platform | Data Location |
| :---    | :--- |
| Hera | /scratch2/NAGAPE/epic/UFS_Land-DA_Dev/inputs |
| Orion & Hercules | /work/noaa/epic/UFS_Land-DA_Dev/inputs |

## Steps for Building and Running Land DA

Refer to the [Land DA User's Guide](https://land-da-workflow.readthedocs.io/en/develop/BuildingRunningTesting/index.html) for the most up-to-date information on running the Land DA System. Instructions differ slightly depending on whether the user is working:
* On a [Level 1 system](https://land-da-workflow.readthedocs.io/en/develop/BuildingRunningTesting/BuildRunLandDA.html) (i.e., Hera, Orion, or Hercules) or 
* In a [container](https://land-da-workflow.readthedocs.io/en/develop/BuildingRunningTesting/Container.html)