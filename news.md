# News

### September 2020: Open source software

The FlockLab 2 [server and observer software](https://gitlab.ethz.ch/tec/public/flocklab) as well as all the [hardware design files](https://gitlab.ethz.ch/tec/public/flocklab/wiki/-/wikis/Files/flocklab2_hw.zip) are now publicly available!

----

### July 2020: New observers added

We have added 4 new observers to FlockLab 2 (IDs 1, 15, 17, 25), three of which are remote locations in the city of Zurich. With long links of up to 2km, the testbed now facilitates testing of protocols based on the LoRa modulation.  
[Observer locations and status page](https://flocklab.ethz.ch/user/testbedstatus.php)

----

### June 2020: GPIO actuation and ARM debugging

GPIO actuation and ARM debugging (SWD/SWO) is now available on all observers! In addition, we have installed a new observer (ID 3).

----

### March 2020: New target platform nRF52840

We have added the Nordic nRF52840 dongle as a new target platform to FlockLab!

----

### March 2020: FlockLab 2 online!

Today we announce the public release of the FlockLab 2 testbed. This is a refinement and extension of the original FlockLab testbed concept with new features: more accurate power profiling based on the RocketLogger, GPS-based time synchronization and most importantly native SWD debugging based on the Segger JLink OB for ARM target devices. We now support DPP CC430, DPP2 LoRa, nRF52840 and for backwards compatibility the ever popular Tmote Sky. A list of all currently supported sensor nodes and FlockLab 2 testbed locations is available in our [wiki](/Man/Targets).

Currently, we only have a small amount of observers deployed compared to the old FlockLab 1 but we are working to extend the testbed with more observers in the near future. However, due to production delays and restricted access to our campus we are currently limited in what we can do. You can find the latest updates regarding FlockLab 2 on our news page. Also, we will continuously update our wiki page with new information about FlockLab 2.

Let us know if you have any questions or feedback and of course if you discover any bugs. Also we are very open to collaboration if you want to help building features for the FlockLab 2 testbed.

![flocklab2_dpp_nrf_small](uploads/d5b50447b4ff0bcc63d74217ee631e85/flocklab2_dpp_nrf_small.jpg)

----

### Dec 2019: flocklab-tools (Python Support for FlockLab)

We created the [flocklab-tools Python package](Man/flocklab-tools) which supports the CLI commands from the [Flocklab shell tool (CLI)](Man/flocklab-cli). In addition it provides a Python API for managing FlockLab tests, supports the programmatic creation of FlockLab test xml files, and allows to visualize FlockLab test results. 

----

### Apr 2019: Shell tool

The [Flocklab shell tool (CLI)](Man/flocklab-cli) has been updated and now supports test result fetching via HTTPS and WebDAV.


----

### Jan 2019: Synchronization status

We have created some [graphs](https://carrel.ethz.ch/zabbix/screens.php?elementid=34) to keep track of the synchronization status of the Flocklab observers.  
In addition, NTP time synchronization, CPU load and other parameters are visualized for [each observer](https://carrel.ethz.ch/cacti/graph_view.php?action=tree&tree_id=11&leaf_id=767).


----

### Aug 2018: Monitoring of Observers

In addition to the usual [Flocklab status page](https://user.flocklab.ethz.ch/user/testbedstatus.php), you can now access our more detailed [monitoring page](https://carrel.ethz.ch/zabbix/screens.php?elementid=20). If there is an issue with one of the observers (e.g. with timesync), it will be shown on that page.

![flocklab_zabbix_1](/uploads/13e9570e40dad9be4310984f142cdab3/flocklab_zabbix_1.png)

In addition, we have created a [new page](https://carrel.ethz.ch/zabbix/screens.php?elementid=32) that shows the availability / uptime of each observer. The time interval is selectable from 5 minutes up to 1 year.

![flocklab_zabbix_2](/uploads/97ebe3885b2d9a1cd4beb17aee3dc6ba/flocklab_zabbix_2.png)

----

### Dec 2017: Flocklab Statistics
![flocklab_statistics](/uploads/ad4932551fffeb10dd0c5a727a4dcacb/flocklab_statistics.png)

A new [page](http://www.flocklab.ethz.ch/user/statistics.php) has been added with some basic statistics about Flocklab users and the tests that ran on Flocklab over the past few years.

----

### Jan 2015: Plugin for Cooja
![flocklab_cooja](/uploads/23cb75186cc41920562b2b4678b2b36e/flocklab_cooja.png)

We are happy to announce the Cooja plugin for FlockLab. This plugin allows to inspect test results in the same way as simulations with Cooja, hence allowing quick inspection of GPIO traces and power measurements, together with serial input and output.
The plugin can be downloaded [here](http://www.flocklab.ethz.ch/user/coojaplugin.php).

----

### Aug 2014: Addition of FlockDAQ for Better Tracing Accuracy

We have extended our observers with an FPGA module to improve the tracing accuracy. Flocklab is now able to capture GPIO events and set actuation pins with a resolution of 100ns!  
Time synchronization accuracy between observers is in the order of microseconds.
