[[_TOC_]]

# Overview

The TextParsingEngine performs analytics leveraging Optical Character Recognition (OCR) against a document.

- Requires an [OCR and Classification](/quandis/Configuration-Guide/wiki/Template-Administrator/Document-Management#OCR-and-Classification) plugin to be installed

# Extract Data

There are two ways to extract data from a document into an `Item`.

- [Text Parsing](#Text-Parsing)
- [Regular Expression](#Regular-Expression)

> Note: {Newline} can be used to identify carriage returns within the document.

## Text Parsing

Retrieve a value by specifying the before and after text for the `Prompt`.

- A regular expression will be applied based on the `Value Type` of the `Item`
- `Item` value will be set to the text and Confidence will be set to **100**
- Status of the `Item` will be set for invalid or multiple matches
  - **No Match** will set the Confidence to **0**
  - **Multiple Matches** will set the Confidence to **100 - (25 * match count)**
  - **Parsing error** will set the Confidence to **0**

| **Example** | **Description** |
| - | - |
| Some text{Value}some other text | Populate the `Item` with the value between **Some text** and **some other text**. |
| Some text{Value}{Newline} | Populate the `Item` with the value between **Some text** and a carriage return. |
| {Newline}{Value}some other text | Populate the `Item` with the value between a carriage return and **some other text**. |

## Regular Expression

Use a regular expression to identify a value for the `Prompt`.

- The `Value Type` of the `Item` must be set as **Boolean**
- Confidence will be set to **100**
- Status of the `Item` will be set based on the result
  - **Match** will return **True** for the `Item`
  - **No Match** will return **False** for the `Item`
  - **Multiple Matches** will return **True** for the `Item`

| **Example** | **Description** |
| - | - |
| (\d{1,2}([.\-/])\d{1,2}([.\-/])\d{4}) | Populate the `Item` with **True** if the text contains a date in the format of mm/dd/yyyy. |
