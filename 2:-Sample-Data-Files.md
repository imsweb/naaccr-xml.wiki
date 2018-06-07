The project uses a set of valid and invalid sample files to make sure it implements the NAACCR XML standard properly. 

That set can be used by other software to make sure they also implement the standard correctly.

[Download the current set of files](https://github.com/imsweb/naaccr-xml/tree/master/docs/samples/naaccr-xml-samples-v160.zip) which uses NAACCR 16.

The set is a zip file containing a collection of file with a specific prefix:
- files starting with **valid_** are supposed to be valid according to the latest specifications of the standard.
- files starting with **invalid_** are supposed to fail validation (some of them have obvious XML syntax errors, others fail the standard requirements like using an undefined NAACCR Item ID).

Every invalid file has a comment on the top explaining why it is invalid.


