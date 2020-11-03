[[_TOC_]]

# Overview

XSLT Extensions allows formatting of mapped values for use within module templates.

# Contact

Contact extensions are utilized for contact specific methods.

## Examples

```html
<input name="NewCourt" value="{contact:CourtLookup('My Court')}"/>
```

```html
<xsl:value-of select="contact:CourtLookup('My Court')"/>
```

## Methods

```xml
<doc>
  <member name="M:qbo.Contact.Utilities.XsltContact.CourtLookup(System.String)">
    <summary>
    Parses courtUrl and locates QBO.Court record based on Court.Subscription Urn matching and inserts court record when it cannot be found
    </summary>
    <param name="courtUrl">Url to court resource</param>
    <returns>Court.ID</returns>
  </member>
  <member name="M:qbo.Contact.Utilities.XsltContact.CourtLookup(System.String,System.String)">
    <summary>
    Parses courtUrl and locates QBO.Court record based on Court.Subscription Urn matching
    </summary>
    <param name="courtUrl">Url to court resource</param>
    <param name="ensureCourt">bool, true to insert court record when it cannot be found</param>
    <returns>Court.ID</returns>
</member>
</doc>
```

# Data

Data extensions are utilized for application tier methods.

## Examples

```html
<input name="TestSetting" value="{data:applicationSetting('TestSetting')}"/>
```

```html
<xsl:value-of select="data:returnType('Contact/Search')"/>
```

## Methods

