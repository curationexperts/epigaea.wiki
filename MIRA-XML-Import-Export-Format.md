Document Structure
-------------------

The MIRA XML format for import and export structures records using a subset of the OAI-PMH [ListRecords](http://www.openarchives.org/OAI/openarchivesprotocol.html#ListRecords) response format. 

A valid document consists of a root `<OAI-PMH>` node, and a `<ListRecords>` containing a zero or more `<record>`  
tags. Each record *must* have a `<mira_import>` tag 

MIRA Import Metadata
--------------------

Metadata within a `<mira_import>` is defined according to the [Tufts FC4 metadata implementation](https://docs.google.com/spreadsheets/d/1T3EXUvi0IdkRNxsrYrmg4Yx5hDoa5M_IpvBYlzXhrDA/edit).



Developer Notes
---------------

Terms added to the Tufts models with `property :term, predicate: RDF::URI('http://example.com/term')` are automatically supported by the import/export process. 

`Tufts::MiraXmlMapping` will attempt to infer the namespace from the predicate using `#qname`. In practice, this means an `RDF::Vocabulary` must be defined; e.g. the following sets the namespace `xmlns:scholarsphere="http://scholarsphere.psu.edu/ns#`:

```ruby
class Scholarsphere < RDF::Vocabulary('http://scholarsphere.psu.edu/ns#')
end
```

Terms without namespaces will be ignored. 