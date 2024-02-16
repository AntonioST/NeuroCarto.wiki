# View Components

Custom view components can be enabled by commandline via `--view` or put it into user config.

## User configuration

The application read file `~/.config/chmap/chmap.config.json` (linux), `AppData\\chmap\\chmap.config.json` (windows)
or `~/.chmap/chmap.config.json`.
If `--debug` enable, use `.chmap.config.json` at current working directory.

The config json file be looked like

```json
{
  "ChannelMapEditorApp": {
    "theme": null,
    "views": []
  }
}
```

You can put custom components in `ChannelMapEditorApp::views`.

## Builtin Components

**Common Components**

* [Atlas Mouse Brain](atlas)
  * [Install](atlas#install)
  * [Commandline options](atlas#commandline-options)
  * [Application View](atlas#application-view)
  * [Configurations](atlas#configurations)
* [Blueprint View](blueprint)
  * [Commandline options](blueprint#commandline-options)

**Neuropixels specific Components**

* [Neuropixels Reference View](npx_reference)
* [Neuropixels Electrode Density Curve View](npx_density)
* [Neuropixels Statistics View](npx_ceff)

**Experimental Components**

* [Image File View](image_file)
  * [Commandline options](image_file#commandline-options)
* [Matplotlib Image View](image_plt)
  * [Commandline options](image_plt#commandline-options)
  * [How to create a view?](image_plt#how-to-create-a-view)
* [Blueprint Script View](blueprint_script)
  * [Commandline options](blueprint_script#commandline-options)
  * [Configurations](blueprint_script#configurations)
  * [How to create a script?](blueprint_script#how-to-create-a-script)

## Customize Components

* [Extending view component](../blob/master/doc/source/notebooks/Extending_View.ipynb)