```xml
<doc>
    <member name="M:qbo.Application.Utilities.XsltData.invoke(System.String,System.String,System.String)">
      <summary>
      Invokes a method on a class, returning an XPathNavigator over the result set.
      This allows XSLT to invoke methods in AbstractObject-derived classes.
      </summary>
      <param name="className">Name of class to create via reflection (e.g. 'Valuation').</param>
      <param name="method">Method to invoke.</param>
      <param name="parameters">Query string of parameters to pass to the method.</param>
      <returns>XPathNavigator over result set.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.dropdown(System.String,System.String)">
      <summary>
      Returns a dropdown list based on the data returned by a method signature.
      The first column returned by the method will be used as the text and value attributes of the option element.
      </summary>
      <param name="methodSignature">{ClassName}/{Method}?{Parameters} method signature.</param>
      <param name="selected">Selected</param>
      <returns>A string of option HTML elements.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.dropdown(System.String,System.String,System.String)">
      <summary>
      Returns a dropdown list based on the data returned by a method signature.
      The first column returned by the method will be used as the text and value attributes of the option element.
      </summary>
      <param name="methodSignature">{ClassName}/{Method}?{Parameters} method signature.</param>
      <param name="selected">Selected</param>
      <param name="value">Name of the value column.</param>
      <returns>A string of option HTML elements.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.dropdown(System.String,System.String,System.String,System.String)">
      <summary>
      Returns a dropdown list based on the data returned by a method signature.
      </summary>
      <param name="methodSignature">{ClassName}/{Method}?{Parameters} method signature.</param>
      <param name="selected">Selected</param>
      <param name="value">Name of the value column.</param>
      <param name="text">Name of the text column.</param>
      <returns>A string of option HTML elements.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.modules(System.String)">
      <summary>
      Returns a dropdown list of installed modules.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="selected">The module to mark as selected in a dropdown list.</param>
      <returns>A string of options, one for each installed module.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.modules(System.String,System.Boolean)">
      <summary>
      Returns a dropdown list of installed modules.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="selected">The module to mark as selected in a dropdown list.</param>
      <param name="typeValue">Set the value of the dropdown list item to the type of module.</param>
      <returns>A string of options, one for each installed module.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.templateModules(System.String)">
      <summary>
      Returns a dropdown list of installed "Template" modules.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="selected">The module to mark as selected in a dropdown list.</param>
      <returns>A string of options, one for each installed module.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.module(System.String)">
      <summary>
      Returns an ObjectConfiguration section serialized as XML.
      This can be used to retrieve the statements, methods and properties for a class.
      </summary>
      <param name="table">Table to retrieve configuration data for.</param>
      <returns>XPathNavigator over the ObjectConfiguration XML.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleUrl(System.String)">
      <summary>
      Returns the default URL for a single record (e.g. Mortgage/Summary.ashx)
      </summary>
      <param name="configSection">Table or configuration section (e.g. Table or qbo/Table)</param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleOperations(System.String,System.String)">
      <summary>
      Returns a dropdown list of operations (methods and statements) for a class.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="table">E.g. 'Valuation' will return operations for the Valuation class.</param>
      <param name="selected">The module to mark as selected in a dropdown list.</param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.applicationSetting(System.String)">
      <summary>
      Returns a qbo.Application.Properties.Setting value.
      </summary>
      <param name="setting">Name of application setting.</param>
      <returns>Value of application setting.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.applicationSetting(System.String,System.String)">
      <summary>
      Returns a Properties.Setting from the project associated with className.
      </summary>
      <example>applicationSetting('Broker', 'SomeAppSetting');</example>
      <param name="className">Name of AbstractObject-derived class to instaniate.</param>
      <param name="setting">Name of application setting.</param>
      <returns>Value of application setting.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.transform(System.String,System.Xml.XPath.XPathNodeIterator)">
      <summary>
      Render an XSLT recursively from an existing XSLT.
      Normally, XSLTs can reference each other using xsl:import and xsl:call-template. However, this requires that the parent XSLT be hard-coded to reference the path of the imported xslt.
      This method allows soft-coding the xslt one wishes to render.
      &lt;xsl:value-of select="data:transform($MyXsltPath, .)" disable-output-escaping="yes"&gt;
      </summary>
      <param name="path">Relative path to the XSLT to be transformed.</param>
      <param name="data">Data to render against XSLT.</param>
      <returns>Html output by the transform.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.cookie(System.String)">
      <summary>
      Returns a Cookie value.
      </summary>
      <param name="name">Name of the Cookie.</param>
      <returns>Value of Cookie.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.baseTable(System.String)">
      <summary>
      Returns the table name of either the first sibling otherwise self.
      </summary>
      <param name="module">Name of the Module.</param>
      <returns>Base table of the module.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.baseClass(System.String)">
      <summary>
      Returns the class of the module.
      </summary>
      <param name="module">Name of the Module.</param>
      <returns>Class of the module.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.foreignKeys(System.String)">
      <summary>
      Returns a comma delimited list of the siblings, parents and foreign keys of the module.
      </summary>
      <param name="module">Name of the Module.</param>
      <returns>Comma delimited list of keys for the module.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.foreignKeysXml(System.String)">
      <summary>
      Returns Keys serialized as XML.
      This can be used to retrieve siblings, parents and foreign keys for a class.
      </summary>
      <param name="table">Table to retrieve configuration data for.</param>
      <returns>XPathNavigator for keys of the module.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.templateTable(System.String)">
      <summary>
      Returns name of the template table for a class
      </summary>
      <param name="table">E.g. 'Valuation' will return ProcessTemplate for the Valuation class.</param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.statementRaw(System.String,System.String)">
      <summary>
      Returns a Statement serialized as XML.
      </summary>
      <param name="table">Table to retrieve configuration data for.</param>
      <param name="statement">Name of the statement to retrieve configuration data for.</param>
      <returns>XPathNavigator over the Statement XML.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleDimensions(System.String,System.Boolean)">
      <summary>
      Returns a dropdown list of dimensions for a class.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="table">E.g. 'Valuation' will return operations for the Valuation class.</param>
      <param name="excludeDate">Exclude fields that end with the word 'Date'.</param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleDimensionsByPermission(System.String,System.Boolean,System.String)">
      <summary>
      Returns a dropdown list of dimensions for a class.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="table">E.g. 'Valuation' will return operations for the Valuation class.</param>
      <param name="excludeDate">Exclude fields that end with the word 'Date'.</param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleCustomDimensions(System.String)">
      <summary>
      Returns a dropdown list of custom dimensions for a class.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="table">E.g. 'Valuation' will return operations for the Valuation class.</param>
      <param name="excludeDate">Exclude fields that end with the word 'Date'.</param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleFilters(System.String)">
      <summary>
      Returns a dropdown list of filters for a class.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="module">E.g. 'Valuation' will return operations for the Valuation class.</param>
      <param name="tableOnly">Only retrieve filters with the module defined as the TableName attribute.</param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleSearchTerms(System.String)">
      <summary>
      Returns a dropdown list of search terms for a class.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="module">E.g. 'Valuation' will return operations for the Valuation class.</param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleChildren(System.String)">
      <summary>
      Returns a comma delimited list of Children for a class.
      </summary>
      <param name="module">E.g. 'Ledger' will return children for the Ledger class.</param>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleChildren(System.String,System.String)">
      <summary>
      Returns a comma delimited list of Children for a class.
      </summary>
      <param name="module">E.g. 'Ledger' will return children for the Ledger class.</param>
      <param name="excludeList">Comma delimited list of children to exclude from the result.</param>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleParents(System.String)">
      <summary>
      Returns a comma delimited list of Parents for a class.
      </summary>
      <param name="module">E.g. 'Borrower' will return parents for the Borrower class.</param>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.moduleServices(System.String)">
      <summary>
      Returns a dropdown list of Services for a class.
      This emits only option tags; XSLT should include select tags.
      </summary>
      <param name="module">E.g. 'Borrower' will return services for the Borrower class.</param>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.tableColumns(System.String)">
      <summary>
      Returns a list of columns for a table.
      </summary>
      <param name="table">E.g. 'Borrower' will return columns for the Borrower/Contact tables.</param>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltData.returnType(System.String)">
      <summary>
      Returns return type for a method signature.
      </summary>
      <param name="methodSignature">E.g. ClassName/Method?Parameters</param>
      <returns>string</returns>
  </member>
</doc>
```

