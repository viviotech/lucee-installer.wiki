## Lucee 5.3.6.061 pl0
Lucee 5.3.6.061 pl0 was released May 20, 2020

* [UPDATE] All: Updated Tomcat to version 9.0.35
* [UPDATE] All: Updated Java from AdoptOpenJDK (build 11.0.6+10) to AdoptOpenJDK (build 11.0.7+10)
* [FIX] All: The mod_cfml jar is no longer included if the user doesn't select it during install. This helps to simplify tomcat if mod_cfml is not being used. ([#105](https://github.com/viviotech/lucee-installer/issues/105))
* [FIX] All: The mod_cfml config in the Tomcat server.xml is now commented out if mod_cfml is not selected during install ([#104](https://github.com/viviotech/lucee-installer/issues/104))
* [FIX] Windows: Implemented updated service.bat for future implementation of service name customization ([#41](https://github.com/viviotech/lucee-installer/issues/41))

## Lucee 5.3.5.092 pl0
Lucee 5.3.5.092 pl0 was released May 7, 2020

* [UPDATE] All: Updated Tomcat to version 9.0.34

## Lucee 5.3.4.080 pl0
Lucee 5.3.4.080 pl1 was released Mar 4, 2020

* [UPDATE] All: Lucee update only.

## Lucee 5.3.4.077 pl1
Lucee 5.3.4.077 pl1 was released Feb 27, 2020

* [UPDATE] All: Updated Tomcat to version 9.0.31
* [UPDATE] Windows: Updated BonCode Connector from 1.0.36 to 1.0.41
* [FIX] Windows: Implemented GhostCat fix for AJP on for IIS installs ([#100](https://github.com/viviotech/lucee-installer/issues/100))

## Lucee 5.3.4.077 pl0
Lucee 5.3.4.077 pl0 was released Feb 11, 2020

* [UPDATE] All: Updated Tomcat to version 9.0.30
* [UPDATE] All: Updated Java from AdoptOpenJDK (build 11.0.4+11) to AdoptOpenJDK (build 11.0.6+10)

## Lucee 5.3.3.062 pl0
Lucee 5.3.3.062 pl0 was released Sep 17, 2019

* [UPDATE] All: Updated Tomcat to version 9.0.24
* [UPDATE] All: Updated Java from AdoptOpenJDK (build 11.0.3+7) to AdoptOpenJDK (build 11.0.4+11)
* [UPDATE] All: Updated mod_cfml from 1.1.09 to 1.1.11
* [FIX] All: mod_cfml now defaults to 307 response code instead of 302 in order to preserve HTTP POST data ([mod_cfml #26](https://github.com/viviotech/mod_cfml/issues/26))
* [FIX] All: HTTPOnly session cookies have been re-enabled. This setting was lost in a Tomcat update for a previous release. ([#23](https://github.com/viviotech/lucee-installer/issues/23))
* [FIX] AJP: a connection timeout has been added to the Tomcat AJP connector config ([#98](https://github.com/viviotech/lucee-installer/issues/98))

## Lucee 5.3.2.077 pl0
Lucee 5.3.2.077 pl0 was released May 28, 2019

* [UPDATE] All: Updated Tomcat to version 9.0.20
* [FIX] Linux: Shutdown process should now be cleaner ([#95](https://github.com/utdream/lucee-installer/issues/95))
* [FIX] Linux: lucee_ctl now waits 20s (was 10s) before forceful shutdown ([#96](https://github.com/utdream/lucee-installer/issues/96))

## Lucee 5.3.1.102 pl0
Lucee 5.3.1.102 pl0 was released May 6, 2019

* [UPDATE] All: Updated Tomcat to version 9.0.19
* [UPDATE] All: Updated Java from AdoptOpenJDK (build 11.0.2+9) to AdoptOpenJDK (build 11.0.3+7)
* [UPDATE] All: Updated mod_cfml tomcat valve jar from 1.1.05 to 1.1.09 ([mod_cfml #22](https://github.com/viviotech/mod_cfml/issues/22))

## Lucee 5.3.1.095 pl0
Lucee 5.3.1.095 pl0 was released March 18, 2019

* [UPDATE] All: Updated Tomcat to version 9.0.16
* [UPDATE] All: Updated Java from AdoptOpenJDK (build 11+28) to AdoptOpenJDK (build 11.0.2+9)

## Lucee 5.3.1.091 pl0
Lucee 5.3.1.091 pl0 was released December 20th, 2018

* [NEW] All: Added New Memory Settings Installer Settings to allow for custom initial memory config
* [UPDATE] All: Updated Tomcat to version 9.0.14
* [UPDATE] All: Updated Java from AdoptOpenJDK (build 1.8.0_192-b12) to AdoptOpenJDK (build 11+28)

## Lucee 5.2.9.031 pl1
Lucee 5.2.9.031 pl1 was released November 28th, 2018

* [UPDATE] All: Updated Java from Oracle JRE to AdoptOpenJDK (build 1.8.0_192-b12)
* [UPDATE] All: Discontinued support for 32-bit systems

## Lucee 5.2.9.031 pl0
Lucee 5.2.9.031 pl0 was released September 4th, 2018

* [UPDATE] All: Updated Tomcat to version 8.5.33

## Lucee 5.2.8.050 pl0
Lucee 5.2.8.050 pl0 was released August 7th, 2018

* [UPDATE] All: Updated the JRE to version 1.8.0_181
* [UPDATE] All: Updated Tomcat to version 8.5.32

## Lucee 5.2.7.063 pl0
Lucee 5.2.7.063 pl0 was released June 11th, 2018

* [UPDATE] All: Simple Lucee Jar Update

## Lucee 5.2.7.062 pl1
Lucee 5.2.7.062 pl1 was released May 18th, 2018

* [FIX] Windows: Installer Failing with "Error in xmlFileGet action" ([#91](https://github.com/viviotech/lucee-installer/issues/91))

## Lucee 5.2.7.062 pl0
Lucee 5.2.7.062 pl0 was released May 10th, 2018

* [UPDATE] All: Updated the JRE to version 1.8.0_172
* [UPDATE] All: Updated Tomcat to version 8.5.31
* [UPDATE] Windows: Updated the BonCode Connector from 1.0.27 to 1.0.36
* [FIX] Linux: the lucee_ctl scripts now have a root user check ([#46](https://github.com/utdream/lucee-installer/issues/46))

## Lucee 5.2.6.060 pl0
Lucee 5.2.6.060 pl0 was released March 19th, 2018

* [UPDATE] All: Updated Lucee core to address a regression

## Lucee 5.2.6.059 pl0
Lucee 5.2.6.059 pl0 was released March 5th, 2018

* [UPDATE] All: Updated the JRE to version 1.8.0_162
* [UPDATE] All: Updated Tomcat to version 8.5.28
* [UPDATE] All: Updated years indicated in license.txt to 2018

## Lucee 5.2.5.020 pl0
Lucee 5.2.5.020 pl0 was released December 26th, 2017

* [UPDATE] All: Updated the JRE to version 1.8.0_152
* [UPDATE] All: Updated Tomcat to version 8.5.24
* [FIX] All: Added warning message when installing to an existing directory. ([#86](https://github.com/utdream/lucee-installer/issues/86))
* [NEW] All: New web contexts will now use server admin password by default. ([#89](https://github.com/utdream/lucee-installer/issues/89))

## Lucee 5.2.4.037 pl0
Lucee 5.2.4.037 pl0 was released October 13th, 2017

* [UPDATE] All: Updated Lucee to latest monthly release.
* [UPDATE] All: Updated Tomcat to version 8.5.23
* [FIX] Linux: Removed .chart handler from default proxy config. ([#83](https://github.com/utdream/lucee-installer/issues/83))

## Lucee 5.2.3.035 pl0
Lucee 5.2.3.035 pl0 was released September 6th, 2017

* [UPDATE] All: Updated Lucee to latest monthly release.

## Lucee 5.2.2.071 pl0
Lucee 5.2.2.071 pl0 was released August 3rd, 2017

* [UPDATE] All: Updated the JRE to version 1.8.0_144
* [UPDATE] All: Updated Tomcat to version 8.5.16

## Lucee 5.1.4.019 pl0
Lucee 5.1.4.019 pl0 was released May 4th, 2017

* [UPDATE] All: Updated the JRE to version 1.8.0_131
* [UPDATE] All: Updated Tomcat to version 8.5.14

## Lucee 5.1.2.024 pl0
Lucee 5.1.2.024 pl0 was released March 6th, 2017

* [UPDATE] Windows: Installers do not properly detect Win10 & Win2016 ([#85](https://github.com/utdream/lucee-installer/issues/85))
* [UPDATE] Windows: Windows service scripts don't fail properly ([#84](https://github.com/utdream/lucee-installer/issues/84))

## Lucee 5.1.1.065 pl0
Lucee 5.1.1.065 pl0 was released February 9, 2017

* [UPDATE] All: Updated Tomcat to version 8.5.11
* [UPDATE] All: Updated the JRE to version 1.8.0_121

## Lucee 4.5.5.006 pl0
Lucee 4.5.5.006 pl0 was released February 9, 2017

* [UPDATE] All: Updated Tomcat to version 8.5.11
* [UPDATE] All: Updated the JRE to version 1.8.0_121

## Lucee 5.0.0.254 pl0
Lucee 5.0.0.254 pl0 was released September 29, 2016

* [UPDATE] All: Updated Tomcat to version 8.5.5
* [UPDATE] All: Updated the JRE to version 1.8.0_102

## Lucee 5.0.0.252 pl0
Lucee 5.0.0.252 pl0 was released May 20, 2016

* [UPDATE] All: Updated Tomcat from version 8.0.32 to version 8.0.35
* [UPDATE] All: Updated the JRE from version 1.8.0_74 to version 1.8.0_92
* [UPDATE] Windows: Updated the BonCode Connector to version 1.0.27
* [UPDATE] All: Updated copyright notifications for 2016 ([#81](https://github.com/utdream/lucee-installer/issues/81))
* [FIX] All: Removed 'railopass' parameter from unattended mode ([#76](https://github.com/utdream/lucee-installer/issues/76))
* [FIX] All: Updated and corrected links on the Lucee Welcome Page ([#78](https://github.com/utdream/lucee-installer/issues/78))
* [FIX] All: Remove superfluous mod_proxy config ([#80](https://github.com/utdream/lucee-installer/issues/80))

## Lucee 5.0.0.178-BETA pl0
Lucee 5.0.0.178-BETA pl0 was never officially released.

* [UPDATE] All: Updated Tomcat from version 8.0.28 to version 8.0.32
* [UPDATE] All: Updated the JRE from version 1.8.0_66 to version 1.8.0_74
* [FIX] Linux: Corrected for system detection function for Amazon Linux in install_mod_cfml.sh script ([#74](https://github.com/utdream/lucee-installer/issues/74))

## Lucee 4.5.2.018 pl0
Lucee 4.5.2.018 pl0 was released November 10, 2015

* [UPDATE] All: Updated Tomcat from version 8.0.24 to version 8.0.28
* [UPDATE] All: Updated the JRE from version 1.8.0_45 to version 1.8.0_66
* [UPDATE] All: Updated the mod_cfml valve component from version 1.1.04 to version 1.1.05
* [FIX] Linux: Removed irrelevant memory setting from Tomcat setenv.sh file. ([#75](https://github.com/utdream/lucee-installer/issues/75))

## Lucee 4.5.1.022 pl1
Lucee 4.5.1.022 pl1 was released July 29 2015

* [FIX] All: References to Railo have been completely removed from the tomcat web.xml file. ([#69](https://github.com/utdream/lucee-installer/issues/69))
* [FIX] All: Superflous and confusing 'localhost' host entry has been removed from the tomcat server.xml file. ([#70](https://github.com/utdream/lucee-installer/issues/70))
* [FIX] Linux: Typos and errors in the mod_cfml install and uninstall scripts have been corrected ([#71](https://github.com/utdream/lucee-installer/issues/71),[#72](https://github.com/utdream/lucee-installer/issues/72))

## Lucee 4.5.1.022 pl0
Lucee 4.5.1.022 pl0 was released July 16 2015

* [UPDATE] All: Updated Tomcat from version 7 to Tomcat 8.0.24
* [UPDATE] All: Updated the JRE from version 1.7 to 1.8.0_45
* [NEW] All: mod_cfml install is now optional and can be selected during the install process ([#44](https://github.com/utdream/lucee-installer/issues/44))
* [FIX] All: Disable MessageBrokerServlet for increased security ([#68](https://github.com/utdream/lucee-installer/issues/68))
* [FIX] All: Disable JAR scanning to boost startup times ([#65](https://github.com/utdream/lucee-installer/issues/65))
* [FIX] All: service.bat attempts to use system JRE ([#64](https://github.com/utdream/lucee-installer/issues/64))
* [FIX] All: Installer no longer tries to configure document root for default host in Windows/IIS installs. Instead, systems should rely on mod_cfml to handle configuration of hosts. ([#62](https://github.com/utdream/lucee-installer/issues/62),[#60](https://github.com/utdream/lucee-installer/issues/60))
* [FIX] All: shutdown method update in railo_ctl ([#61](https://github.com/utdream/lucee-installer/issues/61))
* [FIX] Linux: Tomcat setenv.sh script now uses CATALINA_OPTS by default for improved shutdown memory performance ([#57](https://github.com/utdream/lucee-installer/issues/57))

## Lucee 4.5.1.000 pl0
Lucee 4.5.1.000 pl0 was released February 19 2015

* [INIT] All: Initial Lucee Installer release from the Railo fork (jordan)