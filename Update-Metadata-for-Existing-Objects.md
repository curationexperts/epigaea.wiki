The MIRA application also makes it possible to use import services to update metadata on records already existing within the repository. The process is similar to importing new objects. Again, you will need an XML file. However, this time you will not be providing a file to upload. Instead, you will be providing a unique identifier for the record you wish to update, along with the metadata to add or replace. 

**NOTE:** The recommended best practice for producing this file would be to first, export metadata for the records you want to update, make changes to the file, and then import it. 


## Step One: Export XML for Existing Records
Steps to batch export XML can be found on the Wiki here.

There are a few reasons we recommend updating a fresh export of the object metadata. First, this ensures you are working with the most up-to-date data. When you import your updated XML the application will overwrite the metadata that's there. It's toast. That's why it is a good idea to save a copy of your export file, just in case you need to return something to its original state. 

The second reason is, even if you only need to make changes to one field, **your updated XML must include all of the original metadata fields associated with the object.** That is, if you wish to keep them. For example, if the abstract is missing in your updated XML file, the abstract will be removed from the record.


## Step Two: Update the XML
The primary structural difference between the XML you use to import a new object and the XML you use to update one has to do with the filename. Remove the `<tufts:filename> </tufts:filename>` and replace it with `<terms:id> </terms:id>` and the item ID for the record you want to update. For multiple records, you will need to do this switcheroo in each `<record>` node.

One of the places you can find the item ID is by doing a catalog search. 

![Item ID](terms-id.png)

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
          <terms:id>b5644r52v</terms:id>
          <tufts:visibility>open</tufts:visibility>
          <model:hasModel>Pdf</model:hasModel>
          <dc:title>The Project Gutenberg EBook of Sonnets from the Portuguese by Elizabeth Browning</dc:title>
          <tufts:displays_in>dl</tufts:displays_in>
          <dc11:description>
            This eBook is for the use of anyone anywhere at no cost and with almost no restrictions whatsoever. You may copy it, give it away or re-use it under the terms of the Project Gutenberg License included with this eBook or online at www.gutenberg.net</dc11:description>
          <dc:abstract>
            I thought once how Theocritus had sung Of the sweet years, the dear and wished-for years, Who each one in a gracious hand appears To bear a gift for mortals, old or young:</dc:abstract>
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
    <record>
      <metadata>
        <mira_import>
          <terms:id>gf06g267d</terms:id>
          <tufts:visibility>open</tufts:visibility>
          <model:hasModel>Pdf</model:hasModel>
          <dc:title>Volume 2: Sonnets from the Portuguese by Elizabeth Browning</dc:title>
          <tufts:displays_in>dl</tufts:displays_in>
          <dc11:description>
            I thought once how Theocritus had sung Of the sweet years, the dear and wished-for years, Who each one in a gracious hand appears To bear a gift for mortals, old or young:</dc11:description>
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


## Step Three: Import Updated XML
You can import the XML into MIRA via the **Raw Metadata Batch Replacement** page. You can get reach this page from the administrative dashboard, in the left-hand column of tasks under the heading "Import/Export." Click on Import Metadata.

![Import Button](import-metadata-button.png)