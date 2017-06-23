The output format can be one of the following: 

*temporary
*shapefile 
*postGIS layer. 

All the attributes and their values are copied in the cleaned layer. However, when lines of the input layer have been merged, in the **temporary** and  **shapefile** format the attributes of the lines are not merged. The assigned attributes are derived from one of the merged lines randomly. In **postgis format** the attributes of merged lines are converted to arrays of unique values of their ancestors. The postgis format supports numeric, text, bigint and boolean either as arrays or not. 
