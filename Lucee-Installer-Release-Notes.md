## Lucee 4.5.1.022 pl0
Lucee 4.5.1.022 pl0 was released July 16 2015

* [UPDATE] All: Updated Tomcat from version 7 to Tomcat 8.0.24
* [UPDATE] All: Updated the JRE from version 1.7 to 1.8.0_45
* [NEW] All: mod_cfml install is now optional and can be selected during the install process ([#44](https://github.com/utdream/CFML-Installers/issues/44))
* [FIX] All: Disable MessageBrokerServlet for increased security ([#68](https://github.com/utdream/CFML-Installers/issues/68))
* [FIX] All: Disable JAR scanning to boost startup times ([#65](https://github.com/utdream/CFML-Installers/issues/65))
* [FIX] All: service.bat attempts to use system JRE ([#64](https://github.com/utdream/CFML-Installers/issues/64))
* [FIX] All: Installer no longer tries to configure document root for default host in Windows/IIS installs. Instead, systems should rely on mod_cfml to handle configuration of hosts. ([#62](https://github.com/utdream/CFML-Installers/issues/62),[#60](https://github.com/utdream/CFML-Installers/issues/60))
* [FIX] All: shutdown method update in railo_ctl ([#61](https://github.com/utdream/CFML-Installers/issues/61))
* [FIX] Linux: Tomcat setenv.sh script now uses CATALINA_OPTS by default for improved shutdown memory performance ([#57](https://github.com/utdream/CFML-Installers/issues/57))

## Lucee 4.5.1.000 pl0
Lucee 4.5.1.000 pl0 was released February 19 2015

* [INIT] All: Initial Lucee Installer release from the Railo fork (jordan)