1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [Examples and Tutorials](Examples-and-Tutorials_4358196.html)

<span id="title-text"> Mirth Connect : Stop a Channel if it Errors </span>
==========================================================================

Created by <span class="author"> Jacob Brauer</span>, last modified by
<span class="editor"> Marc H</span> on Jan 09, 2016

This example is a simple function that will stop a channel if it detects
any errors. It is a simplified version of code written by glenn71 on the
forums.

It consists of two parts. The first is a function stored in code
templates, and the second is a function call to the first from a
channel.

The goal of this setup is to provide a way to ensure that the messages
are delivered in order, and if any message raises an error stop the
channel. In order to restart the channel, the statistics will need to be
cleared (at least for errors), as this just scans the total number of
errors.

Now, onto the code.

In the postprocessor tab of the channel, put this code:

``` theme:
handleError(channelId);
```

This will call the function we'll be adding to the code templates and
pass in the channelId of the current channel. Don't worry about trying
to get the channelId from somewhere, it's already defined.

In the "Code Templates" section, define a new function with global
scope.  The code to insert depends on Mirth Connect version:

### **Mirth \>3.0.0, use ChannelUtil**

``` theme:
function handleError(cid){
    if (ChannelUtil.getErrorCount(cid) > 0) {
        logger.info('Stopping channel "' + ChannelUtil.getChannelName(cid) + '" due to error count > 0');
        ChannelUtil.stopChannel(cid);
    }
}
```

### **Earlier versions (\<3.0.0):**

``` theme:
function handleError(cid){
    var channelStatisticsController = Packages.com.mirth.connect.server.controllers.ChannelStatisticsController.getInstance();
    var channelStatusController = Packages.com.mirth.connect.server.controllers.ChannelStatusController.getInstance(); 
    var stats = channelStatisticsController.getStatistics(cid);  
    //If there's errors, stop the channel
    if(stats.error > 0 ) channelStatusController.stopChannel(cid); 
}
```

It's important that you remember to clear the channel statistics before
restarting the channel, as this checks the total number of errors, and
does not reset the error count after stopping the channel.  If you
restart the channel without clearing the error count, it will
immediately stop again after one message is processed even if no further
errors have occurred.

As a final note, if you'd like to have it stop after a predefined number
of errors, change the 0 in the code to the maximum number of allowable
errors. 

Comments:
---------

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><span id="comment-33164332"></span>
<p>Does not work in 3.2</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by spycom at Mar 06, 2015 06:45
</div></td>
</tr>
<tr class="even">
<td><span id="comment-33164333"></span>
<p>In 3.x use ChannelUtil instead: <a href="http://javadocs.mirthcorp.com/connect/3.2.0/user-api/com/mirth/connect/server/userutil/ChannelUtil.html" class="external-link">http://javadocs.mirthcorp.com/connect/3.2.0/user-api/com/mirth/connect/server/userutil/ChannelUtil.html</a></p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by narupley at Mar 06, 2015 07:03
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-34377655"></span>
<p>Code updated with example using ChannelUtil.</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by mjh_ca at Jan 09, 2016 13:11
</div></td>
</tr>
<tr class="even">
<td><span id="comment-34377742"></span>
<p>in 3.2.2:</p>
<div class="line number1 index0 alt2">
<code class="sourceCode java">function <span class="fu">handleError</span>(cid){</code>
</div>
<div class="line number2 index1 alt1">
<code class="sourceCode java">    </code><code class="sourceCode java"><span class="kw">if</span></code> <code class="sourceCode java">(ChannelUtil.<span class="fu">getErrorCount</span>(cid) &gt; </code><code class="sourceCode java"><span class="dv">0</span></code><code class="sourceCode java">) {</code>
</div>
<div class="line number3 index2 alt2">
<code class="sourceCode java">        </code><code class="sourceCode java">logger.<span class="fu">info</span>(</code><code class="sourceCode java">&#39;Stopping channel <span class="st">&quot;&#39;</span></code> <code class="sourceCode java">+ ChannelUtil.<span class="fu">getDeployedChannelName</span>(cid) + </code><code class="sourceCode java">&#39;<span class="st">&quot; due to error count &gt; 0&#39;</span></code><code class="sourceCode java">);</code>
</div>
<div class="line number4 index3 alt1">
<code class="sourceCode java">        </code><code class="sourceCode java">ChannelUtil.<span class="fu">stopChannel</span>(cid);</code>
</div>
<div class="line number5 index4 alt2">
<code class="sourceCode java">    </code><code class="sourceCode java">}</code>
</div>
<div class="line number6 index5 alt1">
<code class="sourceCode java">}</code>
</div>
<p> </p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by nawaf at Jan 18, 2016 22:46
</div></td>
</tr>
<tr class="odd">
<td><span id="comment-36044895"></span>
<p>Hello all,</p>
<p>This is really helpful. However, I have one doubt. In the code which is getting error count using inbuilt packages, there is no date range mentioned. I don't want to get full error count. I just need error count of last 2 days. How, can I give date range here in above handleError function ?</p>
<p>Any help will be appreciated.</p>
<p>Thank you.</p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by rakesh_waghulde at Sep 30, 2017 11:16
</div></td>
</tr>
</tbody>
</table>

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
