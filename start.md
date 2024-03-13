# Get Start

Run.

```shell
neurocarto
```

Then your default web-browser will popup ([http://localhost:5006/](http://localhost:5006/)) with the application.

* **warning:**
  we tested application in Google Chrome.

## Commandline options

```default
usage: neurocarto [-h] [-C PATH] [-P NAME] [--selector MODULE:NAME] [--atlas NAME]
                  [--atlas-root PATH] [--config-file FILE] [--view MODULE:NAME]
                  [--server-address URL] [--server-port PORT] [--no-open-browser]
                  [FILE]

positional arguments:
  FILE                  open channelmap file.

options:
  -h, --help            show this help message and exit

Source:
  -C PATH, --chmap-dir PATH
                        channel saving directory

Probe:
  -P NAME, --probe NAME
                        use probe family. default use "npx" (Neuropixels probe family).
  --selector MODULE:NAME
                        use which electrode selection method

Atlas:
  --atlas NAME          atlas mouse brain name
  --atlas-root PATH     atlas mouse brain download path

Bokeh Application:
  --config-file FILE    global config file.
  --view MODULE:NAME    install extra views in right panel
  --server-address URL
  --server-port PORT
  --no-open-browser     do not open browser when server starts
```

## Application View

![image](_static/fig4a.png)

### Left panel

<!--copy from sphinx html output -->
<div class="wy-table-responsive"><table class="docutils align-default">
<tbody>
<tr class="row-odd"><td rowspan="4"><p><img alt="fig4a-left" src="_static/fig4a-left.png"></p></td>
<td><p><strong>ChannelMap File</strong></p>
<dl class="simple">
<dt>Input file</dt><dd><p>Channelmap files lists under <cite>-C PATH</cite>.</p>
</dd>
</dl>
<ul class="simple">
<li><p>New : Create a new channelmap from supporting probe types.</p></li>
<li><p>Load : load channelmap file from the <em>Input file</em> .</p></li>
<li><p>Save: Save current channelmap file.</p></li>
</ul>
<dl class="simple">
<dt>Save filename</dt><dd><p>The filename give to the saved channelmap file.</p>
</dd>
</dl>
</td>
</tr>
<tr class="row-even"><td><p><strong>Electrode State</strong></p>
<p>Select/Unselect electrodes that captured by <img alt="bk-tool-icon-box-select" src="_static/bk-tool-icon-box-select.svg">.</p>
</td>
</tr>
<tr class="row-odd"><td><p><strong>Electrode Category</strong></p>
<p>Set electrode category for electrodes captured
by <img alt="bk-tool-icon-box-select" src="_static/bk-tool-icon-box-select.svg">.</p>
</td>
</tr>
<tr class="row-even"><td><p><strong>Log</strong></p>
<p>Application logging messages.</p>
</td>
</tr>
</tbody>
</table></div>

### Top Panels

![probe-desp](_static/probe-desp.png) `Probe[CODE] CURRENT/TOTAL`.

CODE
: current probe type.

TOTAL
: total channel number.

CURRENT
: number of electrodes selected as channels.

![figure-toolbar](_static/figure-toolbar.png)

Bokeh provides figure tools, there are:

* ![bk-tool-icon-pan](_static/bk-tool-icon-pan.svg) (mouse drag): figure view moving.
* ![bk-tool-icon-box-select](_static/bk-tool-icon-box-select.svg) (mouse drag): select electrodes for
  setting its state and category.
* ![bk-tool-icon-wheel-zoom](_static/bk-tool-icon-wheel-zoom.png) (mouse wheel): figure view zoom
* ![bk-tool-icon-wheel-pan](_static/bk-tool-icon-wheel-pan.png) (mouse wheel): vertical moving viewport.
* ![bk-tool-icon-box-edit](_static/bk-tool-icon-box-edit.png): moving background image.
  (shifted-drag) move/scale image inside the dragged rectangle.
* ![bk-tool-icon-reset](_static/bk-tool-icon-reset.svg): reset figure view
* ![bk-tool-icon-hover](_static/bk-tool-icon-hover.svg): display electrode information when mouse
  moves on electrodes.
* ![bk-logo-small](_static/bk-logo-small.png): bokeh logo. Goto bokeh website on clicking.

### Figure Panel

#### electrodes

![custom-chmap](_static/custom-chmap.png)

Electrode colors indicate:

* black : selectable electrodes
* green: selected electrodes
* red: un-selectable (forbidden) electrodes
* yellow: highlighted electrodes that related to the electrode captured by ![bk-tool-icon-box-select](_static/bk-tool-icon-box-select.svg).

#### Background Image

Atlas mouse image. It requires extra package. Please check [Atlas Mouse Brain](atlas).

### Right Panel

![fig4a-right](_static/fig4a-right.png)

All components have a common layout structures:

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

2. Move the probe (shown in electrodes) to the proper place.

3. Use rectangle-tool in the figure toolbar to select electrodes.

   ![rect-select-tool](_static/rect-select-tool.png)

   Selected electrodes will be kept in black and highlighted in yellow, and other electrodes will be faded.

   Other electrodes are also highlighted in yellow, which indicates they will be unable to be selected,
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

   You will see the messages in **Log** said files are saved.

   ![save-log](_static/save-log.png)

### Saved Files

Once you save a channelmap (use previous example), then you will get files under `-C PATH`:

* `First_map.imro`: channelmap file
* `First_map.blueprint.npy`: electrode blueprint matrix
* `First_map.config.json`: view configurations of each component, such as the coordinate of atlas mouse image.

Once First_map.imro load, the other files are also loaded to restore states.

### A custom channelmap

1. Press **New** and choose a probe type to create/reset an empty channelmap.
2. (optional) Move and adjust the atlas image to proper view according to your experimental goal.

   For example, I want to record signals from the Hippocampus.
   1. Change **Slice view** to *coronal*. ![atlas-slice](_static/atlas-slice.png)
   2. Move **Slice Plane** to *290*.
   3. Adjust other setting if needed.
   4. use box-edit at the figure toolbar to move the atlas image
      to the proper position that the probe passes through the Hippocampus.

      ![box-edit-tool-hinted](_static/box-edit-tool-hinted.png)

3. Move the probe (shown in electrodes) to the proper place.

   ![atlas-image-probe](_static/atlas-image-probe.png)

4. Use rectangle-tool ![bk-tool-icon-box-select](_static/bk-tool-icon-box-select.svg) in the figure toolbar to select electrodes in a particular area,
   then press one of the buttons in **Electrode Category**.

   ![policy-full-density](_static/policy-full-density.png)

   In this step, rather than directly selecting electrodes as readout channels, we set category on captured electrodes.
   By this category setting, we can build a blueprint for all electrodes, and the application will generate a channelmap
   follow the given blueprint.

   There are recommended steps for building a blueprint.

   1. Set electrodes outside the brain with **forbidden** category, so forbidden electrodes are never selected.

      select ![electrodes-outside](_static/electrodes-outside.png) set ![forbidden](_static/forbidden.png)

   2. Set electrodes around the regions of interest (Hippocampus structure here) with **Set** or **Full Density** category.

      ![roi](_static/roi.png)
   
   3. Set the other electrodes with a category.
   
   4. A valid channelmap will be updated automatically ![auto](_static/auto.png).

5. Check text becomes ![probe-desp](_static/probe-desp.png) at the top of the figure.

   ![custom-chmap](_static/custom-chmap.png)

   If not, it means the current blueprint isn’t compatible with the Neuropixels’s hardware restriction. Please check [tips](#tips-on-building-custom-channelmap)

6. Type the new filename for your channelmap in **Save filename** field.

7. Press **Save**.

### Tips on building custom channelmap

TODO