# Format

Format extensions are utilized for string formatting and datetime methods.

## Examples

```html
<input name="Today" value="{format:today()}"/>
```

```html
<xsl:value-of select="format:safeName(//ContactItem[1]/Contact)"/>
```

## Methods

```xml
<doc>
  <member name="M:qbo.Application.Utilities.XsltFormatting.toDate(System.String)">
      <summary>
      Parses a date string for special strings: today | yesterday | tomorrow | first | last.
      'first' is the first day of the current month.
      'last' is the last day of the current month.
      </summary>
      <param name="date">Date string to parse.</param>
      <returns>A translated date string.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.formatDate(System.String)">
      <summary>
      Returns a date formatted with the 'd' option, typically m/dd/yyyy.
      See standard date formatting string at http://msdn.microsoft.com/en-us/library/az4se3k1.aspx
      </summary>
      <param name="date">Date to format.</param>
      <returns>Formatted date</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.formatDate(System.String,System.String)">
      <summary>
      Returns a date formatted with the format parameter.
      See standard date formatting string at http://msdn.microsoft.com/en-us/library/az4se3k1.aspx
      'd': m/dd/yyyy
      'g': m/dd/yyyy h:mi AM/PM
      'm': MMM dd (e.g. June 15)
      't': h:mi AM/PM (e.g. 1:45 PM)
      </summary>
      <param name="date">Date to format.</param>
      <param name="format">Standard date and time format string.</param>
      <returns>Formatted date</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.today">
      <summary>
      Gets todays date / time.
      </summary>
      <returns>DateTime.Now formatted with 'd'.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.today(System.String)">
      <summary>
      Gets todays date / time.
      </summary>
      <param name="format">Standard date and time format string.</param>
      <returns>DateTime.Now formatted with the format parameter.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.dateAdd(System.String,System.String,System.Int32)">
      <summary>
      Calculates a new date.
      E.g. qbo3:dateAdd('11/15/2011', 'm', -1) return '10/15/2011'.
      E.g. qbo3:dateAdd('today', 'd', 1) returns tomorrow.
      </summary>
      <param name="date">Date to calculate from. If null or empty, today will be used.</param>
      <param name="part">Date part to manipulate: y | m | d | h | mi | s </param>
      <param name="scale">Amount to add or or subtract from the date part,</param>
      <returns>Calcualated date.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.dateAdd(System.String,System.String,System.Int32,System.String)">
      <summary>
      Calculates a new date.
      E.g. qbo3:dateAdd('11/15/2011', 'm', 1) return '10/15/2011'.
      E.g. qbo3:dateAdd('today', 'd', 1) returns tomorrow.
      </summary>
      <param name="date">Date to calculate from. If null or empty, today will be used.</param>
      <param name="part">Date part to manipulate: y | m | d | h | mi | s </param>
      <param name="scale">Amount to add or or subtract from the date part,</param>
      <param name="format">Standard date and time format string.</param>
      <returns>Calcualated date.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.dateDiff(System.String)">
      <summary>
      Provide date difference in days between supplied date and current date.
      </summary>
      <param name="date1">string</param>
      <returns>int</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.dateDiff(System.String,System.String)">
      <summary>
      Provide date difference in
      Days between supplied dates 
      </summary>
      <param name="date1">string</param>
      <param name="date2">string</param>
      <returns>int</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.dateDiff(System.String,System.String,System.String)">
        <summary>
        Provide date difference in
        Days between supplied dates 
        </summary>
        <param name="date1">string</param>
        <param name="date2">string</param>
      <param name="interval">mm, yy, dd (Months, Years, Days)</param>
        <returns>int</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.dateDiff(System.String,System.DateTime,System.DateTime)">
      <summary>
      Copied from qbo.Data.DateFunction.DateDiff
      </summary>
      <param name="interval"></param>
      <param name="BeginDate"></param>
      <param name="EndDate"></param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.ToTime(System.String)">
      <summary>
      Adds a time span to the current day and formats wit the TimeSpanFormat application setting
      </summary>
      <param name="timeSpan">Time Span to add to DateTime.Today.</param>
      <returns>A time string.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.ToTime(System.String,System.String)">
      <summary>
      Adds a time span to the current day and formats wit the time format
      </summary>
      <param name="timeSpan">Time Span to add to DateTime.Today.</param>
      <param name="timeFormat">Time Format to apply to result format.</param>
      <returns>A time string.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.formatMoney(System.String)">
      <summary>
      Formats currency.
      </summary>
      <param name="money">String to parse as currency.</param>
      <returns>Currency formatted with the standard formatting string 'C'.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.formatMoney(System.String,System.String)">
      <summary>
      Formats currency.
      </summary>
      <param name="money">String to parse as currency.</param>
      <param name="format">Standard formatting string to use.</param>
      <returns>Currency formatted with the the format parameter.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.sum(System.Xml.XPath.XPathNodeIterator)">
      <summary>
      Returns a sum of xml values formatted as currency ('C').
      This is useful for parsing data that XSLT's sum() functon cannot handle, like '123,456.78'.
      E.g. format:sum(//XmlData/MyMoneyAmount)
      </summary>
      <param name="data">NodeSet to sum.</param>
      <returns>Total of all node values, formatted as currency.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.sum(System.Xml.XPath.XPathNodeIterator,System.String)">
      <summary>
      Returns a sum of xml values formatted with the format parameter.
      This is useful for parsing data that XSLT's sum() functon cannot handle, like '123,456.78'.
      E.g. format:sum(//XmlData/MyMoneyAmount)
      </summary>
      <param name="data">NodeSet to sum.</param>
      <param name="format">Standard formatting string to use.</param>
      <returns>Total of all node values, formatted as with the format parameter.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.formatFloat(System.String)">
      <summary>
      Formats a float.
      </summary>
      <param name="input">String to parse as float.</param>		
      <returns>Float formatted with the the 'N' format parameter.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.formatFloat(System.String,System.String)">
      <summary>
      Formats a float.
      </summary>
      <param name="input">String to parse as float.</param>
      <param name="format">Standard formatting string to use.</param>
      <returns>Float formatted with the the format parameter.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.replace(System.String,System.String,System.String)">
      <summary>
      Implements the .NET string.Replace functionality for XSLT document.
      Example:  qbo:replace($nodeName, ' ', '_x0020_')
      </summary>
      <param name="source">String containing characters to be replace.</param>
      <param name="oldValue">Characters to be replaced.</param>
      <param name="newValue">Characters to replace.</param>
      <returns>String with oldValue replaced with newValue.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.camelToLabel(System.String)">
      <summary>
      Splits camel case into a label with spaces before each capital letter.
      Used to display column names as labels.
      </summary>
      <param name="input">Camel case string to split with spaces.</param>
      <returns>String with spaces before each capital letter.</returns>
      <remarks>Credit http://www.codeproject.com/Articles/108996/Splitting-Pascal-Camel-Case-with-RegEx-Enhancement </remarks>
      <example>camelToLabel('AttachmentType') returns 'Attachment Type'</example>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.pascalFromLabel(System.String)">
      <summary>
      Creates a Pascal case string from an input string with spaces.
      </summary>
      <param name="input">String with spaces.</param>
      <returns>Pascal case string.</returns>
      <example>imortFileTemplate returns Import File Template</example>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.camelFromLabel(System.String)">
      <summary>
      Creates a camel case string from an input string with spaces.
      </summary>
      <param name="input">String with spaces.</param>
      <returns>Camel case string.</returns>
      <example>imortFileTemplate returns import File Template</example>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.getPart(System.String,System.String,System.Int32)">
      <summary>
      Returns an string entry from a string array.
      </summary>
      <example>format:getPart('Status,AssignedPersonID', ',', 0) returns 'Status'.</example>
      <param name="input">String to split.</param>
      <param name="delimiter">Delimiter to split string with.</param>
      <param name="index">Index of resulting array to return.</param>
      <returns>If the array contains at least index parts, the indexed part. Otherwise, string.Empty.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.split(System.String,System.String)">
      <summary>
      Returns an XPathNavigator from a string array.
      Each part will be returned in an element named part.  The root document is called root.
      </summary>
      <example>xsl:for-each select="format:split('Status,AssignedPersonID', ',')" </example>
      <param name="input">String to split.</param>
      <param name="delimiter">Delimiter to split string with.</param>		
      <returns>XPathNavigator of the items in the string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.splitRegEx(System.String,System.String)">
      <summary>
      Returns an XPathNavigator from a string array.
      Each part will be returned in an element named part.  The root document is called root.
      </summary>
      <param name="input">String to split.</param>
      <param name="delimiter">Delimiter to split string with.</param>		
      <returns>XPathNavigator of the items in the string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.lastPart(System.String,System.String)">
      <summary>
      Returns the last part of a delimited string.
      </summary>
      <example>lastPart('/Templates/Application/Samples/FormValidator.xslt', '/') returns 'FormValidator.xslt'.</example>
      <param name="input">Delimited string.</param>
      <param name="delimiter">Delimiter.</param>
      <returns>Last matching part.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.toLowerCase(System.String)">
      <summary>
      Returns a string in all lower case
      E.g. format:toLowerCase('HeLlO WoRlD') returns 'hello world'		
      </summary>
      <param name="input">Input string to be lower cased.</param>		
      <returns>lower case input.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.toUpperCase(System.String)">
      <summary>
      Returns a string in all upper case
      E.g. format:toUpperCase('HeLlO WoRlD') returns 'HELLO WORLD'		
      </summary>
      <param name="input">Input string to be upper cased.</param>		
      <returns>upper case input.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.cleanSSN(System.String)">
      <summary>
      SSN Prep to insert into Contact.USSSN
      </summary>
      <param name="USSSN">Unformatted SSN</param>
      <returns>clean SSN</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.safeName(System.String)">
      <summary>
      Translates a name into a string that is safe and convenient to use for XML serialization.
      </summary>
      <param name="name"></param>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.safeJS(System.String)">
      <summary>
      Replaces "'" with "\\'".
      </summary>
      <param name="name"></param>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.safeFileName(System.String)">
      <summary>
      Scrubs file names to ensure they are compliant with file system naming
      </summary>
      <param name="value">filename to scrub</param>
      <returns>cleaned file name</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.eval(System.Xml.XPath.XPathNodeIterator,System.String)">
      <summary>
      Searches through the xml data for the xPath and returns it if found		
      </summary>
      <param name="source">Xml Data to search</param>		
      <returns>String with xPath's Data or null.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.eval(System.Xml.XPath.XPathNodeIterator,System.String,System.String)">
      <summary>
      Searches through the xml data for the xPath and returns it if found		
      </summary>
      <param name="source">Xml Data to search</param>		
      <returns>String with xPath's Data or null.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.coalesce(System.String[])">
      <summary>
      Searches through the xml data for the xPath and returns it if found		
      </summary>
      <param name="source">Xml Data to search</param>		
      <returns>String with xPath's Data or null.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.coalesce(System.String,System.String)">
      <summary>
      Searches through the xml data for the xPath and returns it if found		
      </summary>
      <param name="source">Xml Data to search</param>		
      <returns>String with xPath's Data or null.</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.stringToXml(System.String)">
      <summary>
      Returns parse-able XML from an XML string
      </summary>
      <param name="XmlText">XML string</param>
      <returns>XPathNavigator</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.urlToXml(System.String)">
      <summary>
      Returns parse-able XML from a url string
      </summary>
      <param name="url">url string</param>
      <returns>XmlNode</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.Trim(System.String)">
      <summary>
      Returns the trimmed value
      </summary>
      <param name="value">Value to be trimmed</param>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.Urn(System.String)">
      <summary>
      Returns the Host of a Uri
      </summary>
      <param name="url">url used for creating Uri</param>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.QueueBaseUrn">
      <summary>
      Returns the Queue Base Urn
      </summary>
      <returns>string</returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.TypeName(System.String)">
      <summary>
      Returns readable name from full assembly name
      </summary>
      <param name="assemblyQualifiedName"></param>
      <returns></returns>
  </member>
  <member name="M:qbo.Application.Utilities.XsltFormatting.isNull(System.String,System.String)">
      <summary>
      Returns value if not null or empty, otherwise defaultValue.
      This is useful for replacing SQL NULL values with a displayable default.
      E.g. qbo3.isNull(MyAmountField, '--')
      </summary>
      <param name="value">Value to return if not empty or null.</param>
      <param name="defaultValue">Value to return if value is empty or null.</param>
      <returns></returns>
  </member>
</doc>
```

