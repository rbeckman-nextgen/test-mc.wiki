1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [Examples and Tutorials](Examples-and-Tutorials_4358196.html)

<span id="title-text"> Mirth Connect : Creating a custom Web Service in Mirth Connect 3.0.1 </span>
===================================================================================================

Created by <span class="author"> Adrian Galvan</span>, last modified by
<span class="editor"> Christopher Schultz</span> on Jul 15, 2016

Create a new Java project and create a class that extends *<span
style="line-height: 1.4285715;">com.mirth.connect.connectors.ws.AcceptMessage</span>*

**Example**

``` theme:
package com.custom.webservice;

import javax.jws.WebMethod;
import javax.jws.WebParam;
import javax.jws.WebService;

import com.mirth.connect.connectors.ws.AcceptMessage;
import com.mirth.connect.connectors.ws.WebServiceReceiver;

@WebService
public class CustomAcceptMessage extends AcceptMessage {
 
    public CustomAcceptMessage(WebServiceReceiver webServiceReceiver) {
        super(webServiceReceiver);
    }
 
    @WebMethod(action = "sample_operation")
    public String operation(@WebParam(name = "param_name") String param) {
        // implement the web service operation here
        return param;
    }
 
    @WebMethod(action = "add")
    public int add(@WebParam(name = "i") int i, @WebParam(name = "j") int j) {
        int k = i + j;
        return k;
    }
 
    // multiple response example
    @WebMethod(action = "calculate")
    public void calculate(@WebParam(name = "sum", mode = WebParam.Mode.OUT) Holder<Integer> sum, @WebParam(name = "multiply", mode = WebParam.Mode.OUT) Holder<Integer> multiply) {
        sum.value = 4+5;
        multiply.value = 4*5;
    }

    @WebMethod(action="swap")
    public Values swap(@XmlElement(required=true)
                       @WebParam(name=valus) Values values)
    {
        values = new Values(values.getLeft(), values.getRight());

        // Tell the channel that we actually did something
        super.webServiceReceiver.processData(String.valueOf(values));

        return values;
    }

    // This class may have to be in a separate file to work properly
    // (i.e. not an inner class). It's only here to make the example
    // simpler.
    public static class Values {
        private int left;
        private int right;
        public Values(int left, int right) {
            this.left = left;
            this.right = right;
        }
        // The @XmlElement annotation lets the WS-generator know that
        // these represent properties that should be serialized to XML
        @XmlElement
        public int getLeft() { return left; }
        @XmlElement
        public int getRight() { return right; }
    }
 }
```

I suggest that you include the following classes in your project:

-   <a href="http://com.mirth.connect.connectors.ws" class="external-link">com.mirth.connect.connectors.ws</a>.AcceptMessage.class
-   <a href="http://com.mirth.connect.connectors.ws" class="external-link">com.mirth.connect.connectors.ws</a>.DefaultAcceptMessage.class
-   <a href="http://com.mirth.connect.connectors.ws" class="external-link">com.mirth.connect.connectors.ws</a>.LoggingSOAPHandler.class
-   <a href="http://com.mirth.connect.connectors.ws" class="external-link">com.mirth.connect.connectors.ws</a>.WebServiceConnectorService.class
-   <a href="http://com.mirth.connect.connectors.ws" class="external-link">com.mirth.connect.connectors.ws</a>.WebServiceDispatcher.class
-   <a href="http://com.mirth.connect.connectors.ws" class="external-link">com.mirth.connect.connectors.ws</a>.WebServiceReceiver.class

Export this project as a jar file and add it to your **custom-lib**
folder in your **mirthconnect** directory

Restart Mirth Connect

You can now create your own custom web service listener

*<img src="assets/images/24713063/26085247.png" class="confluence-embedded-image" />*

     

Attachments:
------------

