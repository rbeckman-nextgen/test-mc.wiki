1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [Development (Official)](11174703.html)

<span id="title-text"> Mirth Connect : Developing Mirth Connect in Eclipse </span>
==================================================================================

Created by <span class="author"> Gerald Bortis</span>, last modified by
<span class="editor"> Nick Rupley</span> on Jun 01, 2016

Introduction
------------

Mirth Connect consists of six related projects: server, donkey, client
(Administrator), manager (Server Manager), command (CLI), and webadmin
(Web Dashboard). This article describes how to checkout the source for
these projects into Eclipse.

Prerequisites
-------------

-   <a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html" class="external-link">Oracle Java JDK 1.7</a>
-   <a href="http://www.eclipse.org/downloads/" class="external-link">Eclipse IDE for Java Developers</a>
-   <a href="http://subclipse.tigris.org/" class="external-link">Subclipse 1.8.x</a>
-   <a href="http://ant.apache.org/" class="external-link">Apache Ant 1.8.2 or later (usually included with Eclipse)</a>

Instructions
------------

1.  From Eclipse, go to File \> New \> Other... \> SVN \> Checkout
    Projects from SVN.
2.  Create a new repository location with
    "<a href="https://svn.mirthcorp.com/connect/" class="external-link">https://svn.mirthcorp.com/connect/</a>".
3.  Select the *trunk/server* directory and click Finish.
4.  Repeat the above steps with the *client*, *command*, *manager*,
    *donkey*, and *webadmin* directories under trunk.
5.  You should now have six separate projects in Eclipse named Client,
    Command, Manager, Donkey, WebAdmin, and Server. You will notice that
    several of the projects have build errors. This is because you need
    to run an initial build that will copy artifacts across projects.
6.  Open the Ant view (Window -\> Show View -\> Ant), and drag
    mirth-build.xml into the view.
7.  Double-click the mirth-connect Ant task to execute the default
    "build" target.

    <span class="aui-icon icon-problem">Icon</span>
    Note that if you need the embedded Derby database to be recreated
    because of any changes in the trunk code, you should delete the
    mirthdb directory in appdata.

8.  When the build completes, refresh and clean the Client, Command,
    Manager, Donkey, WebAdmin, and Server projects.
9.  Under the Run button you should have four new run configurations for
    each project. Select the Mirth Connect Server. Once you see the
    splash screen appear in your console, you can start the Mirth
    Connect Client.

