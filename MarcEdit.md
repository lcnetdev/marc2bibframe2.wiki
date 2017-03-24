## MarcEdit

The current release of [MarcEdit 6.2](http://marcedit.reeset.net/) supports [Bibframe 2.0](http://blog.reeset.net/archives/2086) in three different ways.

### MarcNext

MarcNext has been updated to support conversion from MARC to Bibframe 2.0.

### Command line

The command line utility supports conversion from marc to bibframe, which is documented [here](http://marcedit.reeset.net/cmarcedit-exe-using-the-command-line)

**Windows**
```> cmarcedit.exe -s z3950.mrc -d z3950bibframe2 -bibframe```

**Mac**
(using $MARCEDIT_PATH as an environmental variable)
```> $MARCEDIT_PATH/MarcEdit -s z3950.mrc -d z3950bibframe2 -bibframe```

Options for conversion: [-baseuri] [-idfield] [-output]   

**Windows**
```cmarcedit.exe -s z3950.mrc -d z3950bibframe2 -bibframe -idfield 010$a -baseuri http://bibframe.example.org -output rdfxml```

### MarcTools

Similar to the xsltproc instructions, the marc2bibframe2 stylesheet can be integrated as one of the XML functions in MarcTools. The stylesheet is packaged with MarcEdit {install directory}\xslt\bibframe2\marc2bibframe2.xsl.

