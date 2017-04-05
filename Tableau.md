Collection of hopefully interesting topics around [Tableau](http://www.tableau.com).

# Cole Nussbaumer-Knaflic related

## Grid lines 
Can be removed using the following menu path: **Format -> Workbook -> Lines**

![Tableau grid lines](https://github.com/gmuggs/teaching/blob/master/files/images/Tableau_grid_lines.png)

## Labels next to chart elements

Labels -> Marks brings up the following menu:

![Tableau labels](https://github.com/gmuggs/teaching/blob/master/files/images/Tableau_labels.png)

Check "Show mark labels" and selecting end of line.
If the respective attribute is not shown, drag it onto Label icon. Then it can be selected in "Text".

Clicking on "Font" brings up another window. Choose "Match Mark Color" for the label to have the same color as chart element.

### Adding space for label

Sometimes the labels overlap with chart element. A way to add some space to the right of the chart is given at [here](http://www.vizwiz.com/2017/02/label-spacing.html). 
Essentially, one extends the x-dimension of the chart as follows:

* Add calculated field - `DATE(DATEADD('month',1,{MAX([Reportdatetime])}))`
* Add to this field to detail.
* Create reference line using this new attribute. 

## Highlight lines

* Create **Set** from Dimension, e.g., which Offense in the case of the DC crime data -> Homicide.
* Drag onto Size icon - controls thickness. This automatically create "IN/OUT (Set)" element in Marks.
* Independently, color each line separately by editing the colors in the legend. 
* Control labeling, i.e., only label lines that are in Set 
    * Calculated dimension: `If [Set 1] then [Offense] else "" end`
    * Drag new dimension onto label


