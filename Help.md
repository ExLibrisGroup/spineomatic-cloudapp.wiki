* [Introduction](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#introduction)
* [Label Printing Services](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#label-printing-services)
* [Getting Started](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#getting-started)
  * [Selecting records](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#selecting-records)
    * [Scan items](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#scan-items)
    * [Set](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#set)
    * [Select records](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#select-records)
* [Printing Labels](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#printing-labels)
* [Settings](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#settings)
* [Support and Issues](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#support-and-issues)

## Introduction
The [SpineOMatic Cloud App](https://developers.exlibrisgroup.com/appcenter/spineomatic-cloud-app/) is a next generation web-based version of the classic SpineOMatic Windows application originally written by Boston College Library Systems. Subsequently taken over by Ex Libris, this next generation version lays the foundation for rich label printing integrated into the Ex Libris platform as an [Ex Libris Cloud App](https://developers.exlibrisgroup.com/cloudapps/).

## Label Printing Services
The SpineOMatic Cloud App provides the following functionality:
* [Label Templates:](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#templates)  specify fields and images to include in labels, some with special formatting options
* [Label Layouts:](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#layouts)  specify label measurements and orientation
* [Label Images:](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#images)  upload images to be used in your label templates 
* [Printing labels:](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#printing-labels)  from search results, scanned items, or saved sets

## Getting Started
First, be sure the app is installed in your Alma instance. For instructions on how to find and install Cloud Apps, see the Alma online help.

Once installed, you can open the SpineOMatic app within the Cloud Apps panel.
### Selecting records
There are three ways to select records for which you want to print labels.
#### Scan items
Scan or key in item barcodes.

[[images/somscan.png]]
#### Set
Select a saved set from the Alma set management functionality. To find a set, type some of the name of a "physical items" set and select it from the displayed options.

[[images/somset.png]]
#### Select records
Perform a physical item search. SpineOMatic will recognize that Alma is displaying search results and will offer the option to print labels for all, or a selection, of the records displayed on the page. Click the checkbox next to the records for which you wish to print labels (or check the "Check/Uncheck All" box at the top). You can paginate through records in Alma and use SpineOMatic to continue to add records to the label printing list.

[[images/somselect.png]]
## Printing Labels
Clicking the "Next" button will prompt the user to select a layout and a template to use when printing the labels. See ["Settings"](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#settings) for defining templates and layouts.   After selecting the layout and template, click the "Print ## labels" button to print the labels. The ## will be replaced with the number of labels you have selected for printing.
[[images/somreadytoprint.png]]

After clicking the "Print ## labels" button, a preview of the labels will display, along with printer selection and printing options.
[[images/somprint.png]]
## Settings
### Templates
### Layouts
### Images
## Support and Issues
If you need help with this app, you can open an [issue in Github](https://github.com/ExLibrisGroup/spineomatic-cloudapp/issues).