These are instructions for imports that create more than one type of object, or provide varying types of visibility among objects and their files, or other kinds of variety within your metadata and attached files. To learn how to create simple imports, see Import New Objects (https://github.com/curationexperts/epigaea/wiki/Import-New-Objects).

### Example One: Importing Five Individual Objects

#### Step One: Create an XML file with five record elements. 

Inside a record's Metadata tag are the two tags that contain the bulk of the record's data: `<technical_metadata>` and `<mira_import>`. Mira_import must contain the `<tufts:filename></tufts:filename>` tag with a path to the file described by the record. `/Users/Imports/Sonnet_1.pdf`, for example.