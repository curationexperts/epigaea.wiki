These are instructions for imports that create more than one type of object, or provide varying types of visibility among objects and their files, or other kinds of variety within your metadata and attached files. To learn how to create simple imports, see Import New Objects (https://github.com/curationexperts/epigaea/wiki/Import-New-Objects).

### Example One: Importing Five Individual Objects

#### Step One: Create an XML file with five record elements.

Inside a record's Metadata tag are the two tags that contain the bulk of the record's data: `<technical_metadata>` and `<mira_import>`. Mira_import must contain the `<tufts:filename></tufts:filename>` tag with a path to the file described by the record. `/Users/Imports/Sonnet_1.pdf`, for example.

Here is a sample XML file with 5 records in it. To prevent copy/paste errors, if you would like to use this file, click on [5_sample.xml](https://raw.githubusercontent.com/curationexperts/epigaea/master/docs/5_sample.xml) and "Save As."

#### Step Two: Create a New Import

Click Import Objects, from your Dashboard.

![Import Objects](nav-button.png)

Select the XML file you created that describes the five records from `choose file`, and click next.

![Choose XML](upload-xml.png)

That will take you to the Batch Status page, which will show you a warning that you need to supply files for the five records described in your xml, specifically, from the file paths in your `<mira_import><tufts:filename></tufts:filename></mira_import>` elements.

![Batch Status](batch-status-5.png)

Click the `add additional files to this batch` link to add those files. You'll be taken to a page that contains a list of the files you want to upload and buttons for uploading local files.

![Adding the five files](five-files-to-add.png)

Choose `Add Files` to add your five files.

![The five files have been added](five-files-added.png)

Then click the Add Files to Batch button to submit your complete Batch Import of xml and pdf files.

![Submit Batch](submit_batch_of_five.png)

You will be taken to another status page, showing the state of your import records. At first they will say "Queued".

![Queued Batch](batch-status-5-queued.png)

And when they have finished importing, the status will be "Completed".

![Completed Batch](batch-status-5-completed.png)

### Example Two: Importing An Object With Six Files, Setting One as Thumbnail

#### Step One: Create an XML file with one record element, and six file elements.

Here is a sample XML file with a record with six files in it, and one designated as the record's thumbnail. To prevent copy/paste errors, if you would like to use this file, click on [5_sample.xml](https://raw.githubusercontent.com/curationexperts/epigaea/master/docs/sonnet_with_special_thumbnail.xml) and "Save As."

#### Step Two: Create a New Import

The steps for creating the multiple file import are the same as those above for a multi-record import. In providing the tool with a complete set of files expected by the XML, you have done all you need to (the XML contains all of the data required to correctly create the record).

When you have successfully imported this record, your "Complete" status will look like this:

![Completed Batch](batch-status-thumbnail-completed.png)
