1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [Examples and Tutorials](Examples-and-Tutorials_4358196.html)

<span id="title-text"> Mirth Connect : Configuring a new server datasource </span>
==================================================================================

Created by <span class="author"> Gerald Bortis</span>, last modified by
<span class="editor"> Jacob Brauer</span> on Oct 08, 2013

<span class="aui-icon icon-hint">Icon</span>

This guide is applicable to Mirth Connect 1.x. Mirth Connect 2.x
contains some of the files mentioned in mirth-dbconf.jar, and Mirth
Connect 3.x requires additional changes to add a new server datasource.

 

There are several steps that need to be taken to add support for a new
database in Mirth.

**Step 1**: Add the DDL script. These reside in the
%MIRTH\_HOME%/conf/*database* directory with the filename
*database*-database.sql. This file is executed by iBATIS when Mirth
Connect is run for the first time only if the CONFIGURATION table is not
found. This means that you can skip this step by running the script to
create the tables using your preferred DB tool before starting the
server for the first time. The code for executing the script can be
found in DatabaseUtil.java\#executeScript.

The RDBMS is selected by setting the *database* property in the
%MIRTH\_HOME%/conf/mirth.properties file. Note that the value of that
property must match the subsequent references to *database*. Some
example values are *postgres* or *firebird*.

**Step 2**: Add the connection properties. This is in the
%MIRTH\_HOME%/conf/*database* directory in a file named
*database*-SqlMapConfig.properties. This includes a reference to the
driver for the database, the URL, and your credentials.

**Step 3**: Add the iBATIS scripts. These are in a new folder in the
%MIRTH\_HOME%/conf directory named *database*. You should copy the files
from an existing database and replace/modify the statements for your
RDBMS. Each statement is called by the Mirth Connect server.

**Step 4**: Add your JDBC driver jar file to the server's classpath by
placing it in the %MIRTH\_HOME%/custom-lib directory and restarting the
server.

Comments:
---------

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><span id="comment-11175173"></span>
<p>I'd like to add a practical step-by-step guide to changing the datasource to SQL Server 2008. It took me a while to gather all the information, so I figure it would be useful to others.</p>
<p><strong>How to configure Mirth to use SQL Server 2008</strong></p>
<p>1) Back up your Mirth Configuration, if one exists, by using <strong>Settings … Backup …</strong> from inside of the Mirth Client.<br />
2) Close the Mirth Client.<br />
3) Start SQL Server 2008 SSMS.<br />
4) Create a database called <strong>mirthdb</strong>.<br />
5) Add a user called <strong>mirthuser</strong> and choose a password.<br />
6) Give user <strong>Owner</strong> permissions for database.<br />
7) In SSMS, switch the database to the <strong>mirthdb</strong> database.<br />
8) Open the following file in Notepad:<br />
<strong>C:\Program Files\Mirth Connect\conf\sqlserver\sqlserver-database.sql</strong><br />
It is a SQL Script file.<br />
9) Copy the entire contents into a SQL query pane in SSMS.<br />
10) Execute the query.<br />
11) Execute this additional line of SQL:<br />
<strong>ALTER TABLE CODE_TEMPLATE ADD [<a href="/community/wiki/pages/createpage.action?spaceKey=mirth&amp;title=ID" class="createlink">ID</a>] [<a href="/community/wiki/pages/createpage.action?spaceKey=mirth&amp;title=int" class="createlink">int</a>] NULL</strong><br />
12) Stop the Mirth service.<br />
13) Change the database type from Derby to SQL Server.<br />
14) On the Server tab, change the Web Start Port to 8081.<br />
15) On the Database tab, the URL should be something like:<br />
<strong>jdbc:jtds:sqlserver://yoursqlserver2008name:1433/mirthdb</strong><br />
16) On the Database tab, add the user credentials that you created in step 5.<br />
17) Start the Mirth Service.<br />
18) Start the Mirth Client.<br />
19) Restore you Mirth Configuration, if you created a backup in step 1, by using <strong>Settings … Restore …</strong> from inside of the Mirth Client.<br />
20) Verify the all communication/data is restored.</p>
<p>If communication is not restored, you may want to check if TCP/IP is enabled in SQL Server.</p>
<p>Hope this proves useful to some!</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by nieszhw at Dec 28, 2010 06:26
</div></td>
</tr>
<tr class="even">
<td><span id="comment-12451842"></span>
<p>Very useful set of steps, Walter.  That saved me a lot of effort.</p>
<p>After following these steps I noticed that I was unable to save or restore my code templates.  In step 11, Shouldn't this read <strong>ALTER TABLE CODE_TEMPLATE ADD [<a href="/community/wiki/pages/createpage.action?spaceKey=mirth&amp;title=ID" class="createlink">ID</a>] varchar(36) NULL</strong>, as the Code Templates are saved with a GUID for the ID. (I would have suggested the uniqueidentifier data-type, but wanted to remain consistent with the other tables)</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by tricky at Mar 22, 2011 03:24
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-13893633"></span>
<p>I'm glad you found the steps useful.</p>
<p>I've not used the Code Templates feature to date, ... I think I came across the need to add the field and assumed the field was numeric because of some other table entries. But if you have found that using varchar(36) works, then I would say to use it.</p>
<p>It would probably be best for a Mirth developer to definitively comment, (or better yet, include the field in the script itself), but as is, it should work with varchar(36).</p>
<p>hwn</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by nieszhw at Oct 10, 2011 08:05
</div></td>
</tr>
<tr class="even">
<td><span id="comment-19204655"></span>
<p>Hi Walter</p>
<p>I just started working with Mirth Connect today. Everything is fine with your instructions until I get to step 8 <strong>C:\Program Files\Mirth Connect\conf\sqlserver\sqlserver-database.sql</strong>.  On my system, there is no SQL scripts located anywhere in the Mirth Folder. Is there  something else I need to install or download?</p>
<p> </p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by stevenandler at Aug 02, 2012 14:26
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-19693602"></span>
<p>I have the same proble, can someone tell me where to find <strong>C:\Program Files\Mirth Connect\conf\sqlserver\sqlserver-database.sql</strong> file?</p>
<p>I am running Mirth Connect Server 2.2.1.5861 64 bit version on windows 7 64bit.</p>
<p> </p>
<p>Thanks</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by prasannakris at Aug 13, 2012 13:57
</div></td>
</tr>
<tr class="even">
<td><span id="comment-19693603"></span>
<p>Never mind, by trial and error I figured out that that step is not needed anymore. Mirth creates the tables and everything needed after you restart the server. Very smart thing, I absolutely love Mirth !!</p>
<p> </p>
<p>Thanks</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by prasannakris at Aug 13, 2012 14:10
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-23987886"></span>
<p>HI,</p>
<p>i am currently working on mirth and have been trying to establish a connection between mirth and sql server 2008 and have found no success despite following all the methods given on this forum.kindly suggest me any procedure</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by ank007 at May 30, 2013 13:34
</div></td>
</tr>
</tbody>
</table>

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
