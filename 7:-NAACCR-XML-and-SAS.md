This page contains resources related to reading/writing NAACCR XML data files with SAS.

The biggest issue to tackle is the differences in the data models: NAACCR XML is (currently) a 3-level data model (NaaccrData, Patient and Tumor) while SAS only supports single-level data sets. The only way to make them work together is to flatten the NAACCR XML data model. The question is then where the flattening operation should happen (within SAS or externally) and how fast can it be done.

The XML Mapper and Taget templage, which are both standard methods for reading and writing XML in SAS, are working fine on small data files but they don't scale well for large file. The solution that involves calling a Java Archive (JAR) from SAS works much better for large data files.

## Reading NAACCR XML with an XML Mapper

Resources: [https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/read/xmlmapper](https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/read/xmlmapper)

The XML Mapper is the standard way to read XML in SAS. It requires a definition file (an XML file itself) that maps the tags to tables, variables and observations. To be ale to flatten the three levels, the definition files also define counters that are incremented when a main tag (NaaccrData, Patient or Tumor) is read. The counters are called key; the NaaccrDataKey is the same for all observations in the file; the PatientKey is unique per Patient in the file (so several observations can have the same PatientKey if the Tumor is for the same Patient); the TumorKey is unique per Tumor and therefore per observation.

Using those keys, the SAS program can merge the three levels into one big data set.

Unfortunately, that operation is not fast for large data files.

One way to make it faster is to limit the number of variables that the XML Mapper needs to process. That requires a new XML Mapper file defining only a subset of the variables. The NAACCR XML Utility tool has a feature to create those minimal definition files using a GUI where the user can select the variables from a list.

## Reading NAACCR XML using Java

Resources: [https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/read/java](https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/read/java)

This solution is a bit more complex but works reasonably well with small and large data files. The complexity of making the Java call has been hidden into a SAS macro. 

To successfully call the macro, one has to download a JAR file and make it available to the SAS program. SAS-related JAR files (they have a "-sas" suffix) are distributed on the [release page](https://github.com/imsweb/naaccr-xml/releases) of this project.

Once the JAR file is available, a typical call to the macro will look like this:
```text
%include "read_naaccr_xml_macro_1.0.sas";
%readNaaccrXml(
  libpath="naaccr-xml-4.9-sas.jar",
  sourcefile="source.xml.gz",
  naaccrversion="180", 
  recordtype="I",
  dataset=fromxml,
  items="patientIdNumber,primarySite"
);
```

## Writing NAACCR XML with a tagset

Resources: [https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/write/tagset](https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/write/tagset)

Tagsets are a simple way to format a given data set into various formats. Using a customized NAACCR XML tagset, a given data set can be written as valid NAACCR XML. For that solution to work, the data set must contain all the NAACCR variables, including the special keys. One way to achieve that is to use an XML Mapper to read the data, apply the required computations and/or recoding, and finally use the tagset to re-write the data. The mapping definition file will need to contain all the variables (for the requested record type) for this to work properly.

Tagsets are event-based; they define actions that need to be triggered based on the event (start table, start row, start column, etc...). It's a very powerful mechanism, but it is difficult to optimize. And so again, re-creating a NAACCR XML data file with this solution is rather slow and won't be practical for very large files.

## Writing NAACCR XML using Java

Resources: [https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/write/java](https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/write/java)

This solution is a bit more complex but works reasonably well with small and large data files. The complexity of making the Java call has been hidden into a SAS macro (there is a macro to read NAACCR XML and another one to write NAACCR XML).

To successfully call the macro, one has to download a JAR file and make it available to the SAS program. SAS-related JAR files (they have a "-sas" suffix) are distributed on the [release page](https://github.com/imsweb/naaccr-xml/releases) of this project.

Once the JAR file is available, a typical call to the macro will look like this:
```text
%include "write_naaccr_xml_macro_1.0.sas";
%writeNaaccrXml(
  libpath="naaccr-xml-4.10-SNAPSHOT-sas.jar",
  targetfile="target.xml.gz",
  naaccrversion="180", 
  recordtype="I",
  dataset=fromxml
);
```