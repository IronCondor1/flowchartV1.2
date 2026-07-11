SPREADSHEET FLOWCHART STUDIO
============================

FILES
-----
index.html                         Main webpage
styles.css                         Visual design
app.js                             Workbook parser and SVG flowchart renderer
Custom_Flowchart_Data_Template.xlsx Sample workbook

LOCAL USE
---------
1. Keep all files in the same folder.
2. Open index.html in Microsoft Edge or Google Chrome.
3. Enter the expected folder name and workbook file name.
4. Select the workbook when the secure browser picker appears.
5. Select Create flowchart.
6. After editing and saving the workbook in Excel, select Refresh data.

IMPORTANT BROWSER SECURITY NOTE
-------------------------------
A normal webpage cannot open an arbitrary local path merely because the path was typed into a text box. The user must approve access through a file picker. Chromium-based browsers may retain the selected file handle during the current session, allowing the Refresh data button to reread the saved workbook.

GITHUB PAGES
------------
1. Create a GitHub repository.
2. Upload index.html, app.js, styles.css, and optionally the sample workbook.
3. In repository Settings > Pages, deploy from the main branch/root folder.
4. Open the generated GitHub Pages URL.
5. Select a workbook from your computer when prompted.

The workbook is processed in the browser. It is not uploaded by this app.

REQUIRED WORKSHEETS
-------------------
Nodes
Connections
Swimlanes
Styles

SUPPORTED FEATURES
------------------
- Process, decision, start/end, document, database, data/input, connector, and standard rectangular shapes
- Horizontal and vertical swimlane layouts
- Multiple outgoing branches from decision nodes
- Straight, elbow/orthogonal, and curved connectors
- Solid, dashed, and dotted line styles
- Node and connector labels
- Workbook-defined colors, widths, dimensions, text, tooltips, notes, status, visibility, and styles
- Pan, zoom, drag, filter, search, inspector, refresh, SVG export, and PNG export

INTERNET REQUIREMENT
--------------------
The current package loads the free SheetJS library from a CDN. Internet access is required when the page first loads. For a fully offline edition, download a local copy of xlsx.full.min.js and replace the script URL in index.html with the local filename.
