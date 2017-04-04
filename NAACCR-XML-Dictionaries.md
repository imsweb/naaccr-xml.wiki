The standard defines two types of dictionaries:
- **Base dictionaries** defining all the standard items and maintained by the NAACCR organization
- **User dictionaries** defining state or registry-specific items and maintain by the corresponding organizations

In addition to the base dictionaries, NAACCR also provides default user dictionaries. Those define the items that can be re-defined by other organizations (like the state requestor item, or the NPCR item) as one block of text. Without those, the translation from fixed-column to XML would lose the information contained the state requestor or NPCR items since those items are not defined in the base dictionaries.

## Dictionaries distributed with the library
The library is distributed with two files for each NAACCR version it supports:
- the base dictionary
- the default user dictionary

All those files can be found in the [resources folder](https://github.com/imsweb/naaccr-xml/tree/master/src/main/resources) of the project.

## Creating your own user dictionary
There is currently no tool to create user dictionaries, so you will need to create it by hand. This project contains many samples of user dictionaries in its [test folder](https://github.com/imsweb/naaccr-xml/tree/master/src/test/resources/data).