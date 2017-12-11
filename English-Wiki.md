# Welcome to the nebackup wiki!

## Diagram:
![Diagram](https://raw.githubusercontent.com/jsamaniegog/nebackup/master/Esquema.png)

## Requirements:
* GLPI of course.
* A TFTP server (Make sure the service is started). You must activate the options that allow you to create directories in incoming requests, otherwise you must create the routes manually. Also the option that allows to overwrite existing files, otherwise you will get an error when the file already exists.
* Net-SNMP commands. (Installation on CentOS: **yum install net-snmp**)
* If you want download the files from Network Equipment page you must install tftp client on the GLPI server. (On CentOS: **yum install tftp**)
* Version >= 2.0.0: to make copies of HP Procurve switches you must install the telnet client on the GLPI server. (On CentOS: **yum install telnet**)

## Warnings:
* This plugin has only been tested on GLPI server with linux (specifically with CentOS 7).
* If you install tftp client and the tftp service is down you get a timeout, and the network equipment page will take time to load. If your server is not active it is best to delete the configuration of the corresponding entity.

## Steps to install:

1. Download [Last Release](/jsamaniegog/nebackup/releases/latest).
2. Uncompress folder and upload to GLPI server in the folder glpi/plugins/. Name the folder as "nebackup".
3. Go to plugins setup and press install and enable.
4. Click on the name of the plugin or in menu Setup > NEBackup (second option not works with GLPI version 0.90), and configure NEBackup with your preferences.
5. Go to entities page, select your entity and click on NEBackup tab, then type the name of your TFTP server, the community of your switches (SNMP Read Write Community String, example: private) and if it's recursive or not. Click add button to save.
6. Go to Automatic Actions and select nebackup task. Run it and check if the files are generated on the server.
7. Search a switch into GLPI that has copy, you will see at the bottom the link for download the file.

## Improvements since version 2.0.0:
* The new "Use FusionInventory SNMP Authentication" option allows setting the SNMP community per switch instead of per entity.
* Added support for HP Procurve switches via telnet. For configuration a new field has been added in the configuration of the entity or the SNMP authentication of FusionInventory is used if we have the option "Use SNMP authentication of FusionInventory" enabled. If the second option is chosen, the SNMP community will be used as the telnet password. Anyway the user used is admin.
* [2.1.3] Added option to select the different states for which the copy is made, besides the empty state that is always made.

## Notifications:
* Go to: Setup > Notifications > Notifications.
* Look for the notification: "NEBackup errors" and within this the "Recipients" tab.
* Find the required recipients and save changes.

## NOTES

NEBackup only saves a copy of switch configuration on a TFTP server, this file is overwritten on each copy, if you want a incremental backup and restore versions of the file, use a backup software over this files.
