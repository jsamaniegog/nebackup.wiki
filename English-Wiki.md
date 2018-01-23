# Welcome to the nebackup wiki!

## Diagram:
![Diagram](https://raw.githubusercontent.com/jsamaniegog/nebackup/master/Esquema.png)

## Requirements:
* GLPI of course.
* A TFTP server (Make sure the service is started). You must activate the options that allow you to create directories in incoming requests, otherwise you must create the routes manually. Also the option that allows to overwrite existing files, otherwise you will get an error when the file already exists. From version 2.2.0 you can choose other protocols such as: FTP, SFTP, SCP or RCP (see [Additional configurations according to protocol](https://github.com/jsamaniegog/nebackup/wiki/English-Wiki#additional-configurations-according-to-protocol)).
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

## Upgrades:
* [2.0.0] The new "Use FusionInventory SNMP Authentication" option allows setting the SNMP community per switch instead of per entity.
* [2.0.0] Added support for HP Procurve switches via telnet. For configuration a new field has been added in the configuration of the entity or the SNMP authentication of FusionInventory is used if we have the option "Use SNMP authentication of FusionInventory" enabled. If the second option is chosen, the SNMP community will be used as the telnet password. Anyway the user used is admin.
* [2.1.3] Added option to select the different states for which the copy is made, besides the empty state that is always made.
* [2.2.0] Ability to select other protocols such as: ftp, sftp, scp and rcp.
* [2.2.0] Telnet username and password for HP Procurve configurable at entity level and network equipment level.

## Notifications:
* Go to: Setup > Notifications > Notifications.
* Look for the notification: "NEBackup errors" and within this the "Recipients" tab.
* Find the required recipients and save changes.

## Additional configurations according to protocol:
* For tftp:
   - No user or password required.

* For ftp:
   - Necessary username and password.
   - You need to create the folder structure on the server if you do not activate the option "Create directories".

* For scp, sftp:
   - Necessary username and password.
   - Need to copy id_rsa.pub of GLPI in authorized_keys of the server to download files.
   - You need to create the folder structure on the server if you do not activate the option "Create directories".

* For rcp:
   - Necessary user, password not necessary.
   - Add GLPI host and apache user to .rhosts file.
   - [PENDING TO CHECK] For some reason the tests performed give an error when you specify the route and it is necessary to modify the configuration parameter "Root path on the server" to white to save the file without directory.
   - You need to create the folder structure on the server if you do not activate the option "Create directories".

## NOTES
* NEBackup only saves a copy of switch configuration on a TFTP server, this file is overwritten on each copy, if you want a incremental backup and restore versions of the file, use a backup software over this files.
* HP Procurve is only supported via TFTP, therefore if you have a heterogeneous infrastructure with Cisco and HP you need to use a TFTP server because you can not configure protocols and servers depending on the manufacturer.