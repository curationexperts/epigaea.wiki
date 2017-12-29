In order to import objects into the MIRA application you need to create an XML import manifest. This file contains a record corresponding to each new work you want to create.  Each record includes the filename or filenames that should be uploaded and attached to the work along with metadata describing the work. To create works, you first upload the XML import manifest and then select and upload the corresponding content files.

## Step One: Create an XML manifest
You can find the full details of the manifest specification on the [MIRA XML Import Export Format](MIRA-XML-Import-Export-Format) page.  We'll walk-through a simple example here.  You can download this file and edit yourself by right-clicking on [sonnets.xml](https://raw.githubusercontent.com/curationexperts/epigaea/master/docs/sonnets.xml) and choosing "Save As." Additional samples for multi-file and multi-work imports are also linked to the [MIRA XML Import Export Format page](MIRA-XML-Import-Export-Format).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH
  xmlns="http://www.openarchives.org/OAI/2.0/"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:model="info:fedora/fedora-system:def/model#"
  xmlns:fcrepo4="http://fedora.info/definitions/v4/repository#"
  xmlns:iana="http://www.iana.org/assignments/relation/"
  xmlns:marcrelators="http://id.loc.gov/vocabulary/relators/"
  xmlns:dc="http://purl.org/dc/terms/"
  xmlns:fedoraresourcestatus="http://fedora.info/definitions/1/0/access/ObjState#"
  xmlns:scholarsphere="http://scholarsphere.psu.edu/ns#"
  xmlns:opaquehydra="http://opaquenamespace.org/ns/hydra/"
  xmlns:bibframe="http://bibframe.org/vocab/"
  xmlns:dc11="http://purl.org/dc/elements/1.1/"
  xmlns:ebucore="http://www.ebu.ch/metadata/ontologies/ebucore/ebucore#"
  xmlns:premis="http://www.loc.gov/premis/rdf/v1#"
  xmlns:mads="http://www.loc.gov/mads/rdf/v1#"
  xmlns:tufts="http://dl.tufts.edu/terms#"
  xmlns:edm="http://www.europeana.eu/schemas/edm/"
  xmlns:foaf="http://xmlns.com/foaf/0.1/"
  xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
  xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/ http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <ListRecords>
    <record>
      <metadata>
        <mira_import>
         <tufts:filename>Sonnet_1.pdf</tufts:filename>
         <tufts:visibility>open</tufts:visibility>
         <model:hasModel>Pdf</model:hasModel>
         <dc:title>The Project Gutenberg EBook of Sonnets from the Portuguese
by Browning</dc:title>
         <tufts:displays_in>dl</tufts:displays_in>
         <dc11:description>
           This eBook is for the use of anyone anywhere at no cost and with
almost no restrictions whatsoever.  You may copy it, give it away or
re-use it under the terms of the Project Gutenberg License included
with this eBook or online at www.gutenberg.net</dc11:description>
         <dc:abstract>
           I thought once how Theocritus had sung
Of the sweet years, the dear and wished-for years,
Who each one in a gracious hand appears
To bear a gift for mortals, old or young:</dc:abstract>
         <dc11:creator>Browning, Elizabeth Barrett</dc11:creator>
         <dc:publisher>Caradoc Press</dc:publisher>
         <dc:created>09/14/2002</dc:created>
         <dc:available>02/26/2017</dc:available>
         <dc:type>http://purl.org/dc/dcmitype/Text</dc:type>
         <dc:format>application/pdf</dc:format>
         <mads:PersonalName>Browning, Elizabeth</mads:PersonalName>
         <mads:CorporateName>PROJECT GUTENBERG</mads:CorporateName>
         <dc:subject>Poetry</dc:subject>
         <dc:subject>Portuguese</dc:subject>
         <dc:subject>Sonnets</dc:subject>
         <dc:subject>Project Gutenberg</dc:subject>
        </mira_import>
      </metadata>
    </record>
  </ListRecords>
</OAI-PMH>
```
### Required fields
The following fields are required for each new work you want to create:
* Specify a filename in `<tufts:filename>`
* Specify a title in `<dc:title>`
* Specify a discovery portal in `<tufts:displays_in>`
  * Valid options include: `nowhere`, `dl`, `trove`, `tisch`, `perseus`, `elections`
* Specify a work type in `<model:hasModel>`
  * Valid options include: `Audio`, `Ead`, `GenericObject`, `Image`, `Pdf`, `Rcr`, `Tei`, `Video`, and `VotingRecord`. **Note:** *these entries are case sensitive*.

### Visibility
You can also set the visibility for the new work by providing `tufts:visibility` element, like this:
```xml
<tufts:visibility>open</tufts:visibility>
```

Valid options are:
* `open` (creates a work which is Public)
* `authenticated` (creates a work restricted to authenticated Tufts University users)
* `restricted` (creates a Private work)

If this tag is missing from the XML file, the work will default to `restricted` (Private) visibility.

### Other metadata
All other fields are optional. See the complete [MIRA Metadata Profile](https://github.com/curationexperts/epigaea/blob/master/docs/metadata_profile.md) for all valid options. This is a simple example, with only one record. You may include as many records as you want. Put each new record in its own ` <record>`.

### Complex Imports - Sample XML Files

Here are some examples of more complicated XML documents:

  * [Specifying a Thumbnail](https://raw.githubusercontent.com/curationexperts/epigaea/master/docs/sample-with-thumbnail.xml)
  * [Varying Visibility Among Records](https://raw.githubusercontent.com/curationexperts/epigaea/master/docs/5_samples-mixed-visibility.xml)
  * [All the Models, varied file types and visibility](https://raw.githubusercontent.com/curationexperts/epigaea/master/docs/mixed_models_sample.xml)


## Step Two: Import the XML file
Once you have created your XML file (and have gathered the related object(s)), you can import the XML into MIRA via the Archival Content Batch Import page. You can get reach this page from the admin dashboard, in the left-hand column of tasks under the heading "Import/Export." Click on Import Objects.

![Import Objects](nav-button.png)

From the **Archival Content Batch Import** page select Choose File. Navigate to your XML file and select it. Click Next.

![XML Import](upload-xml.png)

This will take you to the **Batch Status** page. The yellow warning notification indicates that your metadata has uploaded and you can now upload the files listed.

![Attach Files](attach-files.png)

Click 'add additional files to batch' to reach the **Upload Files** screen. Click 'Add Files...' and navigate as necessary. After the files complete upload click, "Add Files to Batch."

![Attach Files](add-to-batch.png)

When your files have been successfully uploaded you will see a green notification at the top of the **Batch Status** page. Click the 'x' to dismiss this banner. From this page you will be able to see when your batch is 'waiting,' 'in progress' and 'complete.'

![Attach Files](batch-status.png)

Imported records will be listed in the queue at the bottom of the page. When all the background jobs have finishing running each record in your batch will have an Item ID.

![Attach Files](batch-complete.png)

Select the Item ID to navigate to the *single item view* page for each record. This page should display the metadata from your XML. You can also see the records Visibility and Publish status following the record's title.

![Single Item View](single-item-view.png)