# Welcome to the UFS offline Land Data Assimilation (DA) System Wiki!

This repository contains the model code and external links needed to build the UFS offline Land DA System. The system includes a user-friendly workflow (land-DA_workflow) combining the Noah-MP land surface model (LSM) and data assimilation capabilities. 

## Getting Started

The [Getting Started](https://github.com/ufs-community/land-DA_workflow/wiki/Getting-Started) page contains information on how to build and run the Land DA System. It also includes information on supported systems and data locations.
 
## Documentation and User Support

The [Documentation and User Support](https://github.com/ufs-community/land-DA_workflow/wiki/Documentation-and-User-Support) page provides links to the User's Guide, Q&A forums, and learning materials. 

## Hierarchical Repository Structure

The UFS `land-DA_workflow` repository contains several subrepositories. It contains `land-DA`, `ufs-land-driver`, and `land-vector2tile`. Each of these components has its own repository. All the repositories are currently in GitHub with public access to the broad community. Below is the UFS offline Land DA System hierarchical repository structure:


| Hierarchy of repositories        |      Authoritative repo URL      |
| :--- | :--- |
|UFS land-DA_workflow        |              [https://github.com/ufs-community/land-DA_workflow](https://github.com/ufs-community/land-DA_workflow)|
|\|── land-DA        |              [https://github.com/ufs-community/land-DA/](https://github.com/ufs-community/land-DA/)|
|          └──land-apply_jedi_incr                |              [https://github.com/NOAA-PSL/land-apply_jedi_incr](https://github.com/NOAA-PSL/land-apply_jedi_incr) |
|\|── ufs-land-driver | [https://github.com/NOAA-EMC/ufs-land-driver](https://github.com/NOAA-EMC/ufs-land-driver) |
|          └── ccpp-physics|           [https://github.com/NCAR/ccpp-physics](https://github.com/NCAR/ccpp-physics)|
|\|── land-vector2tile       |      [https://github.com/NOAA-PSL/land-vector2tile](https://github.com/NOAA-PSL/land-vector2tile)|

In the table, the left column shows the component names and the right column shows the component authoritative repositories. The UFS offline Land DA System currently uses git submodules to manage the subcomponents. 

### **Users who only need to check out the latest code or certain tags can clone the repository without having a GitHub account:**
    
    % git clone https://github.com/ufs-community/land-DA_workflow.git
    % cd  land-DA_workflow
    % git checkout develop (or tags)
    % git submodule update --init --recursive

Users can also get expert help through the [GitHub Discussions](https://github.com/ufs-community/land-DA_workflow/discussions/categories/q-a) forum.
