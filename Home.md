# NAACCR XML

While the NAACCR flat-file format has successfully served the NAACCR community for more than 15 years, some of its limitations became apparent in the recent years:
* Repeated demographic data for each tumor.
* Not enough space for large text fields.
* Difficulty to support state or registry-specific variables.

The NAACCR XML Task Force attempted to resolve those limitations by using XML. 

Using an XML-based format comes with some benefits:
* The data is better structured (it is clear when an item falls under the Patient category vs the Tumor one).
* The same items never need to be repeated.
* Items that are blank do not need to be provided in the data file.
* Some group of items (like addresses) can be repeated.
* Larger text fields can be handled without being cut-off.
* State or registry-specific items can easily be defined and added to the format.
* An XML-based format can be extended to support other structured data embedded within the standard data.

## The NAACCR XML Utility Tool

To allow the new XML format to be evaluated, the Task Force designed a tool to convert flat files into XML and vice-versa.

[Download version 0.5 (beta)](https://github.com/depryf/naaccr-xml/releases/download/v0.5/naaccr-xml-0.5-all.jar)

The tool requires a Java framework. Once you downloaded the file, double-clicking it to start the tool.

The two main functionalities that the tool offers are converting flat file to XML and XML to flat file; both of them comes with a few options.

![](https://github.com/depryf/naaccr-xml/blob/master/docs/screenshots/flat-to-xml.png)