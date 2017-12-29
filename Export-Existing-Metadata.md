MIRA supports metadata export for normalization and re-import and for harvesting by external systems.  A single file format is used for Metadata Export, Metadata Import, and Batch Object Import.  The file format is described in detail on the [MIRA XML Import Export Format](MIRA-XML-Import-Export-Format) page and a complete list of valid metadata terms can be found in the [MIRA Metadata Profile](https://github.com/curationexperts/epigaea/blob/master/docs/metadata_profile.md)

## Step One: Select Objects for Metadata Export 
Use the basic search or "Advanced Search" features to identify works you want to export. On the search results page, you can adjust the number of results displayed by clicking on the "10 per page" button and selecting more results per page.  You can then select individual works for export checking the box to the left of the record title. You can also choose all works displayed at once by clicking the checkbox in the heading column to the left of the blue buttons. The total number of items selected will be displayed in the results header.

NOTE: that collection records will not be exported; however, any selected EAD works will be exported. 

![Selecting Records](selecting-records.png)

## Step Two: Export Metadata
Once you have selected all the records you would like to export, click the "Export Metadata" button. Depending on how many records you have selected this may take a moment. 

![Export Button](export-button.png)

While your metadata download is being compiled you will be able to monitor the status from the **Batch Status** page. While in process, the **Download** field will read "N/A." 

![In Progress Export](inprogress-export.png)

When the export is done the status will read "Complete" and there will be a link next to the **Download** field. Clicking on the link will download the XML metadata file to your local computer. 

![Completed Export Download](export-download.png)