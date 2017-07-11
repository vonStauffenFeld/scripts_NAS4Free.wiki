Welcome to the scripts_NAS4Free wiki!

This wiki contains some additional information not contained in the README or in the RELEASE_NOTES file.
This version is based on fritz-hh's one ([here](https://github.com/fritz-hh/scripts_NAS4Free/wiki)).

Before starting to read this wiki, please read the README file here: [README](https://github.com/vonStauffenFeld/scripts_NAS4Free/blob/v2.x/README.md)

## Download

- Download the released version of the scripts here: [tags](https://github.com/vonStauffenFeld/scripts_NAS4Free/tags)
    - It is recommanded NOT to download the latest status of the source code, but rather the released versions
    - Please only use the stable version in a productive environment. It is recommanded NOT to use the beta versions and release candidates (rc) in a productive environment.

## Installation

- Copy the zip (or tar.gz) archive in any folder of your NAS
    - You can use any PERSISTENT folder of your NAS (I.e. in case you use the embedded version of NAS4Free, the folder should be located on one of your data disks)
- Unzip the archive
- Make sure that each respective script has the execute flags set 
- Create a temporary folder
    - this folder is used by the scripts to store some temporary file required during processing 
    - You can create the folder in any PERSISTENT folder of your NAS (In case you use the embedded version of NAS4Free, the folder should be located on one of your data disks)
    - the easiest solution is to create a sub-folder called "tmp" in your script folder
- Create a log folder (You can create the folder in any PERSISTENT folder of your NAS)
    - This folder will contain information, warning and error messages
    - You can create the folder in any PERSISTENT folder of your NAS (In case you use the embedded version of NAS4Free, the folder should be located on one of your data disks)
    - the easiest solution is to create a sub-folder called "log" in your script folder
- Update the config.sh file in order to:
    - Specify the path to the log folder
    - Specify the path to the tmp folder
    - The email address used by the script to send notification
    - The email address of the NAS administration that should receive the notification

```shell
# Mail configuration
################################################

CFG_MAIL_FROM="nas@isp.com"	# Enter the mail address of the NAS here (should be the same address than in NAS GUI: System|Advanced|Email)
CFG_MAIL_TO="admin@isp.com"	# Enter the email of the NAS administrator here

# Paths to log folder, temp folder...
#
# ATTENTION: 	THESE FOLDERS MUST EXIST !!!
# 		IF THEY DON'T, PLEASE CREATE THEM
################################################

CFG_TMP_FOLDER="./tmp"		# Folder used to write temporary file
CFG_LOG_FOLDER="./log"		# Folder containing all log files 
```

_Attention: Do not edit the file under windows with Notepad, Wordpad or similar tools, it would make the file unusable on NAS4Free as these software use other conventions for line breaks._

## Configure NAS4Free to allow notification emails

To allow the script to send notification emails to the NAS administrator, you need to configure NAS4Free so that it can send emails using the address specified in the previous section.

Therefore fill in the fields in the following section of the NAS4Free web interface: System|Advanced|Email

![test](https://github.com/fritz-hh/scripts_NAS4Free/wiki/images/Home/Email.PNG)

## Configure NAS4Free for automated execution

Before setting up the periodic tasks, I recommand to run the script at least once from the command line to check that everything works fine.

### Setup NAS to sleep and wake up automatically (manageAcpi.sh and acpiStats.sh)

[Tutorial](https://github.com/fritz-hh/scripts_NAS4Free/wiki/01-Setup-Sleep-and-Wake-up)

### Setup NAS for regular for health monitoring, ZFS snapshot and ZFS replication (backup)

This section provides hints to setup checkTemp.sh, checkSpace.sh, checkPools.sh, scrubPools.sh, manageSnapshots.sh, backupData.sh

[Tutorial](https://github.com/fritz-hh/scripts_NAS4Free/wiki/02-Setup-Monitoring,-Snapshots-and-Backups)

### Setup NAS to send a regular report from the log file (reportFromLogs.sh)

[Tutorial](https://github.com/fritz-hh/scripts_NAS4Free/wiki/03-Setup-Report-from-Logs)

## Congratulations

That's all. Enjoy the scripts!
