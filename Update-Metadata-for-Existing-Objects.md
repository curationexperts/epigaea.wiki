The MIRA application also makes it possible to use import services to update metadata on records already existing within the repository. The process is similar to importing new objects. Again, you will need an XML file. However, this time you will be providing a unique identifier for each record you wish to update, along with the metadata to add or replace. 

**NOTE:** The recommended best practice for producing this file would be to first, export metadata for the records you want to update, make changes to the file, and then import it. 


## Step One: Export XML for Existing Records
Steps to batch export XML can be found on the Wiki [here](Export-Metadata-for-Existing-Objects).

There are a few reasons we recommend updating a fresh export of the object metadata. First, this ensures you are working with the most up-to-date data. When you import your updated XML the application will overwrite the metadata that's there, so it's a good idea to save a copy of your export file, just in case you need to return something to its original state. 

The second reason is, even if you only need to make changes to one field, **your updated XML must include all of the original metadata fields associated with the object.** For example, if the abstract is missing in your updated XML file, the abstract will be removed from the record.


## Step Two: Update the XML
The primary structural difference between the XML you use to import a new object and the XML you use to update one has to do with the filename. Remove the `<tufts:filename> </tufts:filename>` and replace it with `<tufts:id> </tufts:id>` and the item ID for the record you want to update. For multiple records, you will need to make this change in each `<record>` node. If you start by exporting metadata from MIRA, that export file pre-populated with the appropriate `<tufts:id>` elements.

One of the places you can find the item ID is by doing a catalog search. 

![Item ID](terms-id.png)

Below is a snapshot of a code snippet for an updated XML file with two records. Notice the item IDs.

![Tufts ID](tufts-id.png)

## Step Three: Import Updated XML
When you are satisfied with your updates, import the XML via the **Raw Metadata Batch Replacement** page. You will need to log into the MIRA application and navigate to the admin dashboard. The feature is called, "Import Metadata" and can be found in the left-hand column of tasks under the heading "Import/Export." Click on Import Metadata.

![Import Button](import-metadata-button.png)

From this point on the process is very similar to New Object Import except that you will not be attaching files. From the Raw Metadata Batch Replacement page, select the updated XML file for upload. 

![Raw Metadata Batch Replacement](raw-import.png)

While the batch is being processed you can view progress on the **Batches** page. The page may not load with your import at the top of the queue. Use the ID sort order filter to force the most recent import (hopefully, yours) to the top of the list.

![In Progress Raw Metadata Batch Replacement](inprogress-raw.png)

When the status reads 'Complete,' click on the item ID to go to the Batch status page. This view will give you a queue of all the records that were updated. From here you can go into each record to confirm the update was successful.

![Completed Raw Metadata Batch Replacement](raw-completed.png)
