1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [General Information (Official)](11174726.html)

<span id="title-text"> Mirth Connect : System Requirements </span>
==================================================================

Created by <span class="author"> Jacob Brauer</span>, last modified by
<span class="editor"> Nick Rupley</span> on Jun 19, 2019

The Mirth Connect Server is a fully standalone application that does not
require any sort of application server. The Mirth Connect Server and
Mirth Connect Administrator are cross-platform applications that only
require an Oracle JRE. Supported JRE versions appear in this table:

|             |                                             2.2.3                                            |                                          3.0.0 - 3.0.1                                         |                                         3.0.2 - 3.1.x                                        |                                         3.2.x - 3.4.x                                        |                                             3.5.x                                            |                                            3.6.x+                                            |
|:-----------:|:--------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|
| **JRE 1.6** |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  |   <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />   |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> |
| **JRE 1.7** |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  |   <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />   |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> |
| **JRE 1.8** |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" />\* |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  |
|   JRE 1.9   | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> |  <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" />  | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  |
|   JRE 1.10  | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> |  <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" />  | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> | <img src="assets/images/icons/emoticons/error.png" class="emoticon emoticon-cross" alt="(error)" /> |  <img src="assets/images/icons/emoticons/check.png" class="emoticon emoticon-tick" alt="(tick)" />  |

<sub>\* JRE\ 1.8\ is\ not\ supported\ by\ Mirth\ Connect\ 3.0.0\ and\ 3.0.1\ due\ to\ a\ bug\ in\ one\ of\ our\ third\ party\ libraries\ (<a href="https://www.mirthcorp.com/community/issues/browse/MIRTH-3207" class="external-link">MIRTH-3207</a>)</sub>

 

The Mirth Connect Server requires a database for its configuration and
message store. For quick deployment, development, and testing, Mirth
Connect already includes an embedded database (Apache Derby). For
production use, the latest version of Mirth Connect supports the
following databases:

-   PostgreSQL 8.3+
-   MySQL 5.6+
-   Oracle 10gR2+
-   SQL Server 2005+

Note that the above database requirements only apply to what is used for
the configuration and message store of the Mirth Connect Server, and
have no impact on which databases Mirth Connect can interface with.

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
