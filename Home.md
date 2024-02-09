<!-- ChmapEditor documentation master file, created by
sphinx-quickstart on Fri Jan  5 04:31:12 2024.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->

# Welcome to ChmapEditor’s documentation!

Neuropixels channelmap editor is an editor for generate a custom channelmap from
a given electrode-density blueprint.

## Contents

* [Installation](install)
  * [Require](install#require)
  * [Install](install#install)
  * [Run](install#run)
  * [Optional dependency packages](install#optional-dependency-packages)
  * [Build from source](install#build-from-source)
  * [Build Document](install#build-document)
  * [testing library versions](install#testing-library-versions)
* [Get Start](start)
  * [Commandline options](start#commandline-options)
  * [Application View](start#application-view)
  * [Build your first channelmap](start#build-your-first-channelmap)
* [Atlas Mouse Brain](atlas)
  * [Install](atlas#install)
  * [Commandline options](atlas#commandline-options)
  * [Application View](atlas#application-view)
* [Tutorials](tutorial)
  * [Example of using library code](../blob/master/doc/source/notebooks/Example.ipynb)
  * [Extending Guideline](../blob/master/doc/source/notebooks/Extending.ipynb)
  * [Electrode selecting](../blob/master/doc/source/notebooks/Selecting.ipynb)
  * [Extending view componint](../blob/master/doc/source/notebooks/Extending_View.ipynb)
  * [Statistics](../blob/master/doc/source/notebooks/Statistics.ipynb)

## Support formats

| package\\probe   | Neuropixels family        |
|------------------|---------------------------|
| native           | \*.imro (rw), \*.meta (r) |
| probeinterface   | read/write                |
| pandas           | write                     |
| polars           | write                     |

## Support probes

### Neuropixels probe family

native file format: \*.imro.

| rw\\p   | Neuropixels 1.0   | Neuropixels 2.0   | 4-shank Neuropixels 2.0   | Neuropixels Ultra   |
|---------|-------------------|-------------------|---------------------------|---------------------|
| read    | yes               | yes               | yes                       | no                  |
| write   | yes               | yes               | yes                       | no                  |

## Contact Us

* [Contact Us](contact)

