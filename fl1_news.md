# FlockLab 1 News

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