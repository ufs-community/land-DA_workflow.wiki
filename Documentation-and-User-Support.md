## Documentation and User Support

### User Support
The Land DA System’s [GitHub Discussions](https://github.com/ufs-community/land-DA_workflow/discussions/categories/q-a) forum provides online support for UFS users and developers to post questions and exchange information. When users encounter difficulties running the workflow, this is the place to post! Users can expect an initial response within two business days. Read our [Q&A Posting Guidelines](https://github.com/ufs-community/land-DA_workflow/discussions/30) before posting for a more efficient resolution to your questions. 

### Documentation

#### User's Guide

The [UFS Land DA System User's Guide](https://land-da-workflow.readthedocs.io/en/develop/) has the most comprehensive information on how to run the Land DA System. Users may need different versions of the User's Guide depending on their goals:

| Version | Description |
| :---    | :--- |
| [Develop Branch](https://land-da-workflow.readthedocs.io/en/develop/) | Documentation for the head of the development branch. This may have gaps and errors. |
| [Release v3.0.0](https://land-da-workflow.readthedocs.io/en/release-public-v3.0.0/) | Documentation for the v3.0.0 release. |
| [Release v2.0.0](https://land-da-workflow.readthedocs.io/en/release-public-v2.0.0/) | Documentation for the v2.0.0 release. |
| [Release v1.2.0](https://land-da-workflow.readthedocs.io/en/release-public-v1.2.0/) | Documentation for the v1.2.0 release. |
| [Release v1.1.0](https://land-da-workflow.readthedocs.io/en/release-public-v1.1.0/) | Documentation for the v1.1.0 release. |

#### Scientific Documentation

To understand the underlying science of the Noah-MP model, see the [Community Noah-MP Land Surface Modeling System Technical Description Version 5.0](https://opensky.ucar.edu/islandora/object/technotes:599). 

### Learning Materials 

The Earth Prediction Innovation Center (EPIC) website includes [Technical FAQs](https://epic.noaa.gov/technical-faqs/) and [Training Resources](https://epic.noaa.gov/training-resources/) that can help users get started with UFS applications. In particular, users may find the [Land DA Workflow Demo](https://epic.noaa.gov/training-resources/?playlist=afde205&video=e712beb) helpful. 

### Check Out the Code 

Users who only need to check out the latest code or certain tags can clone the repository without having a GitHub account:
    
    % git clone https://github.com/ufs-community/land-DA_workflow.git
    % cd  land-DA_workflow
    % git checkout develop
    % git submodule update --init --recursive
