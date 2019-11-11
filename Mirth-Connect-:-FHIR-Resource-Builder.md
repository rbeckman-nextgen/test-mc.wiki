1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [FHIR Connector Extension (3.6)](36504815.html)
4.  [User Guide](User-Guide_36504826.html)

<span id="title-text"> Mirth Connect : FHIR Resource Builder </span>
====================================================================

Created by <span class="author"> Nick Rupley</span>, last modified on
May 10, 2018

This feature is used on the [FHIR Sender](FHIR-Sender_36504838.html),
[FHIR Transformer Step Type](FHIR-Transformer-Step-Type_36504868.html),
and [FHIR Code Template Type](FHIR-Code-Template-Type_36504870.html). It
provides an easy, graphically driven way to create or learn about the
structure of FHIR resources or data types.

-   [Overview](FHIR-Resource-Builder_36504840.html)
-   [Populating Values](FHIR-Resource-Builder_36504840.html)
-   [Enumerated Values](FHIR-Resource-Builder_36504840.html)
-   [Object Builder](FHIR-Resource-Builder_36504840.html)
-   [Array Builder](FHIR-Resource-Builder_36504840.html)
-   [Description Tool-tips and JSON
    Schema](FHIR-Resource-Builder_36504840.html)

<span id="FHIRResourceBuilder-Overview" class="confluence-anchor-link"></span>Overview
--------------------------------------------------------------------------------------

At the top of the builder is the top-level object being created. For
example if you are creating a Patient with the FHIR Sender, the
top-level object will be a Patient:

<img src="assets/images/36504840/36831250.png" class="confluence-embedded-image" />

Each object in the tree may have properties underneath it. These are
indented and have check boxes next to them. Select or deselect the check
boxes to include or exclude properties:

<img src="assets/images/36504840/36831251.png" class="confluence-embedded-image" />

<span id="FHIRResourceBuilder-PopulatingValues" class="confluence-anchor-link"></span>Populating Values
-------------------------------------------------------------------------------------------------------

To the right of each property name are the options you have available to
populate the property. The options will vary depending on the type of
property. For example the following JSON value types typically only have
a single text field:

-   String
-   Boolean
-   Number
-   Integer
-   Null

<img src="assets/images/36504840/36831252.png" class="confluence-embedded-image" />

You can enter in hard-coded values as shown in the screenshot above. Or,
depending on the context you can provide dynamic variable replacement.

<span class="underline">**FHIR Sender**</span>

When using the resource builder on a [FHIR
Sender](FHIR-Sender_36504838.html), you can use Velocity variable
replacements such as ${varName}. You can also drag-and-drop variables
over from the right-hand-side Destination Mappings list.

<span class="underline">**FHIR Transformer Step / Code Template**</span>

When using the resource builder on a [FHIR Transformer
Step](FHIR-Transformer-Step-Type_36504868.html) or [FHIR Code
Template](FHIR-Code-Template-Type_36504870.html), any JavaScript
expression is valid. For String values, you can also choose to enter a
hard-coded literal value. Next to each String value field, there is a
button you can use to toggle between these two modes:

<img src="assets/images/36504840/36831253.png" class="confluence-embedded-image" />

<img src="assets/images/36504840/36831254.png" class="confluence-embedded-image" />

<img src="assets/images/36504840/36831255.png" class="confluence-embedded-image" />

<span id="FHIRResourceBuilder-EnumeratedValues" class="confluence-anchor-link"></span>Enumerated Values
-------------------------------------------------------------------------------------------------------

Some properties have a pre-set list of possible values. For these
properties you will be able to choose between **Enum** and **Variable.**

<img src="assets/images/36504840/36831256.png" class="confluence-embedded-image" />

Choose **Enum** to select a specific value from the list.

Choose **Variable** if you want to use a separate hard-coded value, or a
dynamically replaced variable instead.

<span id="FHIRResourceBuilder-ObjectBuilder" class="confluence-anchor-link"></span>Object Builder
-------------------------------------------------------------------------------------------------

When a property value is the type Object, you will be able to choose
from **Object Builder** or **Variable**. If you want to use a hard-coded
value or dynamically replaced variable, choose **Variable**.

When **Object Builder** is selected, the property will be expanded into
a sub-tree that shows all of the sub-properties. From there you can
select or deselect sub-properties as you see fit.

<img src="assets/images/36504840/36831257.png" class="confluence-embedded-image" />

<span id="FHIRResourceBuilder-ArrayBuilder" class="confluence-anchor-link"></span>Array Builder
-----------------------------------------------------------------------------------------------

When a property value is the type Array, you will be able to choose from
**Array Builder** or **Variable**. If you want to use a hard-coded value
or dynamically replaced variable, choose **Variable**.

When **Array Builder** is selected, a plus icon will be enabled,
allowing you to add new elements to the array. Each element will have a
minus icon that you can use to remove that specific element.

<img src="assets/images/36504840/36831258.gif" class="confluence-embedded-image" />

<span id="FHIRResourceBuilder-DescriptionTool-tipsandJSONSchema" class="confluence-anchor-link"></span>Description Tool-tips and JSON Schema
--------------------------------------------------------------------------------------------------------------------------------------------

If a property has a description, it will show up in the tool-tip for the
variable text field:

<img src="assets/images/36504840/36831259.png" class="confluence-embedded-image" />

You can also click on the colored icon next to the text field to view
the underlying JSON schema for that specific node:

<img src="assets/images/36504840/36831260.png" class="confluence-embedded-image" />

<img src="assets/images/36504840/36831261.png" class="confluence-embedded-image" />

Attachments:
------------

<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-8 15:51:44.png](attachments/36504840/36831250.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 7:48:34.png](attachments/36504840/36831251.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 8:3:18.png](attachments/36504840/36831252.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 8:20:28.png](attachments/36504840/36831253.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 8:21:18.png](attachments/36504840/36831254.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 8:22:8.png](attachments/36504840/36831255.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 8:27:50.png](attachments/36504840/36831256.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 8:38:37.png](attachments/36504840/36831257.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[2018-05-10\_08-41-14.gif](attachments/36504840/36831258.gif)
(image/gif)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 8:46:47.png](attachments/36504840/36831259.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 8:48:54.png](attachments/36504840/36831260.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-5-10 8:49:21.png](attachments/36504840/36831261.png)
(image/png)  

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
