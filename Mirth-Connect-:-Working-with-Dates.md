1.  [Mirth Connect](index.html)
2.  [Home](Home_4358157.html)
3.  [Examples and Tutorials](Examples-and-Tutorials_4358196.html)

<span id="title-text"> Mirth Connect : Working with Dates </span>
=================================================================

Created by <span class="author"> Jacob Brauer</span>, last modified by
<span class="editor"> Mike Precup</span> on Jun 27, 2012

There are a number of ways to work with dates in mirth. The simplest is
using DateUtil, which is provided with Mirth, along with Date objects or
strings. You can also use java, string functions, and regex to work with
dates. For most cases, DateUtil should be a good solution.  

DateUtil provides you with four functions to use:

-   <span class="hl_identifier">Date</span> <span
    class="hl_identifier">getDate</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">pattern</span>, <span
    class="hl_identifier">String</span> <span
    class="hl_identifier">date</span>)
-   <span class="hl_identifier">String</span> <span
    class="hl_identifier">formatDate</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">pattern</span>, <span
    class="hl_identifier">Date</span> <span
    class="hl_identifier">date</span>)
-   <span class="hl_identifier">String</span> <span
    class="hl_identifier">getCurrentDate</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">pattern</span>)
-   <span class="hl_identifier">String</span> <span
    class="hl_identifier">convertDate</span>(<span
    class="hl_identifier">String</span> <span
    class="hl_identifier">inPattern</span>, <span
    class="hl_identifier">String</span> <span
    class="hl_identifier">outPattern</span>, <span
    class="hl_identifier">String</span> <span
    class="hl_identifier">date</span>)

The first, getDate, is used to convert strings that contain dates into
date objects. The first argument is the formatting, the second is the
date itself.

The second, formatDate, converts date objects into strings, with
whatever formatting you specify. The arguments are the same as the
previous function, although the date is an actual Date object.

The third, getCurrentDate, returns the current time in the system time
zone in a string, with the formatting specified in the first argument.

The final one, convertDate, is a combination of the first two. It takes
a string date and converts it to a different format, as do the other
examples on this page. The first argument is the format the date is
currently in, the second is the desired output format, and the third is
the date itself. An example of this is provided below.

**DateUtil Date Conversion**

``` theme:
var date = DateUtil.getCurrentDate("yyyyMMddHHmm");
date = DateUtil.convertDate("yyyyMMddHHmm", "mmHHddMMyyyy", date);
```

If you want to use Java to format dates, you can use code similar to
this:

**Date Formatting with Java Calls**

``` theme:
var rawdate = msg['SCH']['SCH.11']['TQ.4']['TS.1'];

var formatter = java.text.SimpleDateFormat("yyyyMMddhhmm");
var date = formatter.parse(rawdate);

formatter = java.text.SimpleDateFormat("h:mm aaa");
var pretty_time = formatter.format(date);
localMap.put('pretty_time',pretty_time);
```

The first simpleDateFormat takes a string that defines the incoming
format of the date from HL7 and creates a JAVA date object. The next
formatter defines the output format we want.

You can also use simple string functions. Since they have set formats,
substr calls can process dates without a need for Java calls.

**Date Conversion with String Functions**

``` theme:
var indate = msg['SCH']['SCH.11']['TQ.4']['TS.1'].toString();
var outdate = '';

//4 year
outdate += startdate.substring(0,4) + '-';

//2 month
outdate += startdate.substring(4,6) + '-';

//2 day
outdate += startdate.substring(6,8) + 'T';

//2 hour
outdate += startdate.substring(8,10) + ':';

//2 minute
outdate += startdate.substring(10,12) + ':';

//2 second
outdate += startdate.substring(12,14);

//[-]CCYY-MM-DDThh:mm:ss[Z|(+|-)hh:mm]
localMap.put('start', outdate);
```

Regular expressions are another viable way to work with dates,and there
is a performance benefit to using them over string functions.

**Date Conversion with Regex**

``` theme:
//Convert date to correct format 
//datetime will be yyyyMMddHHmmSS
//result will be MM-dd-YYYY HH:mm:SS
var datetime = xmlbericht['MSH']['MSH.7']['MSH.7.1'].toString();
var objRegExp = /(\d{4})(\d{2})(\d{2})(\d{2})(\d{2})(\d{2})/;
var result = datetime.replace(objRegExp, "$2-$3-$1 $4:$5:$6");
```

 

In case you're unfamiliar with date formats, here is a list of
characters you can use in your format strings and what they represent
(As you can probably see from the multiple cases in the characters
below, these are case sensitive).

-   G - Era Text (e.g. AD)
-   y - Year
-   M - Month
-   w - Week (in the year)
-   W - Week (in the month)
-   D - Day (in the year)
-   d - Day (in the month)
-   F - Day (of the week; numeric)
-   E - Day (of the week; word)
-   a - AM/PM
-   H - Hour (0-23)
-   k - Hour (1-24)
-   K - Hour (0-11)
-   h - Hour (1-12)
-   m - Minute
-   s - Second
-   S - Millisecond
-   z - Time zone
-   Z - Time zone (different formatting) 

Document generated by Confluence on Nov 11, 2019 08:40

[Atlassian](http://www.atlassian.com/)
