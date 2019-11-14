1.  [Mirth Connect](Home)
2.  [Home](Home)
3.  [Release Notes (Official)](24709204.html)
4.  [Mirth Connect 3.5](Mirth-Connect-3.5)

<span id="title-text"> Mirth Connect : Mirth Connect 3.5.2 - Release Notes </span>
==================================================================================

Created by <span class="author"> Nick Rupley</span>, last modified on
Mar 29, 2018

<span class="underline">Duo Multi-Factor Authentication Extension</span>
========================================================================

<span style="color: rgb(0,0,0);text-decoration: none;"><span
class="highlight"
style="color: rgb(0,0,0);text-decoration: none;">Duo</span><span
style="color: rgb(0,0,0);text-decoration: none;"> Multi-Factor
Authentication</span> is a new commercial extension released along with
version 3.5.2. It</span><span
style="color: rgb(0,0,0);text-decoration: none;"> provides an extra
layer of security for all user accounts. A secondary device such as a
phone, tablet, or landline is used to ensure that no one but the
actual user can login, even if they know the correct username and
password. Advanced options such as lockout protection, automatic
enrollment, and policy management are available in the </span><span
class="highlight" style="color: rgb(0,0,0);text-decoration: none;">Duo
</span><span
style="color: rgb(0,0,0);text-decoration: none;">administrator
dashboard.</span>

<span class="aui-icon icon-warning">Icon</span>

For information on commercial extensions, contact us at
<a href="mailto:sales@mirth.com" class="external-link">sales@mirth.com</a>
or visit our website here:
<a href="https://www.nextgen.com/products-and-services/integration-engine" class="external-link">https://www.nextgen.com/products-and-services/integration-engine</a>

<img src="assets/images/36504616/36831234.png" class="confluence-embedded-image" width="500" />

 

### Release Notes

|                                                                                         |                                                                                                                                                                       |                                                                                                                                                                                             |                                                       |                                                       |                                                   |                                                        |                                                        |                                                                                                                    |                                                                                  |                                                          |
|:----------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------|:------------------------------------------------------|:--------------------------------------------------|:-------------------------------------------------------|:-------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------|:---------------------------------------------------------|
| <span class="jim-table-header-content">Key</span>                                       | <span class="jim-table-header-content">Summary</span>                                                                                                                 | <span class="jim-table-header-content">T</span>                                                                                                                                             | <span class="jim-table-header-content">Created</span> | <span class="jim-table-header-content">Updated</span> | <span class="jim-table-header-content">Due</span> | <span class="jim-table-header-content">Assignee</span> | <span class="jim-table-header-content">Reporter</span> | <span class="jim-table-header-content">P</span>                                                                    | <span class="jim-table-header-content">Status</span>                             | <span class="jim-table-header-content">Resolution</span> |
| [MIRTH-4253](https://github.com/rbeckman-nextgen/test-mc/issues/4168) | [Intermittent deadlock with Derby while vacuuming tables](https://github.com/rbeckman-nextgen/test-mc/issues/4168)                                  | [<img src="http://www.mirthcorp.com/community/issues/images/icons/issuetypes/bug.png" class="icon" alt="Bug" />](https://github.com/rbeckman-nextgen/test-mc/issues/4168) | Mar 19, 2018                                          | May 25, 2018                                          |                                                   | Nick Rupley                                            | Nick Rupley                                            | <img src="http://www.mirthcorp.com/community/issues/images/icons/priorities/minor.png" class="icon" alt="Minor" /> | <span class="aui-lozenge aui-lozenge-subtle aui-lozenge-success"> Closed </span> | Fixed                                                    |
| [MIRTH-4240](https://github.com/rbeckman-nextgen/test-mc/issues/4155) | [Filter in Mirth Connect Settings\>Tags does not work](https://github.com/rbeckman-nextgen/test-mc/issues/4155)                                     | [<img src="http://www.mirthcorp.com/community/issues/images/icons/issuetypes/bug.png" class="icon" alt="Bug" />](https://github.com/rbeckman-nextgen/test-mc/issues/4155) | Feb 14, 2018                                          | Mar 15, 2018                                          |                                                   | Nick Rupley                                            | Ha Tien Nguyen                                         | <img src="http://www.mirthcorp.com/community/issues/images/icons/priorities/minor.png" class="icon" alt="Minor" /> | <span class="aui-lozenge aui-lozenge-subtle aui-lozenge-success"> Closed </span> | Fixed                                                    |
| [MIRTH-4247](https://github.com/rbeckman-nextgen/test-mc/issues/4162) | [Channels in the default group don't show on the dashboard until channel cache is updated](https://github.com/rbeckman-nextgen/test-mc/issues/4162) | [<img src="http://www.mirthcorp.com/community/issues/images/icons/issuetypes/bug.png" class="icon" alt="Bug" />](https://github.com/rbeckman-nextgen/test-mc/issues/4162) | Feb 22, 2018                                          | Mar 15, 2018                                          |                                                   | Nick Rupley                                            | Nick Rupley                                            | <img src="http://www.mirthcorp.com/community/issues/images/icons/priorities/minor.png" class="icon" alt="Minor" /> | <span class="aui-lozenge aui-lozenge-subtle aui-lozenge-success"> Closed </span> | Fixed                                                    |
| [MIRTH-4244](https://github.com/rbeckman-nextgen/test-mc/issues/4159) | [CLI can undeploy all channels if channel ID doesn't exist](https://github.com/rbeckman-nextgen/test-mc/issues/4159)                                | [<img src="http://www.mirthcorp.com/community/issues/images/icons/issuetypes/bug.png" class="icon" alt="Bug" />](https://github.com/rbeckman-nextgen/test-mc/issues/4159) | Feb 20, 2018                                          | Mar 15, 2018                                          |                                                   | Nick Rupley                                            | Nick Rupley                                            | <img src="http://www.mirthcorp.com/community/issues/images/icons/priorities/minor.png" class="icon" alt="Minor" /> | <span class="aui-lozenge aui-lozenge-subtle aui-lozenge-success"> Closed </span> | Fixed                                                    |

<span id="total-issues-count-257358215"> [4
issues](http://www.mirthcorp.com/community/issues/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+MIRTH+AND+fixVersion+%3D+%223.5.2%22+AND+status+%3D+Closed+ORDER+BY+issuetype+DESC%2C+priority+DESC++++++++++++++++++++&src=confmacro "View all matching issues in JIRA.")
</span>

Attachments:
------------

<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [Duo
Multi-Factor Authentication.png](attachments/36504616/36831233.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-3-29 7:18:20.png](attachments/36504616/36831234.png)
(image/png)  

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
