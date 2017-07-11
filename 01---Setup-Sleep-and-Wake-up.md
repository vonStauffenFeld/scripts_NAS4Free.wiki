THIS IS A DRAFT VERSION TO BE REWORKED AND COMPLETED !!!!
Adapted from [here](https://github.com/fritz-hh/scripts_NAS4Free/wiki/01-Setup-Sleep-and-Wake-up)

## Introduction

Unfortunately, NAS4Free does not currently include any feature to shutdown / sleep when the server does not need to be accessed. Even if the energy consumption of a running server may be lowered thanks to the disk spin down feature integrated in NAS4Free, the annual energy cost may still be rather high in some countries.

If your motherboard supports the power saving states S3 or S5 and wake on LAN, you may use the **manageAcpi.sh** script to save additional energy and costs.

Sample calculation based on electricity prices in germany:

<table>
  <tr>
    <th></th>
    <th>Case A: Without sleep mode (server running 24/7)</th>
    <th>Case B: With ´sleep mode (server used 5 hours a day and sleeping 19 hours a day)</th>
  </tr>
  <tr>
    <th>Consumption</th>
    <td>365 * 24 * 30W = 262,800 Wh = 262.8 kWh</td>
    <td>365 * (5h * 30W + 19 h * 1W) = 61,685 Wh = 61.7 kWh</td>
  </tr>
  <tr>
    <th>Price</th>
    <td>262.8 kWh * 0.29 € / kWh = 76 €</td>
    <td>61.7 kWh * 0.29 € / kWh = 18 €</td>
  </tr>
</table>

## Prerequisites

### Requirements

- All devices in your network should have static IP addresses (static DHCP is fine too)
- NAS with a Motherboard supporting:
    - Wake on LAN (WoL) from MAGIC PACKET (This feature must be activated in the BIOS)
    - ACPI : (See explanations on ACPI here: http://en.wikipedia.org/wiki/Advanced_Configuration_and_Power_Interface)
        - ACPI S3 (Suspend to RAM) and/or
        - ACPI S5 (soft-OFF)

### How to check if your NAS supports Wake-on-LAN

TODO

### How to check if your NAS supports Sleep (ACPI S3 and/or S5)

TODO

## NAS4Free configuration

### Usecase

This section only covers an examplary use case.

If your use case is different, you should TAKE TIME TO READ THE HEADER OF THE SCRIPT. 
It explains in detail how to use the script.

Imagine that:
- you would like your NAS to sleep (S3 - suspend to RAM) if none of your PCs are online
- you have 2 PCs that may access the NAS (192.168.1.102 and 192.168.1.103)
- you do not want your NAS to sleep everyday from 11:50 to 12:10, because various administration scripts are scheduled to run at 12:00

### Setup Wake on LAN in NAS4Free web interface

- Open your NAS web interface
- Go to Network -> LAN management
- In the third frame ("Advanced Configuration"), make sure that the Wake On Lan option is set to WOL_MAGIC.
- Save the changes.

### How to activate the script

This section will describe how to configure the script so that it takes into account the use case described above.

- Open your NAS web interface
- Go to System -> Advanced
- Select the tab "Command Scripts".
- Click on the blue "+" sign to create a new command
- In the frame _command_, copy-pase this line (the options are detailled below) :
`/var/manageAcpi.sh -p 30-w 30-a-c 11:50,12:10 23:00,7:00,5 n 7:00,23:00,5,10,192.168. 0102 +192.168.0.106 &`



### How to configure the manageAcpi.sh

<table>
  <tr>
    <th>Option</th><th>Meaning</th>
  </tr>
  <tr>
    <td>`/var/manageAcpi.sh`</td><td>Path to the script</td>
  </tr>
  <tr>
    <td>`-p X`</td><td>Time in seconds between two checks, even if the network devices are online</td>
  </tr>
  <tr>
    <td>`-w X`</td><td>Time in seconds after waking up, that the NAS does not in standby mode</td>
  </tr>
  <tr>
    <td>`-a 11:50,12:10`</td><td>Interval (11:50 to 12:10) where the NAS *does not go into standby mode* (eg because expire during that period some automated audits should)</td>
  </tr>
  <tr>
    <td>`-c 23:00,7:00,5`</td><td>Interval  (from 23:00 to 7:00) where the NAS *always changes to the standby mode*, which means 5 at the end that will be changed in the S5 mode, one registered 3 turns the system in the S3 mode, which requires more energy but quickly woke up, I would recommend, however, the S5 mode!</td>
  </tr>
  <tr>
    <td>`-n 7:00,23:00,5,10,192.168.0.102+192.168.0.106`</td><td>Interval (from 7:00 to 23:00), where the NAS will be in *standby* (the `5`) except if
 - one of the IP is listed on the network. _Here, so you need to enter the IP addresses of the computers on the network that are to access the NAS, so must also be a DHCP reservation in the router so that the IP addresses of the PCs do not change the time._
 -  `10` seconds after the last device has left the network to the NAS enters the S5 mode.</td>
  </tr>
  <tr>
    <td>`&`</td><td>Execute the script in background</td>
  </tr>
</table>
 The final part of n & 7:00,23:00,5,10,192.168.0.102 +192.168.0.106 describes a  Now the settings are applied and the server must be rebooted for this is via System -> Restart possible.

<table>
  <tr>
    <th>Script name</th><th>Arguments</th><th>At NAS startup</th><th>Hourly</th><th>Goal</th>
  </tr>
  <tr>
    <td>manageAcpi.sh</td><td>-a 11:50,12:10 -n 7:00,22:00,3,600,192.168.1.102+192.168.1.103 &</td><td>X (endless)</td><td></td><td>Make the NAS sleep when it is not in use. Ensure that it does not go to sleep around noon to allow admin tasks</td>
  </tr>
</table>

### Compute weekly sleep statistics

<table>
  <tr>
    <th>Script name</th><th>Arguments</th><th>M</th><th>T</th><th>W</th><th>T</th><th>F</th><th>S</th><th>Goal</th>
  </tr>
  <tr>
    <td>acpiStats.sh</td><td>-p 50000,2400,1000</td><td></td><td></td><td></td><td></td><td>X</td><td></td><td>Computes the ACPI statistics for the NAS</td>
  </tr>
</table>

## Wake NAS4Free server


- Script running outside the NAS in order to wake the NAS according to specific rules:
    - If you have a router supporting DD-WRT firmware, you can install the following script in your router: https://github.com/fritz-hh/autowake_NAS
    - Alternatively you can wake up your NAS using for example an Android WoL app (e.g. this one: https://play.google.com/store/apps/details?id=jp.xii.relog.pcautowaker&hl=en)

Now on Windows PC has the possibility to create, start the server again by WOL. For this purpose you need the program WakeUP! which is downloaded. The. Exe file, you simply put in a folder on the PC, eg in C: \ WakeUP. . In this folder you can make a txt file with Notepad and add the following text:
Wake xx-xx-xx-xx-xx-xx 192.168.0.255
The portion xx-xx-xx-xx-xx-xx will be replaced by the MAC address of the NAS, which for example is able to decide the software of your own router. The rear portion corresponding to the IP address of the NAS, but the part was replaced after the third point by 255. Man saves. Txt file and now changes to the ending of the Explorer. Txt. Asked thereby obtaining a batch file. Of this batch file you created a shortcut and paste it into the Startup folder. Now, the PC is started automatically on the NAS wakes up from S5 state and is available in about one minute. If the PC is shut down again so the server switches after 10 seconds in the S5 mode.
