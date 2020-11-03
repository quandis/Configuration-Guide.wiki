[[_TOC_]]

# Overview

The XmlEngine processes XML documents.

- `Import Transform` can be used to transform the submitted XML to QBO XML
- Each XML node suffixed with "Item" must have a prefix with the name of a valid module
- Each XML node suffixed with "Item" is imported with the descendant nodes as parameters

# Parameters

TransformXsltID

- Numeric (Default is the template `Import Transform` ID)
- Must be supplied as a node within the submitted XML document

# File Mapping

Not supported.
