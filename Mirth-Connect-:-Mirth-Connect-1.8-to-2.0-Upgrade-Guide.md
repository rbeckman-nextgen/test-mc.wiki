1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [Upgrade Guides (Official)](11174701.html)

<span id="title-text"> Mirth Connect : Mirth Connect 1.8 to 2.0 Upgrade Guide </span>
=====================================================================================

Created by <span class="author"> Gerald Bortis</span>, last modified by
<span class="editor"> Jacob Brauer</span> on Jan 18, 2012

Welcome to Mirth Connect 2.0! For the most part, the upgrade process
from 1.8.x is managed by Mirth Connect on startup (for example, updating
of channel properties). However, there are a few steps that must be
performed before upgrading to tell Mirth Connect where your database is,
as well as some minor changes to some of the updated connectors. To
upgrade your existing 1.8.2 installation to 2.0, please follow this
simple guide.

Please read this!

<span class="aui-icon icon-warning">Icon</span>

It is important to follow all of the steps below, to ensure that you do
not lose any data. We recommend printing this guide as a reference
before starting the upgrade process.

Mirth Connect 2.0 now requires Java 1.6 or higher.

<span class="aui-icon icon-hint">Icon</span>

From here on, $MIRTH\_HOME refers to the Mirth Connect installation
directory.

If you are using a Mirth Appliance...
=====================================

Congratulations! Most of the upgrade process is done automatically when
the appliance is upgraded. You may however need to update some of your
channels. You will be notified before the upgrade of any channels that
may require changes, which can be found in the [Channel
updates](Mirth-Connect-1.8-to-2.0-Upgrade-Guide_11174166.html) section.

1. Before you upgrade
=====================

Certain libraries, properties, and configuration files will need to be
manually copied over. Copy them to a location outside of your existing
1.8.x $MIRTH\_HOME directory before uninstalling Mirth Connect 1.8.x.
Once Mirth Connect 2.0 is installed, follow the directions in step 3,
"After the upgrade".

1.  **Backup server configuration**: Before proceeding, it's important
    that you backup your existing server configuration. This can be done
    through the Mirth Connect Administrator under Settings. The server
    configuration includes channels, code templates, alerts, and global
    scripts. User accounts will not be backed up.
2.  **server.id**: Create a backup of $MIRTH\_HOME/server.id
3.  **server.properties**: Create a backup of
    $MIRTH\_HOME/server.properties
4.  **Message Pruner settings**: Make note of your current Message
    Pruner settings in the Plugins view of the Mirth Connect
    Administrator. These will not be migrated during the upgrade
5.  **Custom Java libraries (JAR files)**: If you added custom
    libraries, back them up from $MIRTH\_HOME/lib/custom
6.  **Custom database drivers**: If you have added custom database
    drivers, make sure to back them up in the above step. You will also
    need to back up your additions to
    $MIRTH\_HOME/conf/custom/dbdrivers.xml
7.  **Custom extensions**: Custom extensions will not be migrated during
    the upgrade. You will need to install an updated extension that is
    compatible with Mirth Connect 2.0
8.  **Java JVM parameters**: If you have added any Java JVM parameters
    (wrapper.java.additional.1 property) or changed any of the default
    heap size settings in the $MIRTH\_HOME/conf/wrapper.conf file, make
    note of these.
9.  **Logger settings**: Make note of any changes you may have made to
    $MIRTH\_HOME/conf/log4j.properties

2. Upgrading
============

Make sure that you have exited and stopped the Mirth Connect
Administrator, Server Manager, and Server/Service before proceeding.

If you are using the embedded Derby database...
-----------------------------------------------

1.  Create a backup of the $MIRTH\_HOME/mirthdb
2.  Run the Mirth Connect 1.8.x uninstaller. Make sure to remove the
    Mirth directory if it was not deleted.
3.  Run the Mirth Connect 2.0 installer.
4.  If you have chosen to install the Mirth Connect Service, stop it now
    using the Mirth Connect Server Manager.
5.  Rename the *mirthdb* directory in your installation directory to
    *mirthdb\_old*.
6.  Restore the backup of your previous mirthdb directory into the new
    Mirth Connect 2.0 installation directory.

