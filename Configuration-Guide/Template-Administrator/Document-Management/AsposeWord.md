[[_TOC_]]

# Overview

The `AsposeWord` plugin allows for merging data with a configured Microsoft Word document where mailings are enabled.

# Inject Data

There are two ways to inject data into a Microsoft Word document.

- Substitute values with text in the format of [[Column]] (e.g. [[FirstName]])
- Substitute values with Microsoft Word mail merge functionaility

# Layout

Having the proper layout of the PDF is important, especially when this PDF is being delivered to a client, or any other entity, such as a court.

Open a new Microsoft 2007 (or later) Word Document. If you have an existing document (Word, PDF, email, etc) with the desired text and layout, open it and copy and paste the entire contents into your new Word Document.

You will want to keep the existing document open to use as a reference point while you continue building your new document. If you do not have an existing document, you can simply begin typing and formatting your new document starting with the blank page.

When only simple blurbs of text such as paragraphs are needed in the PDF that will be produced, simply type out the paragraphs and/or sentences within the Word document, leaving placeholders for mapping of the data elements. Here is an example:

`Dear [[First Name]], [[Last Name]],
We have received your letter requesting a Short Payoff for the property located at [[Property Address]], [[City]], [[State]] [[Zip Code]], in the amount of [[Payoff Amount]].`

Using double-brackets around the placeholders will allow the data elements do be mapped appropriately, as described in Section 2.

In more complex PDFs, where proper alignment of multiple data elements being mapped in various locations throughout the resulting PDF is needed, the following instructions should be used.

It is recommended that you break the PDF out into sections, which will assist with positioning text and fields appropriately. For example, the following screenshot should be broken out into three sections; The header information should be broken out into its own section, with sections I & II in separate sections as well.

![PDF Screenshot1.png](/quandis/.attachments/PDF%20Screenshot1-102cb320-103e-4efd-bb6a-06cb65e6d4f7.png)

To ensure text and data placement consistency when building these sections, utilize Word's table feature and configure each cell appropriately. We will need to calculate the proper size of the table.

For the first section in the example provided above, we will need 8 rows and 9 columns (9x8). This is calculated by counting the number of rows in the section, then finding the highest number of elements found in any given row of the section, as shown using red numbers in the next two images:

![PDF Screenshot Rows.png](/quandis/.attachments/PDF%20Screenshot%20Rows-7275b3a9-b05c-41b3-bcf5-72498d5a1276.png)

![PDF Screenshot Columns.png](/quandis/.attachments/PDF%20Screenshot%20Columns-fba92698-da40-4757-b6ee-94fff3b7a9cb.png)

You may find that elements that will remain static in size can be combined, such as columns 4 & 5, as well columns 6 & 7. However, we will keep them separated for this example. In the Word Ribbon (Toolbar for Office versions prior to 2007), select "Insert", then "Table", and select the count of rows and columns that were just calculated (9 X 8). The maximum size table that Word allows to be inserted is 10 X 9, however, additional rows and columns can be added afterward.

![Word Screenshot InsertTable.png](/quandis/.attachments/Word%20Screenshot%20InsertTable-6e597148-d913-4747-bc79-60cca40392bc.png)

![Word Screenshot InsertColumns.png](/quandis/.attachments/Word%20Screenshot%20InsertColumns-83c10390-6f0e-4c19-a95b-c0555581da96.png)

We can now begin configuring the table by resizing rows and columns, as well as splitting and merging cells.

## Resize Rows and Columns

1. Place your cursor over of the edge of the Cell Box you would like to resize (the mouse arrow icon will change to the resize/diagonal arrow icon)
2. Click and hold while dragging to create the desired size.

## Split Cells

1. Right-click on the cell that needs to be split.
2. Click "Split Cells".
3. Enter the number of columns and/or rows that should be contained within that cell.

## Merge Cells

1. Highlight by clicking on a cell that should be merged.
2. While holding down the left mouse button, drag in the direction of the cells you would like to be me merged together.
3. Right-click on the highlighted cells, and select "Merge Cells".

In the example below, the first row was doubled in height, and all cells were merged together, then the cells in the remaining rows were resized to fit the text for the first section of the sample PDF.

![Word Screenshot Table CellAdjustment.png](/quandis/.attachments/Word%20Screenshot%20Table%20CellAdjustment-5f8b193d-c719-4521-b05a-c9f3ecf598f4.png)

Now we can begin entering the static text in the appropriate cells.  Use Word's text formatting (size, font, alignment, etc) to match the sample PDF.

![Word Screenshot Table Text.png](/quandis/.attachments/Word%20Screenshot%20Table%20Text-9e08ec5e-fcfb-4efd-b100-6196fcf08540.png)

Static images can also be embedded.  For example, if a logo was needed in the top-left area of the page, the first row could be split into two cells, and the image simply copied and pasted, then re-sized to fit appropriately.  In this example, we've inserted the Quandis logo into the top left cell:

![image.png](/quandis/.attachments/image-328ce3db-16fa-41bb-97eb-c78cb1f96acd.png)

Now we will remove all borders from the table, and underline the appropriate cells.

Underlining can be handled two ways:

1. If the width of the underlining should match the width of the text, then highlight the cell and select the underline icon ("U" in 2007 and later versions of Word).
![image.png](/quandis/.attachments/image-672879ae-bc3a-40b2-b637-94d8eaf92fe9.png)

2. If the width of the underlining should be static, right-click on the cell and select "Borders and Shading", then select the bottom underline option.
![Word Screenshot CellFormat.png](/quandis/.attachments/Word%20Screenshot%20CellFormat-5a892cad-cca0-48ab-9d21-9c6aced7633e.png)

Each underlining method can be seen in the following example:
![image.png](/quandis/.attachments/image-9593f189-58ec-4dff-85cc-8505bcc42857.png)


Even though the borders are no longer displayed, re-sizing rows, columns and cells, as well as splitting and merging cells can still be conducted.

In some scenarios, such as comparable grids in BPOs, borders will be required. An example of this is provided below.

![image.png](/quandis/.attachments/image-b4194321-19a6-43b6-942d-7a7b617df57b.png)

Once you've mastered the process of laying out the Word document to match the original sample, creating and managing templates will become routine.
