# Cooja FlockLab Plugin

<br />
:warning: <b>Note: this plugin is deprecated and not compatible with the FlockLab 2 test results.  </b>
<br />
<br />

The plugin allows to easily visualize FlockLab Tracing Results and works together with Cooja, which is part of the [Contiki Project](https://github.com/contiki-os/contiki).  
[Download](http://www.flocklab.ethz.ch/user/coojaplugin.php) the Cooja FlockLab Plugin and extract the zip file into `contiki/tools/cooja/apps`. Open Cooja and install the new plugin via `Settings` > `Cooja Extensions`. You should then be able to access the plugin via `Tools` > `FlockLab Visualizer`.

Hints:
* In the serial output window, you can select a line and press space to jump to the position in the GPIO tracing where the output was generated.
* If the plugin crashes on your machine, try to run Cooja with more memory: `ant run_bigmem`

## Screenshot
<img src="uploads/1d7658c5549053afad0cd0e029ca10b4/cooja_flocklab_plugin.png" width="70%" />