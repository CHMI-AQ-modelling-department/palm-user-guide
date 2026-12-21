# PALM User Guide – Supporting Files

This repository provides supporting files referenced in the PALM User Guide:

👉 https://github.com/CHMI-AQ-modelling-department/palm-user-guide

The purpose of this repository is to ensure that all configuration files,
scripts, example inputs, and documentation used in the guide are publicly
available and accessible through stable links.

---

## Purpose

The PALM User Guide includes many practical examples such as:

- configuration files (`.yaml`, `.conf`)
- preprocessing scripts
- postprocessing scripts
- example input datasets
- documentation and supplementary materials

Instead of embedding these files directly in the document, they are stored
here and referenced via URLs. This approach ensures that:

- links in the guide remain valid over time
- users can directly download and reuse the files
- workflows described in the guide can be reproduced

---

## Scope of the Repository

This repository is **not intended to be installed as software**.

Instead, it serves as a collection of:

- example configuration files for PALM simulations
- scripts used in preprocessing (e.g. static driver, emissions, transport)
- scripts used in postprocessing (e.g. time series, spatial maps, performance)
- user guide documents (PDF and LaTeX sources)
- auxiliary files and suggested readings

---

## Repository Structure

The repository is organized according to the workflow presented in the user guide:

- **palm_configuration/**  
  Sample YAML and configuration files

- **post_processing/**  
  - **time_series_analysis/**  
  - **spatial_distributions/**  
  - **utilities/**  

- **static_driver/**  
  Configuration files and scripts for PALM-GeM

- **transportation/**  
  Scripts for traffic intensity and transport inputs

- **user_guide/**
  - **pdf/**  
    Final PDF version of the PALM User Guide
  - **docx/**  
    Word (DOCX) version of the PALM User Guide
  - **html/**  
    HTML version of the PALM User Guide, packaged as a ZIP archive
  - **md/**  
    Markdown version of the PALM User Guide, packaged as a ZIP archive
  - **latex/**  
    LaTeX source files of the user guide
  - **miscellaneous/**  
    Additional materials (e.g. suggested readings)

Each file is referenced in the guide where it is used.

---

## Usage

Files in this repository are intended to be:

- adapted to the user’s own simulation setup
- used together with the instructions provided in the user guide
- referenced directly from the guide when needed

To use the files, clone the repository:

```bash
git clone https://github.com/CHMI-AQ-modelling-department/palm-user-guide.git
```

In some cases, only a single configuration file is needed. For example, the
PALM configuration file can be downloaded directly using:

```bash
wget https://raw.githubusercontent.com/CHMI-AQ-modelling-department/palm-user-guide/a6dbf82b99eaffb92d099ca6eecaa6e4fdbf3f95/palm_configuration/.palm.config.default.ifx
