1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [Examples and Tutorials](Examples-and-Tutorials_4358196.html)

<span id="title-text"> Mirth Connect : Controlling and Monitoring a Channel with the Statistics and Status Controllers </span>
==============================================================================================================================

Created by <span class="author"> Mike Precup</span>, last modified by
<span class="editor"> David Tombs</span> on Mar 13, 2013

Mirth provides several controllers to monitor and control channels. The
Status controller allows you to check whether a channel is currently
running, paused, etc, and allows you to change the state of the channel.
The Statistics controller allows you to check the current error, sent,
received, filtered, and queued counts and to set them.

In both cases, you must first get an instance of the controller.

**Getting an Instance of a Controller**

``` theme:
//get an instance of the statistics controller
Packages.com.mirth.connect.server.controllers.ChannelStatisticsController.getInstance();
 
//get an instance of the status controller
Packages.com.mirth.connect.server.controllers.ChannelStatusController.getInstance(); 
```

 These controllers can access all of your channels. Let's start off with
the Statistics controller and its functionality.

Its important functions include

-   <span class="hl_identifier">ChannelStatistics</span> <span
    class="hl_identifier">getStatistics</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">incrementReceivedCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">incrementSentCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">incrementErrorCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">incrementFilteredCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">incrementQueuedCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">decrementReceivedCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">decrementSentCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">decrementErrorCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">decrementFilteredCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_identifier">decrementQueuedCount</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">channelId</span>)

Of these, 10 of them are fairly self-explanatory. They either increment
or decrement a particular statistic for a particular channel. Since this
can access all channels, a channelId must be specified. If called from a
channel, you can use the variable channelId as the argument. It will
already be defined in the channel. Here's an example of something you
could put in your postprocessor:

 

**Incrementing Filtered Count in the Postprocessor**

``` theme:
var statsController = Packages.com.mirth.connect.server.controllers.ChannelStatisticsController.getInstance();
statsController.incrementFilteredCount(channelId);
```

 None of these functions are particularly useful, especially considering
what getStatistics can do, but in the event you do need to increment or
decrement, these do it. It will not decrement below 0.

The function getStatistics is more useful. It returns a
ChannelStatistics object based on the channelId passed in. The
ChannelStatistics object can only be used to get and set data for the
channelId that was specified in getStatistics. The ChannelStatistics
object contains seven variables. It also has getters and setters for
them, but you should be able to view and edit them without needing to
use those functions. The only useful function it contains is toString(),
which behaves as a toString() function typically would.

ChannelStatistics Variables:

-   sent
-   received
-   error
-   filtered
-   queued
-   channelId
-   serverId

The top five variables correspond to the statistics on the dashboard.
They can be get and set. The bottom two are exactly what their names
imply, and can be read.

 

Alright, that wraps up the Statistics Controller. Now, onto the Status
Controller.

Similarly to the Statistics Controller, the Status Controller can access
all of your channels.

The functions I'll cover are as follows:

-   <span class="hl_keyword">void</span> <span
    class="hl_identifier">startChannel</span>(<span
    class="hl_keyword">int</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_keyword">void</span> <span
    class="hl_identifier">stopChannel</span>(<span
    class="hl_keyword">int</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_keyword">void</span> resume<span
    class="hl_identifier">Channel</span>(<span
    class="hl_keyword">int</span> <span
    class="hl_identifier">channelId</span>)
-   <span class="hl_keyword">void</span> pause<span
    class="hl_identifier">Channel</span>(<span
    class="hl_keyword">int</span> <span
    class="hl_identifier">channelId</span>) 
-   <span class="hl_identifier">ChannelStatus</span>.<span
    class="hl_identifier">State</span> <span
    class="hl_identifier">getState</span>(<span
    class="hl_keyword">int</span> <span
    class="hl_identifier">channelId</span>)

The first four change the channels state, and yet again require a
channelId, since they can access all channels. The stopChannel function
will call the resumeChannel function before running is the channel is
currently paused. The fifth is used to read the current channel state.

By using both of these controllers, you can check and respond to channel
states in your code. If, for instance, you have a channel with a filter
to prevent certain types of messages coming through that aren't
supposed to, you could check the number of filtered messages and stop
the channel and create an error message if too many were appearing,
because it would be a sign of something going wrong. 

 

**Stop a Channel Based on Filtered Count**

``` theme:
//get an instance of the statistics controller and of the channel statistics
statisticsController = Packages.com.mirth.connect.server.controllers.ChannelStatisticsController.getInstance();
channelStats = statisticsController.getStatistics(channelId);
 

//get an instance of the status controller
statusController = Packages.com.mirth.connect.server.controllers.ChannelStatusController.getInstance(); 
 
//Checks if there are more than 10 filtered messages
if(channelStats.filtered > 10)
{
    //Increments the error count
    channelStats.error++;
    //Stops the channel
    statusController.stopChannel(channelId);
    //Outputs to the server log on the Dashboard as an error
    java.lang.System.err.println("Too many filtered messages received");
}
```

Comments:
---------

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><span id="comment-34377180"></span>
<p><span style="color: rgb(0,0,0);">In version 3.x we should be use ChannelUtil</span></p>
<div class="smallfont" data-align="left" style="color: #666666; width: 98%; margin-bottom: 10px;">
<img src="assets/images/icons/contenttypes/comment_16.png" width="16" height="16" /> Posted by obsessio at Nov 28, 2015 13:44
</div></td>
</tr>
</tbody>
</table>

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
