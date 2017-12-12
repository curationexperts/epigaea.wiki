The MIRA application also makes it possible to use import services to update metadata on records already existing within the repository. The process is similar to importing new objects. Again, you will need an XML file. However, this time you will not be providing a file to upload. Instead, you will be providing a unique identifier for the record you wish to update, along with the metadata to add or replace. 

**NOTE:** The recommended best practice for producing this file would be to first, export metadata for the records you want to update, make changes to the file, and then import it. 


## Step One: Export XML for Existing Records
Steps to batch export XML can be found on the Wiki here.

There are a few reasons we recommend updating a fresh export of the object metadata. First, this ensures you are working with the most up-to-date data. When you import your updated XML the application will overwrite the metadata that's there. It's toast. That's why it is a good idea to save a copy of your export file, just in case you need to return something to its original state. 

The second reason is, even if you only need to make changes to one field, **your updated XML must include all of the original metadata fields associated with the object.** That is, if you wish to keep them. For example, if the abstract is missing in your updated XML file, the abstract will be removed from the record.


## Step Two: Update the XML
The primary structural difference between the XML you use to import a new object and the XML you use to update one has to do with the filename. Remove the `<tufts:filename> </tufts:filename>` and replace it with `<terms:id> </terms:id>` and the item ID for the record you want to update. For multiple records, you will need to do this switcheroo in each `<record>` node.

One of the places you can find the item ID is by doing a catalog search. 

![Import Button](import-metadata-button.png)


## Step Three: Import Updated XML
You can import the XML into MIRA via the **Raw Metadata Batch Replacement** page. You can get reach this page from the administrative dashboard, in the left-hand column of tasks under the heading "Import/Export." Click on Import Metadata.

![Import Button](import-metadata-button.png)