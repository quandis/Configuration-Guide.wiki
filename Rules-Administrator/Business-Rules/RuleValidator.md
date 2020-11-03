[[_TOC_]]

# Overview

Set the `Validator` property to a valid XSLT file to perform validation against an XML document.

## Sample XSLT

```xml
<xsl:stylesheet version="1.0" exclude-result-prefixes="msxsl" xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
  <xsl:output method="xml" indent="yes" />

  <xsl:template match="/">
    <RuleValidation>
      <xsl:if test="count(//LastName)=0 or //LastName = ''">
        <Exception>
          <xsl:text>LastName is required</xsl:text>
        </Exception>
      </xsl:if>
      <xsl:if test="count(//FirstName)=0 or //FirstName = ''">
        <Warning>
          <xsl:text>FirstName was not supplied.</xsl:text>
        </Warning>
      </xsl:if>
    </RuleValidation>
  </xsl:template>
</xsl:stylesheet>
```