<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [Screen
Shot 2014-02-11 at 1.12.14 PM.png](attachments/24713063/26085247.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[JavaLibrary1.jar](attachments/24713063/34603145.jar)
(application/octet-stream)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[Example.JPG](attachments/24713063/34603146.jpg) (image/jpeg)  

Comments:
---------

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><span id="comment-33164375"></span>
<p>Has anyone some more explanation how to build a custom web service in Mirth?</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by mdehoog at Mar 10, 2015 08:09
</div></td>
</tr>
<tr class="even">
<td><span id="comment-33165137"></span>
<p>Note that to actually process a message through a channel, you need to call processData on the WebServiceReceiver object.</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by narupley at Apr 15, 2015 07:03
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-33883976"></span>
<pre class="tw-data-text vk_txt tw-ta tw-text-small"><code>Hello there is a way to give back to the client two values , such as &lt; id &gt; 33 &lt; / id &gt; &lt; name&gt; test &lt; / name&gt; ?</code></pre>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by firestar at Jul 31, 2015 14:10
</div></td>
</tr>
<tr class="even">
<td><span id="comment-34377908"></span>
<p>I tried but it does not work.</p>
<p>I create a new Java project and create a class CustomAcceptMessage, i configure the build path with </p>
<p>C:\Program Files (x86)\Mirth Connect\extensions\ws\ws-server.jar</p>
<p>but when i deploy the mirth channel </p>
<p>"</p>
<p>Custom web service class initialization failed<br />
java.lang.ClassNotFoundException: com.custom.webservice.CustomAcceptMessage<br />
at <a href="http://java.net" class="external-link">java.net</a>.URLClassLoader$1.run(Unknown Source)<br />
at <a href="http://java.net" class="external-link">java.net</a>.URLClassLoader$1.run(Unknown Source)<br />
at java.security.AccessController.doPrivileged(Native Method)<br />
at <a href="http://java.net" class="external-link">java.net</a>.URLClassLoader.findClass(Unknown Source)<br />
at java.lang.ClassLoader.loadClass(Unknown Source)<br />
at java.lang.ClassLoader.loadClass(Unknown Source)<br />
at java.lang.Class.forName0(Native Method)<br />
at java.lang.Class.forName(Unknown Source)<br />
at <a href="http://com.mirth.connect.connectors.ws" class="external-link">com.mirth.connect.connectors.ws</a>.WebServiceReceiver.onStart(WebServiceReceiver.java:114)<br />
at com.mirth.connect.donkey.server.channel.SourceConnector.start(SourceConnector.java:103)<br />
at com.mirth.connect.donkey.server.channel.Channel.start(Channel.java:671)<br />
at com.mirth.connect.server.controllers.DonkeyEngineController$DeployTask.doDeploy(DonkeyEngineController.java:1274)<br />
at com.mirth.connect.server.controllers.DonkeyEngineController$DeployTask.execute(DonkeyEngineController.java:1171)<br />
at com.mirth.connect.server.channel.ChannelTask.call(ChannelTask.java:59)<br />
at com.mirth.connect.server.channel.ChannelTask.call(ChannelTask.java:16)<br />
at java.util.concurrent.FutureTask.run(Unknown Source)<br />
at java.util.concurrent.ThreadPoolExecutor.runWorker(Unknown Source)<br />
at java.util.concurrent.ThreadPoolExecutor$Worker.run(Unknown Source)<br />
at java.lang.Thread.run(Unknown Source)</p>
<p>Custom web service class initialization failed<br />
java.lang.ClassNotFoundException: com.custom.webservice.CustomAcceptMessage</p>
<p>"</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by rlopresti at Feb 03, 2016 05:14
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-34377916"></span>
<blockquote>
<p>Note that to actually process a message through a channel, you need to call processData on the WebServiceReceiver object.</p>
<p>Sorry, but what does it mean?</p>
<p>i'm beginner in mirth developement.</p>
</blockquote>
<p>Thanks</p>
<p> </p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by rlopresti at Feb 04, 2016 03:07
</div></td>
</tr>
<tr class="even">
<td><span id="comment-36044897"></span>
<p>Hi, this example is not working anymore in 3.5 version. </p>
<p>Can anybody tell me how to do it in 3.5 version? Where to find the .jar library?</p>
<p>it's only to change the method name of web service (not accept message)</p>
<p>thanks in advance</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by fospi at Oct 25, 2017 04:19
</div></td>
</tr>
</tbody>
</table>

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
