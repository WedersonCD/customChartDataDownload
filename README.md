# Custom Chart Data Download for Qlik Sense

A targeted export button for Qlik Sense visualizations.

## Project goal

Make exporting a specific chart easier for dashboard consumers. Instead of navigating the chart's export menus, users can click a configurable button on the sheet to request an image, PDF or Excel export of a referenced visualization.

## Technology stack

- JavaScript, jQuery and AMD modules.
- Qlik Sense Extension API, Capability/Visualization APIs.
- Qlik property-panel configuration and browser UI.

## Technical approach

- Retrieve the current Qlik application and target visualization by its object ID.
- Bind a button click handler to the selected export format.
- Request PNG using `exportImg`, PDF using `exportPdf`, or Excel-compatible OOXML using `exportData`.
- Open the export link returned by Qlik in the browser.

The extension does not implement its own rendering or export engine; it delegates to Qlik's supported visualization API. Export availability depends on the user's permissions and the target Qlik environment.

## Installation and usage

Package the extension files with the QEXT file at the ZIP root, import through Qlik Sense's supported extension workflow, and add the extension to a sheet. In the configuration property panel:

| Setting | Description |
| --- | --- |
| Object ID | ID of the visualization to export |
| button class | Qlik UI icon class |
| Buttom Label | Visible button label (as named in the current extension) |
| Data Label Position | Export format selector, labeled this way in the current property panel; choose PNG, XLSX or PDF |
| Width / Height | Output dimensions for PNG/PDF |

Confirm the target object is accessible, then click the button to request the export.

## Source files

- [customChartDataDownload.js](customChartDataDownload.js) — button and export behavior.
- [properties.js](properties.js) — configurable fields.
