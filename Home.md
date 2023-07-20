# Welcome to the UFS offline Land Data Assimilation (DA) System Wiki!

This repository contains the model code and external links needed to build the UFS offline Land DA System. The system includes a user-friendly workflow (land-offline_workflow) that combines the Noah-MP land surface model (LSM) with data assimilation capabilities. 

## Getting Started

Before running the Land DA System, users should determine which of the four [levels of support](https://land-da.readthedocs.io/en/release-public-v1.1.0/TechnicalOverview.html#supported-systems-for-running-land-da) is applicable to their system. Generally, Level 1 & 2 systems are restricted to those with access through NOAA and its affiliates. These systems are named (e.g., Hera, Orion, Cheyenne). However, most users can take advantage of containers to operate Land DA on any system. 

Users will also need data to run an experiment. Sample data for the most recent release is publicly available via the [Land DA data bucket](https://noaa-ufs-land-da-pds.s3.amazonaws.com/index.html#current_land_da_release_data/). 

## Documentation and User Support
The [UFS offline Land DA System User's Guide](https://land-da-workflow.readthedocs.io/en/release-public-v1.1.0/) has the most comprehensive information on the Land DA System. Users may need different versions of the User's Guide depending on their goals:

| Version | Description |
| :---    | :--- |
| [Release v1.1.0](https://land-da-workflow.readthedocs.io/en/release-public-v1.1.0/) | Documentation for the v1.1.0 release. |
| [Release v1.0.0](https://land-da-workflow.readthedocs.io/en/release-public-v1.0.0/) | Documentation for the v1.0.0 release. |
| [Develop Branch/Latest](https://land-da-workflow.readthedocs.io/en/develop/) | Documentation for the head of the development branch. This may have gaps and errors. |

### **Users who only need to check out the latest code or certain tags can clone the repository without having a GitHub account:**
    
    % git clone https://github.com/ufs-community/land-DA_workflow.git
    % cd  land-DA_workflow
    % git checkout develop (or tags)
    % git submodule update --init --recursive

Users can also get expert help through the [GitHub Discussions](https://github.com/NOAA-EPIC/land-offline_workflow/discussions/categories/q-a) forum.
