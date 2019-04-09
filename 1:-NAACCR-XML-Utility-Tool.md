The NAACCR XML Java project contains a standalone GUI that provides a more user-friendly environment for processing XML files.

*As of version 5.0, the tool does not require Java to be installed on your computer. Instead it uses its own embedded runtime environment. That is true only for Windows machines.*

## Downloading the Tool
To download the tool, follow the following steps:
- Check the [releases page](https://github.com/imsweb/naaccr-xml/releases) and locate the latest version that is available.
- Click the link **naaccr-xml-utility-x.x.zip** where x.x is the latest version available.
- Depending on how your browser is setup, you might be asked to select a location to save the file on your computer, or it might automatically download it in a "download" folder. Regardless, the file can be copied anywhere on your computer.

## Installing the Tool
There is no installation procedure other than unzipping the file you just downloaded. It can be unzipped anywhere on your computer. The program wont't add or modify any other files or environment on your computer.

## Starting the Tool on Windows
To run the tool on Windows, just double-click the `NAACCR XML Utility.exe` file. 

As of version 5.0, the tool doesn't require a Java Runtime Environment on Windows; it comes with its own embedded environment.  It is possible to use a different environment by running the application on the command line. Follow the following steps:
- Open a DOS prompts and navigate to the folder containing the `NAACCR XML Utility.exe` file.
- Type "java -jar lib\naaccr-xml-utility.jar" (without the quotes) followed by Enter.

## Starting the Tool on MAC
When running the application on a MAC, a Java environment (JDK) is still required. Once that environment is available, you should be able to double-click the `naaccr-xml-utility.jar` file in the lib folder. You can also start the application on the command line with the following steps:

- Open a terminal and navigate to the folder containing the `NAACCR XML Utility.exe` file.
- Type "java -jar lib\naaccr-xml-utility.jar" (without the quotes) followed by Enter.

## Using the Tool
The tool itself contains a help page and every feature is has is also very self-explanatory. You can use the tool for the following purposes:
- Translating a given fixed-column NAACCR file to the corresponding NAACCR XML file.
- Translating a given NAACCR XML file to the corresponding fixed-column NAACCR file.
- Validating a given NAACCR XML file.
- Viewing the standard NAACCR XML dictionaries.
- Creating or editing a user-defined NAACCR XML dictionary.