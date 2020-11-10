[[_TOC_]]

# Overview

Use [Mapped Values](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#mapped-value) and [XSLT Extensions](/quandis/Configuration-Guide/wiki/Template-Administrator/XSLT-Extensions) within any XSLT.  If the standard QBO layouts don't cover your use cases, you can create your own UI using XSLT.

From the Task Template [Summary Page](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management#summary-page) page, click on the edit icon:

![TemplateTaskTemplateCodingWithXSLT.png](/quandis/.attachments/TemplateTaskTemplateCodingWithXSLT-5df4471b-815a-4e75-ba21-c4b19e40fe57.png)

This brings you to a fiddle where you can experiment with the XSLT layout:

![TemplateTaskTemplateCodingWithXSLTLayout.png](/quandis/.attachments/TemplateTaskTemplateCodingWithXSLTLayout-d9fd025c-615e-4870-84bb-c5ba22ca0d4a.png)

Let's start with a basic XSLT:

``` xml
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
  <xsl:output method="html" indent="yes"/>
  <xsl:template match="/">
    <h1>Hello World</h1>
  </xsl:template>
</xsl:stylesheet>
```

This is very simple, displaying everyone's favorite but useless Hello World page.

Since this is a task, let's add some fields inside a form:

``` xml
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
  <xsl:output method="html" indent="yes"/>
  <xsl:template match="/">
    <h1>Hello World</h1>
    <form>
      <input name="Foo" placeholder="Enter some value for Foo"/>      
      <br/>      
      <input name="Bar" placeholder="Enter some value for Bar"/>   
    </form>
  </xsl:template>
</xsl:stylesheet>
```
These fields are very basic. Let's add some [validation logic](https://github.com/quandis/qbo3-Documentation/wiki/Behaviors#form-validation) to make Foo required. To do this, we will:

- Add `data-behavior="Validator"` to the `<form>` element, and
- Add `class="required"` to the `<input name="Foo" .../>` element

``` xml
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
  <xsl:output method="html" indent="yes"/>
  <xsl:template match="/">
    <h1>Hello World</h1>
    <form data-behavior="Validator">
      <input name="Foo" placeholder="Enter some value for Foo" class="required"/>      
      <br/>      
      <input name="Bar" placeholder="Enter some value for Bar"/>   
    </form>
  </xsl:template>
</xsl:stylesheet>
```

Of course, we also need to be able to save the data. We'll add a `Save` and `Cancel` button, styled with [Bootstrap](https://getbootstrap.com/2.3.2/scaffolding.html), leveraging QBO's [`ObjectBind` behavior](https://github.com/quandis/qbo3-Documentation/wiki/Custom-UI#objectbind-behavior):

``` xml
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
  <xsl:template match="/">
    <h1>Hello World</h1>
    <form data-behavior="Validator">
      <input name="Foo" placeholder="Enter some value for Foo" class="required"/>      
      <br/>      
      <input name="Bar" placeholder="Enter some value for Bar"/>   
      <div class="form-actions">
        <button type="button" class="btn btn-primary save" onclick="qbo3.getObject(this).invoke('Save', qbo3.toJson('FormEdit'), function() {{ qbo3.getObject('FormEdit').pop('Return'); }}"><i class="icon-ok icon-white"/> Save</button>
        <button type="button" class="btn" onclick="qbo3.getObject(this).pop('Return');"><i class="icon-remove"/> Cancel</button>
      </div>      
    </form>
  </xsl:template>
</xsl:stylesheet>
```