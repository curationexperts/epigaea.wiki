Sample Metadata files
---------------------

You can find some [sample metadata XML files](https://github.com/curationexperts/epigaea/tree/master/docs) here.

Document Structure
-------------------

The MIRA XML format for import and export structures records using a subset of the OAI-PMH [ListRecords](http://www.openarchives.org/OAI/openarchivesprotocol.html#ListRecords) response format. 

A valid document consists of a root `<OAI-PMH>` node, and a `<ListRecords>` containing a zero or more `<record>`  
tags. Each record *must* have a `<mira_import>` tag containing the document metadata.

MIRA Import Metadata
--------------------

Metadata within a `<mira_import>` is defined according to the [Tufts FC4 metadata specification](https://github.com/curationexperts/epigaea/blob/master/docs/metadata_spreadsheet.md). 

Additionally, there are several internal metadata tags: `<terms:id>`, `<terms:filename>`, `<model:hasModel>`, `<fcrepo4:created>`, and `<fcrepo4:lastModified>`. How terms are handled varies slightly across MIRA's various import and export features:

|                 | <terms:id> | <terms:filename> | <model:hasModel> | <fcrepo4:created> | <fcrepo4:lastModified> |
|-----------------|----------|-----------|----------|----------|----------|
| Archival Import | ignored  | required  | required | ignored  | ignored  |
| Metadata Import | required | ignored   | ignored  | ignored  | ignored  |
| Metadata Export | exported | ignored   | exported | exported | exported |

```xml
        <mira_import xmlns:model="info:fedora/fedora-system:def/model#" xmlns:fcrepo4="http://fedora.info/definitions/v4/repository#" xmlns:iana="http://www.iana.org/assignments/relation/" xmlns:marcrelators="http://id.loc.gov/vocabulary/relators/"                         
xmlns:dc="http://purl.org/dc/terms/" xmlns:fedoraresourcestatus="http://fedora.info/definitions/1/0/access/ObjState#" xmlns:scholarsphere="http://scholarsphere.psu.edu/ns#" xmlns:opaquehydra="http://opaquenamespace.org/ns/hydra/"                                            
xmlns:bibframe="http://bibframe.org/vocab/" xmlns:dc11="http://purl.org/dc/elements/1.1/" xmlns:ebucore="http://www.ebu.ch/metadata/ontologies/ebucore/ebucore#" xmlns:premis="http://www.loc.gov/premis/rdf/v1#" xmlns:mads="http://www.loc.gov/mads/rdf/v1#"                   
xmlns:terms="http://dl.tufts.edu/terms#" xmlns:edm="http://www.europeana.eu/schemas/edm/" xmlns:foaf="http://xmlns.com/foaf/0.1/" xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#">                                                                                            
          <terms:id>7s75dc36z</terms:id>                                                                                                                                                                                                                                         
          <model:hasModel>Pdf</model:hasModel>                                                                                                                                                                                                                                   
          <fcrepo4:created>2017-10-10T21:19:46+00:00</fcrepo4:created>                                                                                                                                                                                                           
          <fcrepo4:lastModified>2017-10-10T21:19:46+00:00</fcrepo4:lastModified>                                                                                                                                                                                                 
          <marcrelators:dpt>Leberkas tongue shankle ball tip pork chop pastrami rump boudin.</marcrelators:dpt>                                                                                                                                                                  
          <dc:title>I Married a Electric Ninjas</dc:title>
        </mira_import>
```

Valid Values for Metadata Fields
---------------
NOTE: all text values are case-sensitive

| XML Tag | UI Label | Possible Values (XML) | Notes |
|---------|----------|------------|-------|
| tufts:filename | n/a | The name of the file you want to attach to the work. | `<tufts:filename type=representative> Oral_History.wav </tufts:filename>` <br /> The `type` attribute can be set to: `representative`, `thumbnail` `transcript` | 
| tufts:visibility | Public, Tufts University, Private | `open`, `authenticated`, `restricted` | Corresponds to these labels in the UI: Public, Tufts University, Private.  If this tag is missing from the XML file, the work will default to `restricted` visibility. | 
| model:hasModel | n/a | `Pdf`, `Audio`, `Video`, `Ead`, `Tei`, `GenericObject`, `Image`, `VotingRecord`, `Rcr` | These values are case-sensitive.  For example, "Pdf" cannot be written as "PDF" or "pdf". |
| dc:type | Resource Type | The possible values are the "id" fields in the [Resource Types file](https://github.com/curationexperts/epigaea/blob/master/config/authorities/resource_types.yml) | For example, if you want "image" type, then the value in the XML file should be: `http://purl.org/dc/dcmitype/Image` |
| edm:rights | Rights | The possible values are the "id" fields in the [Rights Statement file](https://github.com/curationexperts/epigaea/blob/master/config/authorities/rights_statements.yml) | For example, if you want "Attribution 2.0 Generic" rights statement, then the XML file should contain: `http://creativecommons.org/licenses/by/2.0` |
| tufts:displays_in | Displays In | The possible values are listed in the [Displays file](https://github.com/curationexperts/epigaea/blob/master/config/authorities/displays.yml) | |
| tufts:memberOf | In Collection | Possible values are any collection id. | The collection must exist already. You cannot create a new collection during batch import. |
| dc:modified | Date Modified | | Don't use this field.  Anything you put in the XML will be overridden by Hyrax |
| dc:dateSubmitted | Date Submitted | | Don't use this field.  Anything you put in the XML will be overridden by Hyrax |

Developer Notes
---------------

Terms added to the Tufts models with `property :term, predicate: RDF::URI('http://example.com/term')` are automatically supported by the import/export process. 

`Tufts::MiraXmlMapping` will attempt to infer the namespace from the predicate using `#qname`. In practice, this means an `RDF::Vocabulary` must be defined; e.g. the following sets the namespace `xmlns:scholarsphere="http://scholarsphere.psu.edu/ns#`:

```ruby
class Scholarsphere < RDF::Vocabulary('http://scholarsphere.psu.edu/ns#')
end
```

Terms without namespaces will be ignored. 