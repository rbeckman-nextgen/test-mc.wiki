1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [Upgrade Guides (Official)](11174701.html)

<span id="title-text"> Mirth Connect : Mirth Connect 2.0 to 2.1 Upgrade Guide </span>
=====================================================================================

Created by <span class="author"> Jacob Brauer</span>, last modified on
Apr 27, 2011

This guide is for upgrading your Mirth Connect 2.0.0 or 2.0.1
installation to Mirth Connect 2.1. If you are upgrading from Mirth
Connect 1.8, please follow the [Mirth Connect 1.8 to 2.0 Upgrade
Guide](Mirth-Connect-1.8-to-2.0-Upgrade-Guide_11174166.html). There are
a few steps that must be performed before upgrading to backup your
database and configuration properties.

Please read this!

<span class="aui-icon icon-warning">Icon</span>

It is important to follow all of the steps below, to ensure that you do
not lose any data. We recommend printing this guide as a reference
before starting the upgrade process.

<span class="aui-icon icon-hint">Icon</span>

From here on, $MIRTH\_HOME refers to the Mirth Connect installation
directory.

If you are using a Mirth Appliance...
=====================================

Congratulations! The upgrade process is done automatically when the
appliance is upgraded.

1. Before you upgrade
=====================

Certain libraries, properties, and configuration files will need to be
manually copied over. Copy them to a location outside of your existing
2.0 $MIRTH\_HOME directory before running the Mirth Connect 2.1
installer. Once Mirth Connect 2.1 is installed, follow the directions in
step 3, "After the upgrade".

1.  **Backup server configuration**: Before proceeding, it's important
    that you backup your existing server configuration. This can be done
    through the Mirth Connect Administrator under Settings. The server
    configuration includes channels, code templates, alerts, and global
    scripts. User accounts will not be backed up.
2.  **Application Data**: Create a backup of $MIRTH\_HOME/appdata
3.  **mirth.properties**: Create a backup of
    $MIRTH\_HOME/conf/mirth.properties
4.  **Custom Java libraries (JAR files)**: If you added custom
    libraries, back them up from $MIRTH\_HOME/custom-lib
5.  **Custom database drivers**: If you have added custom database
    drivers, make sure to back them up in the above step. You will also
    need to back up your additions to $MIRTH\_HOME/conf/dbdrivers.xml
6.  **Custom extensions**: Custom extensions will not be migrated during
    the upgrade. *Before upgrading, you should remove any extensions
    that did not come with the general Mirth Connect release.* If they
    are not removed, the extension folders may need to be manually
    removed in order to start the Mirth Connect 2.1 server. After
    upgrading, you will need to install an updated extension that is
    compatible with Mirth Connect 2.1.
7.  **Java JVM parameters**: If you have added any Java JVM parameters
    or changed any of the default heap size settings, create a backup of
    any $MIRTH\_HOME/\*.vmoptions files
8.  **Logger settings**: If you have made any changes to your logger
    settings, create a backup of $MIRTH\_HOME/conf/log4j.properties
9.  **CLI configuration**: If you have made any changes to the CLI
    configuration file, create a backup of
    $MIRTH\_HOME/conf/mirth-cli-config.properties

2. Upgrading
============

Make sure that you have exited and stopped the Mirth Connect
Administrator, Server Manager, and Server/Service before proceeding.

If you are using the embedded Derby database...
-----------------------------------------------

1.  Create a backup of the $MIRTH\_HOME/mirthdb
2.  Run and complete the Mirth Connect 2.1 installer, choosing the
    update option using the same installation directory.
3.  If you have chosen to install the Mirth Connect Service, stop it now
    using the Mirth Connect Server Manager.
4.  Rename the *mirthdb* directory in your installation directory to
    *mirthdb\_old*.
5.  Restore the backup of your previous mirthdb directory into the new
    Mirth Connect 2.1 installation directory.

If you are using an external database (ex. PostgreSQL, MySQL)...
----------------------------------------------------------------

1.  Create a backup of your database using your preferred database
    administration tool (ex.
    <a href="http://www.pgadmin.org" class="external-link">pgAdmin</a>,
    <a href="http://dev.mysql.com/doc/administrator/en/index.html" class="external-link">MySQL Administrator</a>).
2.  Create a copy of
    $MIRTH\_HOME/conf/*database*-SqlMapConfig.properties (ex.
    postgres-SqlMapConfig.properties, mysql-SqlMapConfig.properties),
    where *database* is the value of the property in
    $MIRTH\_HOME/conf/mirth.properties
3.  Run and complete the Mirth Connect 2.1 installer, choosing the
    update option using the same installation directory.
4.  If you have chosen to install the Mirth Connect Service, stop it now
    from the Mirth Connect Server Manager.
5.  The properties in your previous properties file have been renamed
    and relocated to mirth.properties. Using your old property values,
    edit $MIRTH\_HOME/conf/mirth.properties and set the database,
    database.url, database.username, and database.password properties.

3. After the upgrade
====================

If you are upgrading from 2.0.0 first do the following...
---------------------------------------------------------

1.  **Application Data**: Restore the directory to $MIRTH\_HOME
2.  **Custom Java libraries (JAR files)**: Restore your custom libraries
    to $MIRTH\_HOME/custom-lib

If you are upgrading from 2.0.0 or 2.0.1...
-------------------------------------------

1.  **mirth.properties**: Some of the property names have changed in
    2.1. Set any properties you changed in
    $MIRTH\_HOME/conf/mirth.properties manually.
    Database Connection Settings

    <span class="aui-icon icon-hint">Icon</span>
    As of 2.1, all database connection settings (URL, username,
    password) are set in the mirth.properties file. You will no longer
    need to edit the settings file for each database.

2.  **Custom database drivers**: Make sure you restored your custom
    database drivers in the above step, and restore your changes to
    $MIRTH\_HOME/conf/dbdrivers.xml
3.  **Java JVM parameters**: Restore the changes in your backed up
    \*.vmoptions files to the corresponding \*.vmoptions files
    $MIRTH\_HOME. Note that the file names have changed.
4.  **Logger settings**: Some of the log settings have changed in 2.1.
    Set any properties you changed in $MIRTH\_HOME/conf/log4j.properties
    manually.
5.  **CLI configuration**: Restore mirth-cli-config.properties to
    $MIRTH\_HOME/conf/
6.  **Start the server**
7.  **Custom extensions**: Install new versions of any custom extensions

Channel Statistics

<span class="aui-icon icon-warning">Icon</span>

If after upgrading the channel statistics for all channels are reset,
you probably didn't copy over your application data directory. Don't
worry, your message data has been preserved and is accessible through
the message browser. To restore your previous statistics, restore the
application data directory.

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