Comments:
---------

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><span id="comment-19695051"></span>
<p>Repository has changed to <a href="https://svn.mirthcorp.com/connect" class="external-link">https://svn.mirthcorp.com/connect</a></p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by satyam at Aug 31, 2012 02:24
</div></td>
</tr>
<tr class="even">
<td><span id="comment-20287587"></span>
<p>Jacob, Thanks for the update. I was not 100% sure if me, as a newbie, was doing it right.</p>
<p> </p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by ensing at Oct 29, 2012 16:25
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-25956589"></span>
<p>hi Jacob,</p>
<p>I have installed a distribution of Mirth 3.</p>
<p>I extracted the mirth-client.jar from under client-lib folder.</p>
<p>I have also downloaded the mirth 3 source from SVN/tags/3.0.0 have tried to change few things in the ui/file LoginPanel.java/form underclient/ui.</p>
<p>I have compliled the file successfully and picked up the classes and have replaced the class files back into extracted mirth-client.jar into its respective folder.</p>
<p>I removed all files under META-INF except manifest.mf</p>
<p>I edited the file mafest.mf and deleted all signatures keeping the class names intact.</p>
<p>Then I repackaged into mirth-client.jar.</p>
<p>Then I signed it using the keystore which I got under the source code under server/keystore.jks</p>
<p>I replaced the original mirth-client.jar into the distribution with the new mirth-client.jar undet client-lib folder.</p>
<p>Now, when I try to run the client I get this error -</p>
<p>"jar resources in jnlp file are not signed by the same certificate"</p>
<p>I dont know exactly what would be the better way of getting around this error. Please help</p>
<p>Souvick</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by souvicks at Nov 15, 2013 06:59
</div></td>
</tr>
<tr class="even">
<td><span id="comment-31761934"></span>
<p>Step 4 – What about generator and simplesender? I see those on the svn server but they are not mentioned in the instructions.</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by dmooney at Oct 27, 2014 13:42
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-33164567"></span>
<p>I tried building Mirth Connect using Ant from the command line.  But that failed with the following error message:</p>
<p><span style="color: rgb(68,75,80);">jspc:</span></p>
<p><br />
<span style="color: rgb(68,75,80);">BUILD FAILED</span><br />
<span style="color: rgb(68,75,80);">C:\users\cvanvranken\Documents\Github\mirth-3.1.1\trunk\server\mirth-build.xml:30: The following error occurred while executing this line:</span><br />
<br />
<span style="color: rgb(68,75,80);">C:\users\cvanvranken\Documents\Github\mirth-3.1.1\trunk\webadmin\build.xml:47: jasper2 doesn't support the "addWebXmlMappings" attribute<br />
<br />
I submitted a support ticket and was told I should build inside of Eclipse with the Ant View</span></p>
<ul>
<li>After Importing Mirth Connect Projects into Eclipse</li>
<li>Open the Ant view within Eclipse, and drag mirth-build.xml into the Ant view. Next double click on it (the "mirth-connect" item at root of the tree) to start building the project.</li>
</ul>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by cvanvranken at Mar 19, 2015 13:06
</div></td>
</tr>
<tr class="even">
<td><span id="comment-33164898"></span>
<p>Enter keystore passphrase ? Wath's the key?</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by w123012306 at Apr 02, 2015 01:43
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-33882291"></span>
<p>Since version 3.2, JDK 7 needs to be used to compile MC</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by daniel at May 01, 2015 06:20
</div></td>
</tr>
<tr class="even">
<td><span id="comment-34379172"></span>
<p>Checking out with JDK 8 and Eclipse Mars found I had to add this setting in eclipse.ini to allow it to be checked out from SVN repo:<br />
<br />
</p>
<pre><code>-Djsse.enableSNIExtension=false</code></pre>
<p> </p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by fparth at Aug 12, 2016 10:08
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-35553481"></span>
<p>trunk now needs JDK 8 to compile, e.g. with the use of lambda expressions in:</p>
<p>com.mirth.connect.client.ui.components.tag.MirthTagWebController.updatePopupWindow(String)</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by daniel at Jan 17, 2017 08:30
</div></td>
</tr>
<tr class="even">
<td><span id="comment-36044898"></span>
<p>I have tried to follow these instructions.  My console generates a lot of text that starts as follows:</p>
<p>Buildfile: E:\workspace2\Server\mirth-build.xml<br />
init:<br />
build-donkey:<br />
init:<br />
clean:<br />
[delete] Deleting directory E:\workspace2\donkey\classes<br />
[delete] Deleting directory E:\workspace2\donkey\setup<br />
compile:<br />
[mkdir] Created dir: E:\workspace2\donkey\classes<br />
[javac] Compiling 164 source files to E:\workspace2\donkey\classes<br />
[javac] Note: Some input files use unchecked or unsafe operations.<br />
[javac] Note: Recompile with -Xlint:unchecked for details.<br />
build-model:<br />
[jar] Building jar: E:\workspace2\donkey\setup\donkey-model.jar<br />
build-server:<br />
[jar] Building jar: E:\workspace2\donkey\setup\donkey-server.jar<br />
[copy] Copying 24 files to E:\workspace2\donkey\setup\lib<br />
create-setup:<br />
[mkdir] Created dir: E:\workspace2\donkey\setup\docs<br />
[copy] Copying 1 file to E:\workspace2\donkey\setup\docs<br />
build:<br />
[delete] Deleting directory E:\workspace2\server\lib\donkey<br />
[copy] Copying 1 file to E:\workspace2\server\lib\donkey<br />
[copy] Copying 1 file to E:\workspace2\server\lib\donkey<br />
[copy] Copying 4 files to E:\workspace2\server\lib\donkey...</p>
<p>There are a lot of warnings, including warnings like this: Warning: E:\workspace2\server\lib\extensions\datapruner does not exist.</p>
<p>But nothing says "BUILD FAILED."</p>
<p>Eventually, the build ends with the following:</p>
<p>...test-run:<br />
init:<br />
test-init:<br />
test-compile:<br />
[mkdir] Created dir: E:\workspace2\client\test_classes<br />
[javac] Compiling 1 source file to E:\workspace2\client\test_classes<br />
test-run:<br />
init:<br />
remove-classes:<br />
init:<br />
remove-classes:<br />
[delete] Deleting directory E:\workspace2\donkey\classes<br />
[delete] Deleting directory E:\workspace2\donkey\test_classes<br />
init:<br />
remove-classes:<br />
[delete] Deleting directory E:\workspace2\server\classes<br />
[delete] Deleting directory E:\workspace2\server\test_classes<br />
init:<br />
remove-classes:<br />
[delete] Deleting directory E:\workspace2\client\classes<br />
[delete] Deleting directory E:\workspace2\client\test_classes<br />
BUILD SUCCESSFUL<br />
Total time: 2 minutes 35 seconds</p>
<p>However, the Eclipse neon.3 package explorer shows a red explanation point <img src="assets/images/icons/emoticons/warning.png" class="emoticon emoticon-warning" alt="(warning)" /> for Client and Server, red "x"s on the lower left corner of the file folder icons for Command and Manager, and WebAdmin.</p>
<p>When I attempt to run the server by right-clicking on "Mirth Connect Server.launch 8075" in the server package, and selecting "Run as / Mirth Connect Server" I get a dialog box telling me that the project has errors. If I proceed with the launch, I get an immediate message telling me "could not find or load main class com.mirth.connect.server.Mirth</p>
<p>On the "Create, manage, and run configurations" dialog I have the following:</p>
<p>The run configuration for Server has project: Server, Main class com.mirth.connect.server.Mirth, and no checkboxes checked for including system libraries or inherited mains when searching for a main class.</p>
<p>The VM arguments are -Xmx512m (line) -Djava.awt.headless=true (line) -Dapple.awt.UIElement=true, and working directory set to the default of ${workspace_loc:Server}</p>
<p>The JRE is set to Project JRE (jdk1.8.0_112)</p>
<p>The Classpath shows JRE System Library under Bootstrap Entires and Server (default classpath) under User Entries.</p>
<p>The Source is "Default".</p>
<p>Environment tab is empty.</p>
<p>Common tab has Shared file: \Server and allocate console is checked. </p>
<p>I am unfamiliar with Ant, somewhat familiar with Maven.  I'm sure I'm making some obvious mistake. Can anyone tell me what it might be? Any assistance appreciated.</p>
<p>Thanks.</p>
<p> Mitch</p>
<p> </p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by mitch_nchin at Nov 08, 2017 10:32
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-36044899"></span>
<p>I don't follow what is going on, but after going through the build again (and getting similar results) I am now able to run the server, and the Eclipse GUI does not show exclamation points or "x"s. I note that the version is reported as 3.6.0.</p>
<p> </p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by mitch_nchin at Nov 08, 2017 15:47
</div></td>
</tr>
<tr class="even">
<td><span id="comment-36044901"></span>
<p>Well, another newbie question.  I have Mirth server running in eclipse.  I attempted to add logger calls in DonkeyMessageController.java.</p>
<p>On startup, the server prints INFO messages to the eclipse "console" window, and a logger.info("Test"); from within a Javascript transformer shows up when I process a message on a channel.  However, a call from inside DonkeyMessageController to logger.info("From DonkeyMessageController"); does not produce output in the eclipse console, even though creating a PrintWriter and writing to it from within DonkeyMessageController.java "reprocessMessages" does write to an external file.</p>
<p>I'm clear that I'm missing something about internal calls to logger, but not clear on what.  Any ideas welcome. Thanks.</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by mitch_nchin at Nov 14, 2017 10:25
</div></td>
</tr>
</tbody>
</table>

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