# Security

Security extensions are utilized for security specific methods.

## Examples

```html
<input name="Contact" value="{security:contactName()}"/>
```

```html
<xsl:value-of select="security:contactName()"/>
```

## Methods

```xml
<doc>
  <assembly>
    <name>qbo.Security</name>
  </assembly>
  <members>
    <member name="M:qbo.Security.Utilities.XsltSecurity.hasPermission(System.String)">
      <summary>
        Checks to see if user has permissions to function param passed in.
      </summary>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.isInRole(System.String)">
      <summary>
        Checks to see if user is in role value param passed in.
      </summary>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.user">
      <summary>
        Returns Person XmlNode information.
      </summary>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.userID">
      <summary>
        Returns the UserID (Person.PersonID) of the current user.
      </summary>
      <returns>User.UserID</returns>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.userName">
      <summary>
        Returns the Name (Person.Person) of the current user.
      </summary>
      <returns>User.Name</returns>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.getDefault(System.String)">
      <summary>
        Returns user defaults for a specified key.
      </summary>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.contactName">
      <summary>
        Returns the Name (Contact.Contact) of the current user.
      </summary>
      <returns>Contact.Contact</returns>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.contactID">
      <summary>
        Returns the ID (Contact.ContactID) of the current user.
      </summary>
      <returns>Contact.ContactID</returns>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.Credential(System.String)">
      <summary>
        Returns Credential based on uri. Ensures credential access is controlled using permissions
      </summary>
      <param name="uri"></param>
      <returns></returns>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.getGroupID(System.String)">
      <summary>
        Returns user defaults for a specified key.
      </summary>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.hasAccess(System.String,System.Int64)">
      <summary>
        Checks to see if user has permissions to function param passed in.
      </summary>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.settingsExist(System.String)">
      <summary>
        Returns true if application settings exist for a namespace.
      </summary>
      <param name="nameSpace">Namespace to qualify</param>
      <returns>bool</returns>
    </member>
    <member name="M:qbo.Security.Utilities.XsltSecurity.applicationSetting(System.String,System.String)">
      <summary>
        Returns a Properties.Setting from the project associated with className.
      </summary>
      <example>applicationSetting('Broker', 'SomeAppSetting');</example>
      <param name="ns">Namespace of settings.</param>
      <param name="setting">Name of application setting.</param>
      <returns>Value of application setting.</returns>
    </member>
  </members>
</doc>
```