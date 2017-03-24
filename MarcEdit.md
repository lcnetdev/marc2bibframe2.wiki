## MarcEdit
* [Ansible](https://www.ansible.com) /
The current release of [MarcEdit 6.2](http://marcedit.reeset.net/) supports [Bibframe 2.0](http://blog.reeset.net/archives/2086) in three different ways.

### MarcNext

MarcNext has been updated to support conversion from MARC to Bibframe 2.0.

### Command line

The command line utility supports conversion from marc to bibframe.

''Windows''
```> cmarcedit.exe -s z3950.mrc -d z3950bibframe2 - bibframe```

''Mac''
```> MarcEdit -s z3950.mrc -d z3950bibframe2 - bibframe```

''MarcTools''

Similar to the xsltproc instructions, the marc2bibframe2 stylesheet can be integrated as one of the XML functions in MarcTools. The stylesheet is packaged with MarcEdit {install directory}\xslt\bibframe2\marc2bibframe2.xsl.

