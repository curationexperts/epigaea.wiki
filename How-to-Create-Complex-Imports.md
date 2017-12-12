These are instructions for imports that create more than one type of object, or provide varying types of visibility among objects and their files, or other kinds of variety within your metadata and attached files. To learn how to create simple imports, see Import New Objects (https://github.com/curationexperts/epigaea/wiki/Import-New-Objects).

### Example One: Importing Five Individual Objects

#### Step One: Create an XML file with five record elements. 

Inside a record's Metadata tag are the two tags that contain the bulk of the record's data: `<technical_metadata>` and `<mira_import>`. Mira_import must contain the `<tufts:filename></tufts:filename>` tag with a path to the file described by the record. `/Users/Imports/Sonnet_1.pdf`, for example.

See this [Sample XML describing five records](docs) for reference.

#### Step Two: Create a New Import

Click Import Objects, from your Dashboard.

![Import Objects](import-metadata-button.png)

Choose your XML describing Five Records from choose file, and click next.

[Link to screenshot of choose file]

The Batch Status page will show you a warning that you need to supply files for the five records described in your xml, specifically, from the file paths in your `<mira_import><tufts:filename></tufts:filename></mira_import>` elements.

![Batch Status](batch_status_five_records.png)

Click `add additional files to this batch` link to add those files. You'll be taken to a page that contains a list of the files you want to upload and buttons for uploading local files. Choose `Add Files` to add your five files, then Add Files to Batch to submit your complete Batch Import of xml and pdf files.

[Link to screenshot of adding files]
