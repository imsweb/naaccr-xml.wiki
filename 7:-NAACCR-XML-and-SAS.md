This page contains resources related to reading/writing NAACCR XML data files with SAS. The content of this page and any resources it links to are not officially endorsed by any standard setters (including the NAACCR organization).

Feel free to checkout this [NAACCR 2018 oral presentation](https://github.com/imsweb/naaccr-xml/blob/master/docs/sas/NAACCR2018_depry.pdf) (PDF) about NAACCR XML and SAS.

## Reading/Writing NAACCR XML using Java

The recommended way to handle NAACCR XML in SAS is to call a Java Archive (JAR) from the SAS program and let it do the work. Two macros were created (readNaaccrXml and writeNaaccrXml) to hide the complexity of interacting with Java code.

The macros and sample programs can be found in [this GitHub project](https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/java).

You will need to download the NAACCR XML SAS JAR file and reference it in your SAS program. The JAR file can be found on the [release page of this GitHub project](https://github.com/imsweb/naaccr-xml/releases); it has a "-sas" suffix in its name. For convenience, the two macros are also available on that release page.

With the macros and JAR file available to the SAS program, a typical call to the read macro will look like this:
```text
%include "read_naaccr_xml_macro.sas";
%readNaaccrXml(
  libpath="naaccr-xml-4.11-sas.jar",
  sourcefile="source.xml.gz",
  naaccrversion="180", 
  recordtype="I",
  dataset=fromxml,
  items="patientIdNumber,primarySite"
);
```
Note that the only required parameters are the path to the library and the source file. Others have a default. Here is a description of the available parameters:
- **libpath**: needs to point to the Java SAS library (path can be relative or absolute)
- **sourcefile**: needs to point to the XML to import; if path ends with ".gz" it will be processed as a GZIP 
	    compressed file, otherwise it will be processed as an uncompressed file (path can be relative or absolute)
- **naaccrversion**: should be "140", "150", "160" or "180" (defaults to "180")
- **recordtype**: should be "A", "M", "C" or "I" (defaults to "I")
- **dataset**: should be the name of the dataset into which the data should be loaded (defaults to alldata)
- **items is an optional CSV list of fields to read (any other fields will be ignored);
- **dictfile**: is an optional user-defined dictionary in CSV format (see GUI tool to save an XML dictionary to CSV); if your SAS program only deals with standard data items, you don't need to use this parameter, it is only needed if you need to define and used non-standard data items (the old "state requestor items").

Calling the write macro is very similar:
```text
%include "write_naaccr_xml_macro.sas";
%writeNaaccrXml(
  libpath="naaccr-xml-4.11-sas.jar",
  targetfile="target.xml.gz",
  naaccrversion="180", 
  recordtype="I",
  dataset=fromxml
);
```
Again, the only required parameters are the path to the library and the target file. Here is a description of the available parameters:
- **libpath**: needs to point to the Java SAS library (path can be relative or absolute)
- **targetfile**: needs to point to the XML to export; if path ends with ".gz" it will be processed as a GZIP 
	  compressed file, otherwise it will be processed as an uncompressed file (path can be relative or absolute)
- **naaccrversion**: should be "140", "150", "160" or "180" (defaults to "180")
- **recordtype**: should be "A", "M", "C" or "I" (defaults to "I")
- **dataset**: should be the name of the dataset from which the data should be taken (defaults to alldata)
- **items**: is an optional CSV list of fields to read (any other fields will be ignored);
- **dictfile**: is an optional user-defined dictionary in CSV format (see GUI tool to save an XML dictionary to CSV); if your SAS program only deals with standard data items, you don't need to use this parameter, it is only needed if you need to define and used non-standard data items (the old "state requestor items").

A few things to keep in mind:
- This solution create a temporary CSV file and let SAS imports that file; it uses the same trick to re-create the data file.
- The current solution supports a single user-defined dictionary; the file must be in the CSV format. The Standalone GUI (also available on the release page) has a menu item to save a given XML dictionary as a CSV file with the format that is expected by the macros.
- New lines are translated are translated into the "::" characters and back into new lines when the file is re-created; that means new lines can't be used in analysis within SAS.
- SAS imposes a restriction of 32 characters for its variable names but several NAACCR IDs are longer than that. This solution truncates any ID that is longer than 32 characters; it uses the first 30 characters followed by the "_X" suffix where X is a sequence (starting at 0) to deal with cases where the first 30 characters are not unique. The SAS log file will contain a list of the IDs that were truncated during the reading process.

Other solutions were considered; they worked well on small files but didn't handle large ones very well. Those solutions are explained in the next sections.

## Reading NAACCR XML using an XML Mapper

Resources: [https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/read/xmlmapper](https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/read/xmlmapper)

The XML Mapper is the standard way to read XML in SAS. It requires a definition file (an XML file itself) that maps the tags to tables, variables and observations. To be ale to flatten the three NAACCR XML levels (NaaccrData, Patient and Tumor), the definition files also define counters that are incremented when one of the main NAACCR XML tags is read. The counters are called keys; the NaaccrDataKey is the same for all observations in the file; the PatientKey is unique per Patient in the file (so several observations can have the same PatientKey if the Tumor is for the same Patient); the TumorKey is unique per Tumor and therefore per observation.

Using those keys, the SAS program can merge the three levels into one big data set.

Unfortunately, that method gets slow for large data files.

One way to make it faster is to limit the number of variables that the XML Mapper needs to process. That requires a new XML Mapper file defining only a subset of the variables. The [NAACCR XML Utility tool](https://github.com/imsweb/naaccr-xml/wiki/1:-NAACCR-XML-Utility-Tool) has a feature to create those minimal definition files using a GUI where the user can select the variables from a list.

## Writing NAACCR XML using a tagset

Resources: [https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/write/tagset](https://github.com/imsweb/naaccr-xml/tree/master/docs/sas/write/tagset)

Tagsets are a simple way to format a given data set into various formats. Using a customized NAACCR XML tagset, a given data set can be written as valid NAACCR XML. For that solution to work, the data set must contain all the NAACCR variables, including the special keys. One way to achieve that is to use an XML Mapper to read the data, apply the required computations and/or recoding, and finally use the tagset to re-write the data. The mapping definition file will need to contain all the variables (for the requested record type) for this to work properly.

Tagsets are event-based; they define actions that need to be triggered based on the event (start table, start row, start column, etc...). It's a very powerful mechanism, but it is difficult to optimize. And so again, re-creating a NAACCR XML data file with this solution is rather slow and won't be practical for very large files.
