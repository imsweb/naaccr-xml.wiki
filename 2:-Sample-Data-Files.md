## Samples Data Files ##

The following sample files were created using the [SEER Data Generator](https://github.com/imsweb/data-generator):

**NAACCR 18 Incidence**
- 10 tumors ([naaccr-xml-sample-v180-incidence-10.xml.gz](https://github.com/imsweb/naaccr-xml/raw/master/docs/samples/naaccr-xml-sample-v180-incidence-10.xml.gz))
- 100 tumors ([naaccr-xml-sample-v180-incidence-100.xml.gz](https://github.com/imsweb/naaccr-xml/raw/master/docs/samples/naaccr-xml-sample-v180-incidence-100.xml.gz))
- 1000 tumors ([naaccr-xml-sample-v180-incidence-1000.xml.gz](https://github.com/imsweb/naaccr-xml/raw/master/docs/samples/naaccr-xml-sample-v180-incidence-1000.xml.gz))

**NAACCR 18 Abstract**
- 10 tumors ([naaccr-xml-sample-v180-abstract-10.xml.gz](https://github.com/imsweb/naaccr-xml/raw/master/docs/samples/naaccr-xml-sample-v180-abstract-10.xml.gz))
- 100 tumors ([naaccr-xml-sample-v180-abstract-100.xml.gz](https://github.com/imsweb/naaccr-xml/raw/master/docs/samples/naaccr-xml-sample-v180-abstract-100.xml.gz))
- 1000 tumors ([naaccr-xml-sample-v180-abstract-1000.xml.gz](https://github.com/imsweb/naaccr-xml/raw/master/docs/samples/naaccr-xml-sample-v180-abstract-1000.xml.gz))

If you need larger volume of data, you can create synthetic NAACCR XML data files yourself using the free [SEER Data Viewer](https://seer.cancer.gov/tools/dataviewer/) software.

If you need more specific data, you are welcome to post something on the [NAACCR XML Forum](https://www.naaccr.org/forums/forum/naaccr-xml-standard/).

## Validity Checking Data Files ##

The Java library uses a set of valid and invalid sample files to make sure it implements the NAACCR XML standard properly. 

That set can be used by other software to make sure they also implement the standard correctly.

[naaccr-xml-samples-v180.zip](https://github.com/imsweb/naaccr-xml/raw/master/docs/samples/naaccr-xml-samples-v180.zip)

The set is a zip file containing a collection of files with a specific prefix:
- files starting with **valid_** are supposed to be valid according to the latest specifications of the standard.
- files starting with **invalid_** are supposed to fail validation (some of them have obvious XML syntax errors, others fail the standard requirements like using an undefined NAACCR Item ID).

Every invalid file has a comment on the top explaining why it is invalid.


