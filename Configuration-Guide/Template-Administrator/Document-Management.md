[[_TOC_]]


#Overview

Document Management provides the ability to generate, deliver, store, and manage documents.

# Home Page

The `Document` Home Page works in accordance with [Home Pages](/Configuration-Guide/Template-Administrator#home-pages).

# Summary Page

The `Document` Summary Pages work in accordance with [Summary Pages](/Configuration-Guide/Template-Administrator#summary-pages).

- [Custom Types](/Configuration-Guide/Template-Administrator/Properties#Custom-Types)
- [Custom Statuses](/Configuration-Guide/Template-Administrator/Properties#Custom-Statuses)
- [Extranet](/Configuration-Guide/Template-Administrator/Properties#Extranet)
- [Method](/Configuration-Guide/Template-Administrator/Properties#method)
- [Repeatability](/Configuration-Guide/Template-Administrator/Properties#Repeatability)

| **Custom Option** | **Description** |
| - | - |
| Copy | Copy the `Document` template to a new template. |
| Generate | Generate a document by entering a valid `ID` of the related module. |
| Test Data | Generate test data which can be used with Microsoft Word as a data file to create a template. |

# Plugins

Document Management includes plugins for commonly used functionality and third parties.

## Imaging

Set the `Initial Storage` and/or `Archive Storage` for a `Document` template to determine where the document should live.

| **Initial/Archive Storage** | **Description** |
| - | - |
| [AmazonS3](/Configuration-Guide/Template-Administrator/Document-Management/AmazonS3) | Remotely via Amazon S3 Simple Storage Service. |
| [Cached](/Configuration-Guide/Template-Administrator/Document-Management/CachedFile) | Cached locally from another repository. |
| [Distributed](/Configuration-Guide/Template-Administrator/Document-Management/DistributedFile) | A comma delimited list of file storage names to write a document. |
| [FTP](/Configuration-Guide/Template-Administrator/Document-Management/FTPFile) | Remotely via a FTP, FTPS or SFTP accessible server. |
| [Internet](/Configuration-Guide/Template-Administrator/Document-Management/InternetFile) | Reference to a document stored on the Internet. |
| [Local](/Configuration-Guide/Template-Administrator/Document-Management/LocalFile) | Locally on a web or application server. |
| [UNC](/Configuration-Guide/Template-Administrator/Document-Management/UNCFile) | Remotely via a UNC accessible server. |

## Mail Merge

Set the `Plugin` property for a `Document` template to allow generating formatted documents with merged data.

| **Plugin** | **Description** |
| - | - |
| [Aspose-Xml](/Configuration-Guide/Template-Administrator/Document-Management/Aspose%2DXml) | Merge an XMLReader with a Microsoft Word document. |
| [AsposeWord](/Configuration-Guide/Template-Administrator/Document-Management/AsposeWord) | Merge a dataset with a Microsoft Word document. |
| [CellsEngine](/Configuration-Guide/Template-Administrator/Document-Management/CellsEngine) | Merge QBO data with a Microsoft Excel spreadsheet. |
| [DelimitedGenerator](/Configuration-Guide/Template-Administrator/Document-Management/DelimitedGenerator) | Merge a dataset into a delimited file. |
| [FixedWidthGenerator](/Configuration-Guide/Template-Administrator/Document-Management/FixedWidthGenerator) | Merge a dataset into a fixed width file. |
| [MapGenerator](/Configuration-Guide/Template-Administrator/Document-Management/MapGenerator) | Merge an XMLReader with an XSLT transform to generate an HTML file with embedded Google Maps. |
| [PdfEdit](/Configuration-Guide/Template-Administrator/Document-Management/PdfEdit) | Remove unwanted text from existing PDF documents. |
| [PDFForm](/Configuration-Guide/Template-Administrator/Document-Management/PDFForm) | Use ITextReader to merge QBO data with a PDF document by substituting values with column or XML node names. |
| [PdfMerge](/Configuration-Guide/Template-Administrator/Document-Management/PdfMerge) | Merge existing PDF documents into a single document. |
| [PdfSplit](/Configuration-Guide/Template-Administrator/Document-Management/PdfSplit) | Split an existing PDF `Document` into child documents for each page. |
| [XhtmlGenerator](/Configuration-Guide/Template-Administrator/Document-Management/XhtmlGenerator) | Merge parameters with an XSLT transform to generate an HTML file. |
| [ZipGenerator](/Configuration-Guide/Template-Administrator/Document-Management/ZipGenerator) | Zip documents into a compressed file stored as a `Document`. |

## Mailings

Set the `Outbound Service` and/or `Return Service` properties for a `Document` template to track the delivery of documents using a print-and-mail vendor.

Outbound and return properties for a `Document` include:

- Tracking number
- Due date
- Received date

| **Outbound/Return Service** | **Description** |
| - | - |
| [AddressTracker](/Configuration-Guide/Template-Administrator/Document-Management/AddressTracker) | Creates a tracking mailing `Contact` used for tracking a document being mailed. |
| [USPSCertified](/Configuration-Guide/Template-Administrator/Document-Management/USPSCertified) | Creates a certified mailing `Contact` used for tracking a document being mailed with USPS. |

## OCR and Classification

Document Management includes an interface for Optical Character Recognition (OCR) and is typically used to classify documents using the [TextParsingEngine](/Configuration-Guide/Template-Administrator/Scoring/TextParsingEngine).

- The default plugin leverages the Google Drive OCR engine
