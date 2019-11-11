1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [Examples and Tutorials](Examples-and-Tutorials_4358196.html)

<span id="title-text"> Mirth Connect : Installing and configuring MS SQL Server 2008 </span>
============================================================================================

Created by <span class="author"> Adrian Galvan</span>, last modified on
Mar 08, 2013

### Installation

<span class="aui-icon icon-hint">Icon</span>

Before you proceed make sure you sure your system is up to date (Windows
Update) and that you have the most recent version of the .NET framework
(<a href="http://www.microsoft.com/net/download" class="external-link">http://www.microsoft.com/net/download</a>)

Download and install **SQL Server 2008 R2 Express with Tools **<span
style="color: rgb(79,79,79);">from the Microsoft Download Center.</span>

<span
style="color: rgb(79,79,79);"><a href="http://www.microsoft.com/en-us/download/details.aspx?id=30438" class="external-link">http://www.microsoft.com/en-us/download/details.aspx?id=30438</a></span>

During the install keep hitting continue, all the default settings are
the preferred ones.

### Configuration

Open **Microsoft SQL Server Management Studio** and connect using
your *Windows Authentication*

<img src="assets/images/22381818/22642721.png?effects=drop-shadow" class="confluence-embedded-image" />

In the *Object Explorer* on the left navigate to *Security \> Logins*,
then right click on the *Logins* folder and select *New Login...*

<img src="assets/images/22381818/22642722.png?effects=drop-shadow" class="confluence-embedded-image" />

Create your user under *General* and select *SQL Server Authentication*

<img src="assets/images/22381818/22642723.png?effects=drop-shadow" class="confluence-embedded-image" />

Under *Server Roles* make sure you set this new user to be a *sysadmin*

<img src="assets/images/22381818/22642725.png?effects=drop-shadow" class="confluence-embedded-image" />

In the *Object Explorer* right click on the *Database* folder and
select *New Database...*

<img src="assets/images/22381818/22642726.png?effects=drop-shadow" class="confluence-embedded-image" />

Create your new database in the *General* page

<img src="assets/images/22381818/22642727.png?effects=drop-shadow" class="confluence-embedded-image" />

Right click on the server and select *Properties*

<img src="assets/images/22381818/22642728.png?effects=drop-shadow" class="confluence-embedded-image" />

Under *Security* select *SQL Server and Windows Authentication mode*

<img src="assets/images/22381818/22642729.png?effects=drop-shadow" class="confluence-embedded-image" />

Open the **SQL Server Configuration Manager** and navigate to *SQL
Server Network Configuration \> Protocols for (your server name) \>
TCP/IP*.

Set the status to enable if hasn't been enabled yet.

Right click on *TCP/IP* and navigate to the *IP Addresses* tab.

Blank out the *TCP Dynamic Ports *field under *IPAll* and set *TCP
Port* to the default value of 1433.

<img src="assets/images/22381818/22642730.png?effects=drop-shadow" class="confluence-embedded-image" />

Under *SQL Server Services* right click on *SQL Server (your server)* to
restart the server and have these changes take effect.

<img src="assets/images/22381818/22642731.png?effects=drop-shadow" class="confluence-embedded-image" />

When connecting to this database use the
URL: *jdbc:jtds:sqlserver://(hostname):1433/(database)*

<img src="assets/images/22381818/22642732.png?effects=drop-shadow" class="confluence-embedded-image" />

 

Attachments:
------------

<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_082358.png](attachments/22381818/22642721.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_082925.png](attachments/22381818/22642722.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_083432.png](attachments/22381818/22642724.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_083432.png](attachments/22381818/22642723.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_083448.png](attachments/22381818/22642725.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_085626.png](attachments/22381818/22642726.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_083600.png](attachments/22381818/22642727.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_083713.png](attachments/22381818/22642728.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_084811.png](attachments/22381818/22642729.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_083933.png](attachments/22381818/22642730.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_084859.png](attachments/22381818/22642731.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2013-03-08\_085026.png](attachments/22381818/22642732.png)
(image/png)  

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
