We've been experimenting with using tables in the "Templates" to support combined spine/piece/pocket label printing. A new version (v0.6.6) was published. We'd appreciate any testing of this feature to see if it supports the diverse label printing needs of Alma users.

Here's a potential solution to the original problem in this issue from @EmeliaS . It may require some tweaking.

Define the template:

1. * Using the "table" tool in the toolbar next to the "text color" tool, add a three column, single row table to the template.
1. * Set the width and height of the first column to 22mm and 35mm.
1. * Set the width and height of the second column to 7mm and 35mm.
1. * Set the width and height of the third column to 73 mm and 35mm.
1. * Add the fields for the spine label in the first column.
1. * Leave the second column empty; this serves as the gap between the two labels.
1. * Add the fields for the piece/pocket label in the third column.
1. * Set the border style to "Hidden" for the table and each cell.
1. * Save the template.

Define the layout:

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