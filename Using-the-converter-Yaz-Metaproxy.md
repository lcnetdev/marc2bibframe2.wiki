##Yaz

##Metaproxy

## Active record conversion

Active conversion of records - resolving URIs for elements of the
RDF/XML output from authoritative sources, like the Library of Congress
Name Authority File, is achieved through a retrieval tool conversion
in the [YAZ toolkit](http://www.indexdata.com/yaz).

The retrieval tool in YAZ is driven by an XML configuration,
documented in the
[YAZ User's Guide and Reference](http://www.indexdata.com/yaz/doc/tools.retrieval.html).
The YAZ conversion for RDF/XML is called `rdf-lookup`, and the
configuration looks like this:

```xml
<backend syntax="xml" name="rdf-lookup">
  <xslt stylesheet="xsl/marc2bibframe2.xsl"/>
  <rdf-lookup debug=1>
    <namespace prefix="bf" href="http://id.loc.gov/ontologies/bibframe/" />
    <namespace prefix="bflc" href="http://id.loc.gov/ontologies/bflc/"/>
    <lookup xpath="//bf:contribution/bf:Contribution/bf:agent/bf:Agent">
      <key field="bflc:name00MatchKey"/>
      <key field="bflc:name01MatchKey"/>
      <key field="bflc:name11MatchKey"/>
      <server url="http://id.loc.gov/authorities/names/label/%s" method="HEAD"/>
    </lookup>
  </rdf-lookup>
</backend>
```

From the YAZ User's Guide:
>The debug=1 attribute tells the filter to add XML comments to the key
>nodes that indicate what lookup it tried to do, how it went, and how
>long it took.  The namespace prefix bf: is defined in the namespace
>tags. These namespaces are used in the xpath expressions in the
>lookup sections.  The lookup tag specifies one tag to be looked
>up. The xpath attribute defines which node to modify. It may make use
>of the namespace definitions above.  The server tag gives the URL to
>be used for the lookup. A %s in the string will get replaced by the
>key value. If there is no server tag, the one from the preceding
>lookup section is used, and if there is no previous section, the
>id.loc.gov address is used as a default. The default is to make a GET
>request, this example uses HEAD.

With this configuration saved as record-conv.xml, you could perform an
active conversion of a MARCXML file using the
[yaz-record-conv](http://www.indexdata.com/yaz/doc/yaz-record-iconv.html)
utility like so:

    yaz-record-conv record-conv.xml test/data/marc.xml

The rdf-lookup conversion support was first introduced in YAZ v5.19.0.
YAZ 5.20.0 provided a significant performance improvement for HEAD
requests, so using that version or higher is highly recommended.

## Metaproxy integration
Both the static and active conversions can be easily integrated into
Index Data's [Metaproxy](http://www.indexdata.com/metaproxy)
metasearch gateway software as a record output format. A sample filter
configuration is in the [metaproxy](metaproxy) directory. With this
filter configuration, an SRU request to the server like
`http://metaproxy.mylibrary.org/?version=1.1&operation=searchRetrieve&query=rec.id%3D13600108&recordSchema=bibframe2&startRecord=1&maximumRecords=1`
would retrieve and display the requested record converted into
BIBFRAME triples in RDF/XML format. The
[install-filters.sh](metaproxy/install-filters.sh) script in that
directory would deploy the filters into a running Metaproxy
configuration.

In addition, we have provided a Vagrantfile and Ansible playbook to
build a local Metaproxy VM using VirtualBox for testing, available in
the [deploy](deploy) directory.

## Known issues
- Dealing with punctuation embedded in cataloged bibliographic
  records is an inexact science. The specifications address this issue
  very minimally. Some attempt has been made to do a reasonable amount
  of punctuation handling. In general, for rdfs:label elements,
  punctuation is left in place as it is found in the source
  record. For other data elements, an attempt is made to strip end
  punctuation where appropriate.

- The handling of alternative scripts through the MARC subfield 6 and
  data field 880 is done by processing 880 tags as if they were the
  source tag - so a data field like:

  ```xml
  <datafield ind1="0" ind2=" " tag="880">
    <subfield code="6">130-01/(3</subfield>
    <subfield code="a">ملحمة دانيال</subfield>
  </datafield>
  ```

  Is processed as though it was a MARC data field 130. No attempt is
  made to link the subfield 6 of the source tag with the appropriate 880.

- `bf:hasItem` properties and `bf:Item` elements can be created by
  several MARC data fields. It is not always clear whether the
  data fields in the record refer to the same item, or to different
  items held by different institutions. This will likely result in the
  creation of separate `bf:Item` elements that need to be collapsed.
