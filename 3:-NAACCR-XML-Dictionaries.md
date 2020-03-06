## Quick download

To download one of the following files, click the link, locate the "Raw" button, right-click the button and select "Save link as..." (the option might have a slightly different name in different browsers).

- Version 18 [ [Base](https://github.com/imsweb/naaccr-xml/blob/master/src/main/resources/naaccr-dictionary-180.xml) | 
[User](https://github.com/imsweb/naaccr-xml/blob/master/src/main/resources/user-defined-naaccr-dictionary-180.xml) | [Combined as CSV](https://github.com/imsweb/naaccr-xml/blob/master/docs/naaccr-xml-items-180.csv) ]
- Version 16 [ [Base](https://github.com/imsweb/naaccr-xml/blob/master/src/main/resources/naaccr-dictionary-160.xml) | 
[User](https://github.com/imsweb/naaccr-xml/blob/master/src/main/resources/user-defined-naaccr-dictionary-160.xml) | [Combined as CSV](https://github.com/imsweb/naaccr-xml/blob/master/docs/naaccr-xml-items-160.csv) ]
- Version 15 [ [Base](https://github.com/imsweb/naaccr-xml/blob/master/src/main/resources/naaccr-dictionary-150.xml) | 
[User](https://github.com/imsweb/naaccr-xml/blob/master/src/main/resources/user-defined-naaccr-dictionary-150.xml) | [Combined as CSV](https://github.com/imsweb/naaccr-xml/blob/master/docs/naaccr-xml-items-150.csv) ]
- Version 14 [ [Base](https://github.com/imsweb/naaccr-xml/blob/master/src/main/resources/naaccr-dictionary-140.xml) | 
[User](https://github.com/imsweb/naaccr-xml/blob/master/src/main/resources/user-defined-naaccr-dictionary-140.xml) | [Combined as CSV](https://github.com/imsweb/naaccr-xml/blob/master/docs/naaccr-xml-items-140.csv) ]

## Renamed NAACCR ID

NAACCR ID are not supposed to change over time, but there are exceptions (when a name changes too much, or changes the meaning of the data item).

- Renamed IDs in version 18 (changed to be shortened): [renamed-items-naaccr18.csv](https://github.com/imsweb/naaccr-xml/blob/master/docs/id-changes/renamed-items-naaccr18.csv)
- Renamed IDs from version 17 to version 18: [renamed-items-naaccr17-to-18.csv](https://github.com/imsweb/naaccr-xml/blob/master/docs/id-changes/renamed-items-naaccr17-to-18.csv)

## Understanding the different dictionaries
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

## Naming convention for new data items
The project contains a utility class ([NaaccrXmlDictionaryUtils](https://github.com/imsweb/naaccr-xml/blob/master/src/main/java/com/imsweb/naaccrxml/NaaccrXmlDictionaryUtils.java))
 to read, write and validate a given dictionary file. Note that there is no syntax differences between a base dictionary and a user-defined one, but they do use a different validation logic.

That utility class also contains a method to create a NAACCR ID (used for the "naaccrId" attribute) from a given item name using the following rules:

1. Spaces, dashes, slashes, ampersands, periods and underscores are considered as word separators and replaced by a single space.
2. Anything in parenthesis is removed (along with the parenthesis).
3. Any non-digit and non-letter character is removed.
4. The result is split by spaces (called words in the rest of this logic).
5. Roman numeral words are converted to the corresponding numbers (so I becomes 1, II becomes 2, etc...); this applies only to full words, and only for numbers up to IX (9).
6. If the two last words were converted roman numerals, a "to" word is inserted between them.
7. The first word is uncapitalized, the other words are capitalized. All abbreviations are considered words (so EOD becomes Eod).
8. All the words are concatenated back together.
9. The resulting ID is manually reviewed to ensure it is no more than 32 characters.
