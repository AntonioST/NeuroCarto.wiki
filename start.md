# Getting Started

Run NeuroCarto.

```shell
neurocarto
```

Then your default web browser will open the application at [http://localhost:5006/](http://localhost:5006/).

* **warning:**
  The application is tested in Google Chrome.

## Command-line Options

```default
usage: neurocarto [-h] [-C PATH] [-P NAME] [--selector MODULE:NAME] [--atlas NAME]
                  [--atlas-root PATH] [--config-file FILE] [--view MODULE:NAME]
                  [--server-address URL] [--server-port PORT] [--no-open-browser]
                  [FILE]

positional arguments:
  FILE                  open a channelmap file.

options:
  -h, --help            show this help message and exit

Source:
  -C PATH, --chmap-dir PATH
                        channelmap saving directory

Probe:
  -P NAME, --probe NAME
                        use a probe family. default is "npx" (Neuropixels probe family).
  --selector MODULE:NAME
                        use the specified electrode selection method

Atlas:
  --atlas NAME          atlas mouse brain name
  --atlas-root PATH     atlas mouse brain download path

Bokeh Application:
  --config-file FILE    global config file.
  --view MODULE:NAME    install extra views in the right panel
  --server-address URL
  --server-port PORT
  --no-open-browser     do not open browser when server starts
```

## Application View

![image](_static/fig4a.png)

### Left panel

<!--copy from sphinx html output -->
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td rowspan="4"><p><img alt="fig4a-left" src="_static/fig4a-left.png" /></p></td>
<td><p><strong>ChannelMap File</strong></p>
<dl class="simple">
<dt>Input file</dt><dd><p>Channelmap files listed under <code class="docutils literal notranslate"><span class="pre">-C</span> <span class="pre">PATH</span></code>.</p>
</dd>
</dl>
<ul class="simple">
<li><p>New : Create a new channelmap from supported probe types.</p></li>
<li><p>Load : Load a channelmap file from the <em>Input file</em> field.</p></li>
<li><p>Save: Save current channelmap file.</p></li>
</ul>
<dl class="simple">
<dt>Save filename</dt><dd><p>The filename for the saved channelmap file.</p>
</dd>
</dl>
</td>
</tr>
<tr class="row-even"><td><p><strong>Electrode State</strong></p>
<p>Select/Unselect electrodes captured by <img alt="bk-tool-icon-box-select" src="_static/bk-tool-icon-box-select.svg" />.</p>
</td>
</tr>
<tr class="row-odd"><td><p><strong>Electrode Category</strong></p>
<p>Set the electrode category for electrodes captured
by <img alt="bk-tool-icon-box-select" src="_static/bk-tool-icon-box-select.svg" />.</p>
</td>
</tr>
<tr class="row-even"><td><p><strong>Log</strong></p>
<p>Application logging messages.</p>
</td>
</tr>
</tbody>
</table>

### Top Panels

![probe-desp](_static/probe-desp.png) `Probe[CODE] CURRENT/TOTAL`.

CODE
: Current probe code.

TOTAL
: Total number of channels.

CURRENT
: Number of electrodes selected as channels.

![figure-toolbar](_static/figure-toolbar.png)

Bokeh provides these figure tools:

* ![bk-tool-icon-pan](_static/bk-tool-icon-pan.svg) (mouse drag): move the figure view.
* ![bk-tool-icon-box-select](_static/bk-tool-icon-box-select.svg) (mouse drag): select electrodes for
  setting their state and category.
* ![bk-tool-icon-wheel-zoom](_static/bk-tool-icon-wheel-zoom.png) (mouse wheel): zoom the figure view.
* ![bk-tool-icon-wheel-pan](_static/bk-tool-icon-wheel-pan.png) (mouse wheel): move the viewport vertically.
* ![bk-tool-icon-box-edit](_static/bk-tool-icon-box-edit.png): move the background image.
  (shifted-drag) move/scale image inside the dragged rectangle.
* ![bk-tool-icon-reset](_static/bk-tool-icon-reset.svg): reset the figure view.
* ![bk-tool-icon-hover](_static/bk-tool-icon-hover.svg): display electrode information when mouse
  moves on electrodes.
* ![bk-logo-small](_static/bk-logo-small.png): Bokeh logo. Click it to go to the Bokeh website.

### Figure Panel

#### electrodes

![custom-chmap](_static/custom-chmap.png)

Electrode colors indicate:

* black : selectable electrodes
* green: selected electrodes
* red: un-selectable (disabled) electrodes
* yellow: highlighted electrodes related to electrodes captured by ![bk-tool-icon-box-select](_static/bk-tool-icon-box-select.svg).

#### Background Image

Atlas mouse image. This requires an extra package. See [Atlas Mouse Brain](atlas#atlas).

### Right Panel

![fig4a-right](_static/fig4a-right.png)

All components share a common layout structure:

```default
+-----------------+-------+-------+-----------+--------+
| visible_switch? | title | help? | controls? | status |
+-----------------+-------+-------+-----------+--------+
| custom contents                                      |
+------------------------------------------------------+
```

## Build your first channelmap

### A simple channelmap

1. Press **New** and choose a probe type to create/reset an empty channelmap.

   ![new-probe](_static/new-probe.png)

2. Move the probe (shown as electrodes) to the proper place.

3. Use rectangle-tool in the figure toolbar to select electrodes.

   ![rect-select-tool](_static/rect-select-tool.png)

   Selected electrodes will be kept in black and highlighted in yellow, and other electrodes will be faded.

   Other electrodes are also highlighted in yellow, which indicates that they cannot be selected,
   according to Neuropixels’ hardware restriction.

   ![rect-select-electrodes](_static/rect-select-electrodes.png)

4. Click **Enable** to set the captured electrodes as readout channels.

   ![enable-electrodes](_static/enable-electrodes.png)

   The yellow highlighted electrodes, except the captured ones, will disappear.
   However, they are still selectable and will overwrite the previous ones when they are enabled.

   before: ![rect-select-electrodes-overwrite](_static/rect-select-electrodes-overwrite.png) after: ![rect-select-electrodes-after](_static/rect-select-electrodes-after.png)

5. Repeat picking until text becomes ![probe-desp](_static/probe-desp.png) at the top of the figure.

6. Type the new filename for your channelmap in **Save filename** field.

   ![save-map](_static/save-map.png)

7. Press **Save**.

   You will see messages in **Log** saying that the files were saved.

   ![save-log](_static/save-log.png)

### Saved Files

Once you save a channelmap (use previous example), then you will get files under `-C PATH`:

* `First_map.imro`: channelmap file
* `First_map.blueprint.npy`: electrode blueprint matrix
* `First_map.config.json`: view configurations for each component, such as the coordinates of the atlas mouse image.

Once `First_map.imro` is loaded, the other files are also loaded to restore the saved state.

### A custom channelmap

1. Press **New** and choose a probe type to create/reset an empty channelmap.
2. (optional) Move and adjust the atlas image to the proper view for your experimental goal.

   For example, I want to record signals from the Hippocampus.
   1. Change **Slice view** to *coronal*. ![atlas-slice](_static/atlas-slice.png)
   2. Move **Slice Plane** to *290*.
   3. Adjust other settings if needed.
   4. Use box-edit in the figure toolbar to move the atlas image
      to the proper position so that the probe passes through the Hippocampus.

      ![box-edit-tool-hinted](_static/box-edit-tool-hinted.png)

3. Move the probe (shown in electrodes) to the proper place.

   ![atlas-image-probe](_static/atlas-image-probe.png)

4. Use rectangle-tool ![bk-tool-icon-box-select](_static/bk-tool-icon-box-select.svg) in the figure toolbar to select electrodes in a particular area,
   then press one of the buttons in **Electrode Category**.

   ![policy-full-density](_static/policy-full-density.png)

   In this step, rather than directly selecting electrodes as readout channels, we set categories on captured electrodes.
   These category settings build a blueprint for all electrodes, and the application generates a channelmap
   that follows the given blueprint.

   There are recommended steps for building a blueprint.

   1. Set electrodes outside the brain with **Excluded** category, so forbidden electrodes are never selected.

      Select ![electrodes-outside](_static/electrodes-outside.png) and set ![excluded](_static/forbidden.png).

   2. Set electrodes around the regions of interest (Hippocampus structure here) with **Set** or **Full Density** category.

      ![roi](_static/roi.png)
   
   3. Set the other electrodes with a category.
   
   4. A valid channelmap will be updated automatically ![auto](_static/auto.png).

5. Check that the text becomes ![probe-desp](_static/probe-desp.png) at the top of the figure.

   ![custom-chmap](_static/custom-chmap.png)

   If not, the current blueprint is not compatible with the Neuropixels hardware restrictions. See [Tips on building custom channelmap]().
6. Type the new filename for your channelmap in **Save filename** field.

7. Press **Save**.

### Tips on building custom channelmap

TODO
