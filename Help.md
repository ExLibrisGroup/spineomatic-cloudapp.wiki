* [Introduction](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#introduction)
* [Label Printing Services](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#label-printing-services)
* [Getting Started](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#getting-started)
  * [Selecting records](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#selecting-records)
    * [Scan items](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#scan-items)
    * [Set](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#set)
    * [Select records](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#select-records)
* [Printing Labels](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#printing-labels)
* [Configuration](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#configuration)
  * [Templates](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#templates)
  * [Layouts](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#layouts)
  * [Images](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#images)
  * [Printing Adjoining Labels](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#printing-adjoining-labels)
* [Troubleshooting Tips](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#troubleshooting-tips)
* [Support and Issues](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#support-and-issues)

## Introduction
The [SpineOMatic Cloud App](https://developers.exlibrisgroup.com/appcenter/spineomatic-cloud-app/) is a next generation web-based version of the classic SpineOMatic Windows application originally written by Boston College Library Systems. Subsequently taken over by Ex Libris, this next generation version lays the foundation for rich label printing integrated into the Ex Libris platform as an [Ex Libris Cloud App](https://developers.exlibrisgroup.com/cloudapps/).

## Label Printing Services
The SpineOMatic Cloud App provides the following functionality:
* [Label Templates:](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#templates)  specify fields and images to include in labels, some with special formatting options
* [Label Layouts:](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#layouts)  specify label measurements and orientation
* [Label Images:](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#images)  upload images to be used in your label templates 
* [Printing Labels:](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#printing-labels)  from search results, scanned items, or saved sets

## Getting Started
First, be sure the app is installed in your Alma instance. For instructions on how to find and install Cloud Apps, see the Alma [online help](https://knowledge.exlibrisgroup.com/Alma/Product_Documentation/010Alma_Online_Help_(English)/050Administration/050Configuring_General_Alma_Functions/Configuring_Cloud_Apps).

Once installed, you can open the SpineOMatic app within the Cloud Apps panel.

### Selecting records
There are three ways to select records for which you want to print labels.

#### Scan items
Scan or key in item barcodes. To scan a file of barcodes, click the file icon and select a text file with each barcode on a separate line.

[[images/somscan.png]]

#### Set
Select a saved set from the Alma set management functionality. To find a set, type some of the name of a "physical items" set and select it from the displayed options.

[[images/somset.png]]

#### Select records
Perform a physical item search. SpineOMatic will recognize that Alma is displaying search results and will offer the option to print labels for all, or a selection, of the records displayed on the page. Click the checkbox next to the records for which you wish to print labels (or check the "Check/Uncheck All" box at the top). You can paginate through records in Alma and use SpineOMatic to continue to add records to the label printing list.

[[images/somselect.png]]

## Printing Labels
Once you've selected the records for which you wish to print labels using one of the options above, click the "Next" button. You can then select a layout and a template to use when printing the labels. See ["Configuration"](#configuration) for defining templates and layouts. After selecting the layout and template, click the "Print ## labels" button to print the labels. The ## will be replaced with the number of labels you have selected for printing. You can also specify a number of slots to skip on the first page of labels for partially-used sheets and whether to print the gridlines.
[[images/somreadytoprint.png]]

After clicking the "Print ## labels" button, a preview of the labels will display, along with printer selection and printing options.
[[images/somprint.png]]

## Configuration
SpineOMatic Cloud App offers options to customize how your labels are printed. To access the configuration screen, you must have the General Administrator role in Alma. Click the icon next to the app name and click the wrench.  Click the _Expand_ icon (double horizontal arrows) next to the pin icon) to go full screen while working on your label configuration. You will be able to see more options at one time with less scrolling.

When you are finished customizing the configuration, click the _Save_ button at the top of the screen, then click _Back_ to return to the SpineOMatic app.<br/>
[[images/somsettings.png]] 

### Templates
Templates define what gets printed on your labels. From the configuration screen, click _Templates_ to manage your label content.  
[[images/somtemplate0.png]]
* To add a template, click the _plus sign_.  Supply a name for the template and click _OK_.
* To edit an existing template, select the template from the _Select a template_ dropdown and click the _pencil_.  
* To delete a template, select the template from the _Select a template_ dropdown and click the _trash can_.

#### Add/Edit a Template
* Use the _Add field_ dropdown to select a field to include in the label. The field will be added at the cursor position in the _Label contents_ edit box.
* use the _Add image_ dropdown to select an image to include in the label. The image will be added at the cursor position in the _Label contents_ edit box.
* Highlight fields in the Label contents edit box, and use the **B** and _I_ icons in the toolbar to add bolding and/or italics. 
* Click the _..._ button for additional formatting options such as text alignment, font and font size, and text color.
* Click the _..._ button again to close the additional formatting tools.
* Custom text may be added to the label by positioning the cursor where you'd like the text to appear, then entering the text.
* To delete fields or custom text from the label, highlighting the field or text and press the delete key on the keyboard.
* _Barcode_ has special formatting options available. Click the _Barcode_ dropdown to select any special formatting.<br/>
[[images/sombarcode.png]]
  *  You may chose to show the barcode as a barcode and/or as a value on the printed label.
  *  You may also select a barcode encoding. Note that if your barcodes have letters (and not just numbers), do not choose _codabar_ as the encoding format, because that doesn’t support letters.
* _Call number_ has special formatting options available. Click the _Call number_ dropdown to select any special formatting.<br/>
[[images/somcallnumber.png]]
  * You may include line breaks between the call number parts. Call number parts are determined by the Call Number Parsing configuration in Alma (see the [online help](https://knowledge.exlibrisgroup.com/Alma/Product_Documentation/010Alma_Online_Help_(English)/Physical_Resource_Management/070_Configuring_Resource_Management/060_Configuring_Call_Number_Parsing_when_Printing_Labels) for more details).
  * If you include line breaks between call number parts, you may also specify the maximum number of call number parts to print.
  * You may specify a custom call number parser if applicable.
  * You may opt to hide the decimal in the cutter. The decimal character may be specified but will default to '.' if not set.
  * You may specify strings to remove from the call number. Strings to remove should be separated by a blank character.
* _Title_ has special formatting options available. Click the _Title_ dropdown to select any special formatting.<br/>
[[images/somtitleoptions.png]]
  * Specify the number of characters after which the title will be truncated
* _Label prefixes_ can be specified by clicking on the  _Label prefixes_ dropdown. Label prefixes allow the addition of a string of text at the beginning of the label based on the item's library and location. After inserting the "Label prefix" field into the template, use the _Label prefixes_ area to configure the prefix mapping.<br/>
[[images/somlabelprefixes.png]]
  * Click on the _Add_ button to add a new label prefix.<br/>
  [[images/somaddprefix.png]]
    * Select the library from the auto-complete list.
    * Optionally select the location. If no location is selected the prefix will match on any location for the specified library
    * Enter the text of the prefix.
  * To edit or delete a label prefix, click the appropriate icon.
  * Label prefixes can be ordered by dragging and dropping them within the list. Order is important if you include prefixes with any location.
* _Copy number_ has special formatting options available. Click the _Copy number_ dropdown to select any special formatting. These options apply if the holdings_data.copy_id field is included in the template.<br/>
![copynumber](https://user-images.githubusercontent.com/45852490/191841847-67b8834d-f1fe-410a-8eae-97ef340a117e.png)

  * You may specify a label for the copy number.
  * You may specify a comma separated list of copy numbers to exclude from printing on the label.
* _Date options_ provides special formatting for date fields.  These options apply if the holdings_data.due_back_date, item_data.arrival_date, item_data.expected_arrival_date, item_data.inventory_date, or item_data.weeding_date is included in the template.<br/>
![dateoptions](https://user-images.githubusercontent.com/45852490/235515754-059303a7-dfb1-471a-860b-e7773d9ad98e.png)

  * You may specify the preferred date format.
  * You may specify the preferred character to separate the parts in the chosen date format.
* _Description (issue level description)_ has special formatting options available. Click the _Description_ dropdown to select any special formatting. These options apply if the item_data.description field is included in the template.<br/>
  * You may include line breaks between the description parts.
* The _Keep label spacing when field empty_ option retains any horizontal spacing in the label if a row's field has no value.
### Layouts
Layouts define the characteristics of the label sheets. From the configuration screen, click _Layouts_ to manage your label layouts.  
[[images/somlayout0.png]]
* To add a layout, click the _plus sign_. You may optionally select an existing layout upon which to build your new layout. Supply a name for the new layout, and click _OK_. 
* To edit an existing layout, select the layout from the _Select a layout_ dropdown and click the _pencil_.  
* To delete a layout, select the layout from the _Select a layout_ dropdown and click the _trash can_. 

#### Add/Edit a Layout
* Set the measurement units.
* Set the characteristics of the label sheet.
* Set the orientation.
* Set the characteristics of the labels on the sheet.

The following shows how the various properties affect the layout on the page:
[[images/layout-measurements.png]]


### Images
Images allows you to upload images to be included in your [templates](https://github.com/ExLibrisGroup/spineomatic-cloudapp/wiki/Help#templates).  
[[images/somimage0.png]]
* To add an image, click the _plus sign_.  
* To replace an image, click the _replace_ icon under an image.  
* To delete an image, click the _trash can_ under the image.
* To rename an image, click the _pencil_ next to the image name.

### Printing adjoining labels
You may use tables in the "Templates" to support combined spine/piece/pocket label printing. Here's an example:

#### Label specifications
* Computype Product number 1005543-1. 
* The width of the roll is 110mm and is 60m long.
* The larger label is 73x35mm (2.875x1.375”)
* The smaller label is 22x35mm (0.875x1.375”)
* The gap to the edge of the label roll on the left & right side of the labels is 4mm.
* The gap in between the 2 labels is 7mm.
* In between each row/set of labels is a 3mm gap.

#### Define the template

1. Using the "table" tool in the toolbar next to the "text color" tool, add a three column, single row table to the template.
1. Using the "Cell properties" options, set the width and height of the first column in the row to 22mm and 35mm.
1. Using the "Cell properties" options, set the width and height of the second column in the row to 7mm and 35mm.
1. Using the "Cell properties" options, set the width and height of the third column in the row to 73 mm and 35mm.
1. Add the fields for the spine label in the first column.
1. Leave the second column empty; this serves as the gap between the two labels.
1. Add the fields for the piece/pocket label in the third column.
1. Set the border style to "Hidden" for the table and each cell.
1. Save the template.

#### Define the layout

1. Create a new layout based on "Blank".
1. Set "Measurement units" to centimeters.
1. Set "Top margin" to .3.
1. Set "Left margin" to .4.
1. Set "Page width" to 11.
1. Set "Orientation" to portrait.
1. Set "Label width" to 11.
1. Set "Label height" to 3.5.
1. Set "Horizontal gap" and "Vertical gap" to 0.
1. Set "Labels per page" to 1.
1. Set "Left padding" to .4.
1. Save the layout.

Then use the new template and layout to print your labels.
## Troubleshooting Tips
If your printed labels don't match the settings you included in your layout, please check the printer's settings. Pay particular attention to any paper size, margin, or borderless printing settings. You may need to experiment with the settings to get the desired label printing results.
### In Windows:
* Select "Settings -> Devices -> Printers & scanners".
* Select the printer, then click "Manage".
* Check the "Printer properties" and "Printing preferences" links for settings which may impact label printing layouts.
### In MacOS:
* Open the "System Settings" application.
* Click "Printers & Scanners".
* Click the printer in the list of printers.
* Check any settings displayed.

## Support and Issues
If you need help with this app, you can open an [issue in Github](https://github.com/ExLibrisGroup/spineomatic-cloudapp/issues).