If you are using an external database (ex. PostgreSQL, MySQL)...
----------------------------------------------------------------

1.  Create a backup of your database using your preferred database
    administration tool (ex.
    <a href="http://www.pgadmin.org" class="external-link">pgAdmin</a>,
    <a href="http://dev.mysql.com/doc/administrator/en/index.html" class="external-link">MySQL Administrator</a>).
2.  Make note of the value of the *database* property in
    $MIRTH\_HOME/conf/mirth.properties, and create a copy of
    $MIRTH\_HOME/conf/*database*-SqlMapConfig.properties (ex.
    postgres-SqlMapConfig.properties, mysql-SqlMapConfig.properties).
3.  Run the Mirth Connect 1.8.x uninstaller. Make sure to remove the
    Mirth directory if it was not deleted.
4.  Run the Mirth Connect 2.0 installer.
5.  If you have chosen to install the Mirth Connect Service, stop it now
    from the Mirth Connect Server Manager.
6.  Restore the previous properties file to
    $MIRTH\_HOME/conf/*database*, replacing the existing file.

3. After the upgrade
====================

1.  **server.id**: Restore the file to $MIRTH\_HOME/appdata (this
    location is the default and is specified during the installation
    process)
2.  **server.properties**: Restore the file to $MIRTH\_HOME. Note that
    the properties from this file will be restored on server startup and
    the file will be removed. If the file cannot be removed, stop the
    server and remove it manually.
3.  **Custom Java libraries (JAR files)**: Restore your custom libraries
    to $MIRTH\_HOME/custom-lib
4.  **Custom database drivers**: Make sure you restored your custom
    database drivers in the above step, and restore your changes to
    $MIRTH\_HOME/conf/dbdrivers.xml. Note that a *selectLimit* attribute
    has been added for each driver. This is used to improve performance
    when retriving the database metadata (table and column names) from
    the connector panel. It is optional and can be set to an empty
    value.
5.  **Java JVM parameters**: Add any Java JVM parameters that were in
    $MIRTH\_HOME/conf/wrapper.conf to the
    mirthconnect\_service.vmoptions (if using the service) or Mirth
    Connect.vmoptions (if using the stand-alone server) file, one
    property per line. For example:
    ``` theme:
    -Xmx512m
    -Dyour.property.name=value
    ```

6.  **Logger settings**: Restore any changes to
    $MIRTH\_HOME/conf/log4j.properties. Note that the file has been
    reorganized and some entries have been removed since Mirth Connect
    1.8.2.
7.  **Start the server**: This will upgrade the database table structure
    with any new tables and columns.
    <span class="aui-icon icon-hint">Icon</span>
    If you are starting the server with the Mirth Connect Server Manager
    you may get an error stating the Mirth Connect Service could not be
    started. This might happen if the server took too long to startup
    while migrating the database. You can safely ignore the error if
    there are no errors in the mirth.log file and you can successfully
    login to the Mirth Connect Administrator.

8.  **Custom extensions**: Install new versions of any custom extensions
9.  **Message Pruner settings**: Reconfigure the message pruner with
    your previous settings in the Plugins view of the Mirth Connect
    Administrator

Channel Statistics

<span class="aui-icon icon-warning">Icon</span>

If after upgrading the channel statistics for all channels are reset,
you probably didn't copy over your server.id file. Don't worry, your
message data has been preserved and is accessible through the message
browser. To restore your previous statistics, restore the server.id
file.

<span id="MirthConnect1.8to2.0UpgradeGuide-channels"
class="confluence-anchor-link"></span>

Channel updates
===============

These are changes to channels that are not done automatically during the
upgrade process. Only channels with certain connectors or deprecated
code references are affected by these updates.

Upgrading your HTTP connectors
------------------------------

The HTTP connector (both the listener and sender) has been rewritten for
Mirth Connect 2.0 to provide new features and to be more compatible with
the HTTP and REST standards. Most of the properties are automatically
upgraded as part of the channel migration on server startup, but there
are some changes that must be made manually.

### HTTP Listener

1.  In channel scripts (transformers and scripts) references to channel
    variables must be changed from msg\['Variable'\] to
    msg\['Parameters'\]\['Variable'\]. This also requires you to enable
    the *Headers, Query, and Body* option.
2.  References to the message payload must been changed from
    msg\['$payload'\] to msg\['Content'\].
3.  The *Append Payload Variable* has been renamed to *Headers, Query,
    and Body*. This should be checked if you need the header information
    included as part of your message, which will be wrapped in XML.
    Otherwise, the message content will be the body of the message only.
4.  Rename any references from msg\['$payload'\] to msg\['Content'\].

### HTTP Sender

1.  If you are using POST or PUT, and you did not previously define a
    $payload variable, your channel will be disabled until you fill in
    the *Content* text field.

Upgrading your SOAP (Web Service) connectors
--------------------------------------------

The SOAP connector (both the listener and sender) has been rewritten for
Mirth Connect 2.0 using JAX-WS to provide new features and to be more
compatible with web service standards. It has also been renamed to the
Web Service connector. Most of the properties are automatically upgraded
as part of the channel migration on server startup, but there are some
changes that must be made manually.

### Web Service Listener

1.  This connector should be upgraded automatically, but there are some
    new features you should take note of, like the ability to host your
    own web service and HTTP authentication.
2.  Clients invoking the default accept message web service method will
    need to update the envelope they are sending to work with the new
    Web Service Listener. If you are sending to this listener with Mirth
    Connect, simply regenerate your envelope and repopulate the
    argument. If you need to manually change your envelope, you can find
    the new default below:
    ``` theme:
    <soapenv:Envelope xmlns:ns="http://ws.connectors.connect.mirth.com/" xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
      <soapenv:Header/>
      <soapenv:Body>
        <ns:acceptMessage>
          <arg0>? (string)</arg0>
        </ns:acceptMessage>
      </soapenv:Body>
    </soapenv:Envelope>
    ```

### Web Service Sender

1.  If you have a SOAP Sender, settings like your WSDL URL and SOAP
    Envelope will be migrated, but your channel will be disabled.
2.  Edit your destination and click the *Get Operations* button. This
    should populate your *Service* and *Port* fields. Note that these
    fields can also be edited manually.
3.  The *SOAP Action* field can be entered manually, if required. Its
    value will be placed in the HTTP request header as the *SOAPAction*
    field. This was always sent in 1.8.2, so it might be required for
    some web services.
    <a href="http://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383528" class="external-link">See this</a>
    for more information.

<span id="MirthConnect1.8to2.0UpgradeGuide-deprecatedCode"
class="confluence-anchor-link"></span>

Important channel code changes
------------------------------

Several Mirth Connect reference methods have been deprecated in Mirth
Connect 2.0. If you are using any of them your channels should continue
to work, but you will see an error message in the log every time they
are called. You should update your calls to them as soon as possible,
before they are removed completely (currently planned for 2.2).

``` theme:
1.8:
ChannelController.getInstance().getChannelName(channelId)

2.0:
ChannelController.getInstance().getDeployedChannelById(channelId).getName()
```

``` theme:
1.8:
ChannelController.getInstance().getChannelId(channelName)

2.0:
ChannelController.getInstance().getDeployedChannelByName(channelName).getId()
```

``` theme:
1.8:
router.routeMessage(channelName, message, useQueue, synchronised)

2.0:
router.routeMessage(channelName, message, useQueue)
```

``` theme:
1.8:
router.routeMessageByChannelId(channelId, message, useQueue, synchronised)

2.0:
router.routeMessageByChannelId(channelId, message, useQueue)
```

``` theme:
1.8:
Entities.getInstance()

2.0:
XmlUtil
```

``` theme:
1.8:
${encoder.encode()}

2.0:
${XmlUtil.encode()}
```

``` theme:
1.8:
SerializerFactory.getHL7Serializer()  // Used the strict parser by default

2.0:
SerializerFactory.getHL7Serializer(true, false, false)  // First parameter enables the strict parser
```

Troubleshooting
===============

If you are importing channels that have been exported from Mirth Connect
2.0 RC2, you must manually modify the channel XML and change the
following elements:

``` theme:
2.0 RC2:
<inboundTemplate>
<outboundTemplate>

2.0:
<inboundTemplate encoding="base64">
<outboundTemplate encoding="base64">
```

If you do not modify these elements, your inbound and outbound templates
will be the Base64 encoded template from the original channel.

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
