# 

Welcome to marc2bibframe2, a XSLT 1.0 application for converting [MARCXML](http://www.loc.gov/standards/marcxml/) to
[BIBFRAME 2.0](http://www.loc.gov/bibframe/). 

The expected input is a MARCXML record or collection, and
the output is an XML document expressing the data as a set of RDF
triples in the [striped](http://www.w3.org/2001/10/stripes/) RDF/XML
syntax. In addition, there is a sample configuration for the
[Metaproxy](http://www.indexdata.com/metaproxy/) search gateway server
from [Index Data](http://www.indexdata.com), showing the integration
of the application with Metaproxy to provide both a "static"
conversion of MARC records and an "active" conversion that attempts to
resolve identifiers for configured entities.

The specification for the conversion has been published by the Library
of Congress at http://www.loc.gov/bibframe/mtbf/.
