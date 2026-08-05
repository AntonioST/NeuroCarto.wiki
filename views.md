# View Components

Custom view components can be enabled from the command line with `--view` or added to the user config.

## User configuration

The application reads `~/.config/neurocarto/neurocarto.config.json` (Linux), `AppData\\neurocarto\\neurocarto.config.json` (Windows),
or `~/.neurocarto/neurocarto.config.json`.
If `--debug` is enabled, it uses `.neurocarto.config.json` in the current working directory.

The config json file looks like this.

```json
{
  "CartoApp": {
    "theme": null,
    "views": []
  }
}
```

You can put custom components in `CartoApp::views`.

## Builtin Components

**Common Components**

* [Atlas Mouse Brain](atlas)
  * [Install](atlas#install)
  * [Command-line Options](atlas#command-line-options)
  * [Application View](atlas#application-view)
  * [Configurations](atlas#configurations)
* [Blueprint View](blueprint)
  * [Command-line Options](blueprint#command-line-options)

**Neuropixels specific Components**

* [Neuropixels Reference View](npx_reference)
* [Neuropixels Electrode Density Curve View](npx_density)
* [Neuropixels Statistics View](npx_ceff)

## Experimental Components

* [Image File View](image_file)
  * [Command-line Options](image_file#command-line-options)
* [Matplotlib Image View](image_plt)
  * [Command-line Options](image_plt#command-line-options)
  * [How to create a view](image_plt#how-to-create-a-view)
* [Blueprint Script View](blueprint_script)
  * [Command-line Options](blueprint_script#command-line-options)
  * [Create an external script](blueprint_script#create-an-external-script)

**Customize Components**

* [Extending view component](../blob/master/doc/source/notebooks/Extending_View.ipynb)
