Collection of hopefully interesting topics around [Tableau](http://www.tableau.com).
Most of the examples use the [DC Crime Data](http://opendata.dc.gov/datasets/crime-incidents-2016). A workbook with the data and examples can be found [here](https://github.com/gmuggs/teaching/blob/master/files/data/Crime%20in%20DC_map_v10.2.twbx).

#### Table of Contents  
[Cole Related](#cole-nussbaumer-knaflic-related)  
[Layouts and Visuals](#layout-and-visuals)  
[Data Manipulation](#data-manipulation)  
[Resource Links](#resources)  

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

## Lines/Bands in chart

[Tableau tutorial](https://www.tableau.com/learn/tutorials/on-demand/reference-lines)

Charts can be augmented using lines and bands: **Analytics->Reference Line**

![Lines, bands](https://github.com/gmuggs/teaching/blob/master/files/images/Tableau_lines.png)

Drag icon onto chart, select the respective variable (vertical or horizontal line/band) and choose constant as Value. This allows you to position the line/band wherever you want in the chart. 

## Dropdown Menus

If you have a filter that is shown, you can change its visual appearance by clicking on the down triangle. You can use for example a dropdown menu instead of checkboxes. 

![Dropdown menus](https://github.com/gmuggs/teaching/blob/master/files/images/Tableau_dropdown.png)

## Line chart - detail and total in one chart
Given line charts with a details, i.e., number of crimes detailed by offense over time, it is sometimes interesting to show a total as well. 
 
Check the following [article](http://kb.tableau.com/articles/howto/line-graph-with-line-for-total-sum-of-other-lines) on how to do that. Adapted to the DC crime map, it is done as follows.

* Drag Reportdatetime to Columns
* Right-click Reportdatetime in Columns and select Month (continuous).
* Drag "Number of Records" to Rows
* Drag "Number of Records" to Rows again
* Right-click on the second SUM(Number of Records) measure on Rows and select **Dual Axis**. This creates a new axis on the right since we effectively merged two charts.
* Right-click this new axis to the right of the view and select **Synchronize Axis**
* Select SUM(Number of Records) (2) on the Marks card (there are two).
* Drag Offense to Color
* Adjust the labels as needed, i.e., you can use a string for the Total line rather than an attribute as in the case of the  lines showing specific "Offenses". 

# Layout and Visuals

## Dashboard and layouts
[Tableau tutorial](https://www.tableau.com/learn/tutorials/on-demand/dashboard-layouts-and-formatting)

Floating layout vs. tiles layout

Size: Fixed size vs. automatic.

## Background maps
Use background maps from Mapbox by creating a free account. Links to maps can be found under **Styles**:

![Mapbox](https://github.com/gmuggs/teaching/blob/master/files/images/Tableau_mapbox.png) 

# Data Manipulation

## Spatial data and joins
Spatial data is a recent feature **introduced in Tableau 10.2**.

[Tutorial 1](https://onlinehelp.tableau.com/current/pro/desktop/en-us/maps_shapefiles.html)
[Tutorial 2](https://www.tableau.com/about/blog/2017/2/tackle-your-geospatial-analysis-ease-tableau-102-66018)

### Specific example of joining census block group data with crime data

For our DC crime data, we would like to combine it with census data to gain further insight.
 
1. Get data from dc gis: 
[Census Block Group data](http://opendata.dc.gov/datasets/census-block-groups-2010) + [description](http://opendata.dc.gov/datasets/census-block-groups-2010/data) of the data.

2. Join crime data (which we have already in our Workbook) with newly downloaded census data. 
The problem is that there are no matching attributes, so we have to calculate one when stating the join criterion:

![Join](https://github.com/gmuggs/teaching/blob/master/files/images/Tableau_join.png)

Crime blockid             |  Census block id (split into Tract + Blkgrp)
:-------------------------:|:-------------------------:
![Join](https://github.com/gmuggs/teaching/blob/master/files/images/Tableau_join_left.png)  |  ![Join](https://github.com/gmuggs/teaching/blob/master/files/images/Tableau_join_right.png)

The result is one big dataset…

3. New worksheet - crime map

* Drag geometry onto map
* Add geoid as detail
* Drag "Number of Records" onto color

4. New worksheet - crimecapita map

* New calculated field "Crime-capita" as [Number of Records]/[P0010001]
* Add filter for offense (dropdown)
* Drag geometry onto map
* Add geoid as detail
* Drag "Number of Records" onto color
* Add min/max label to map

# Resources

* [Tableau Training videos](https://www.tableau.com/learn/training)
* [Spatial datasets for Tableau incl. Census data](https://tableaumapping.bi/category/usa/)
* [Waterfall charts and other things](https://www.tutorialspoint.com/tableau/tableau_waterfall_charts.htm)
* [Parameters](http://onlinehelp.tableau.com/current/pro/desktop/en-us/parameters.html)