<!-- ChmapEditor documentation master file, created by
sphinx-quickstart on Fri Jan  5 04:31:12 2024.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->

# Welcome to NeuroCarto’s documentation!

NeuroCarto is a neural probe channel map editor for the Neuropixels probe family.
It allows users to create a blueprint for arranging electrodes at a desired density
and to generate a custom channel map.

## Features

- [x] Read/Visualize/Modify/Write Neuropixels channelmap files (`*.imro`).
  - [x] Read Neuropixels channelmap files from other supported file formats in the GUI.
  - [x] (Experimental) set bad electrodes
- [x] Read SpikeGLX meta file (`*.meta`).
  - [x] Read Neuropixels probe serial number
- [x] Read/Visualize/Modify/Write Blueprint (a blueprint for generating a channelmap programmatically).
  - [x] show conflict areas.
- [x] Show Atlas mouse brain as a background image.
  - [x] Utility functions for controlling the atlas image.
  - [x] probe coordinate functions
- [x] Customize electrode selection and probe kind.
- [x] Show channel efficiency and electrode density.
- [x] (Experimental) Show an image file as a background image (`--view=file`, `--view=IMAGE`).
  - [ ] Read image resolution tags.
- [x] Show dynamic generated image (via `matplotlib`) as a background image.
- [x] Run custom scripts (`--view=script`).
  - [x] Provide an example script to initialize a blueprint from experimental data.
  - [ ] (Experimental) provided scripts
- [x] (Experimental) Record/Save/Load/Replay channelmap manipulation steps (`--view=history`)

## Contents

* [Installation](install)
  * [Require](install#require)
  * [Install](install#install)
  * [Run](install#run)
  * [Optional dependency packages](install#optional-dependency-packages)
  * [Build from source](install#build-from-source)
  * [Build Document](install#build-document)
  * [Testing Library Versions](install#testing-library-versions)
* [Getting Started](start)
  * [Command-line Options](start#command-line-options)
  * [Application View](start#application-view)
  * [Build your first channelmap](start#build-your-first-channelmap)
* [View Components](views)
  * [User configuration](views#user-configuration)
  * [Builtin Components](views#builtin-components)
  * [Customize Components](views#customize-components)
* [Tutorials](tutorial)
  * [Example of using library code](notebooks/Example)
  * [Extending Guideline](notebooks/Extending)
  * [Electrode selecting](notebooks/Selecting)
  * [Extending view components](notebooks/Extending_View)
  * [Statistics](notebooks/Statistics)

## Support formats

| package\\probe    | Neuropixels family   |
|-------------------|----------------------|
| SpikeGLX `*.imro` | read/write           |
| SpikeGLX `*.meta` | read                 |
| probeinterface    | read/write           |
| pandas            | write                |
| polars            | write                |

## Support probe kinds

### Neuropixels probe family

file format: `*.imro`.


| probe (code)\\state               | read | write |
|-----------------------------------|------|-------|
| Neuropixels 1.0 (0/1000)          | yes  | yes   | 
| Neuropixels 2.0 (21/2000)         | yes  | yes   | 
| Neuropixels 2.0 (2003)            | yes  | yes   | 
| 4-shank Neuropixels 2.0 (24/2010) | yes  | yes   | 
| 4-shank Neuropixels 2.0 (24/2013) | yes  | yes   | 
| NHP                               | no   | no    | 
| UHD                               | no   | no    | 
| Opto                              | no   | no    | 
| NXT                               | no   | no    | 

## API Reference

Please check [API](https://neurocarto.readthedocs.io/en/latest/api/neurocarto.html) for more details.


