## Climate Data Metadata
<img src="https://user-images.githubusercontent.com/53538067/97708718-252a6100-1ab1-11eb-9ca8-41ff40caea68.png" width="500">
<img src="https://user-images.githubusercontent.com/53538067/97716156-2d879980-1abb-11eb-8b30-01a3c7f38746.png" width="600">


* 16 Climate Stations across the Nakdong Catchment
* Data Period: 1st Jan 2001 - 31st Dec 2018 (3 stations have different length)
* Variables
  * Daily Air Temperature (Low, Ave, High)
  * Daily Precipitation

## Precipitation
### How have monthly precipitations been over time?
![H_Mean_Monthly_Sum_Prep](https://user-images.githubusercontent.com/53538067/96630864-84e47780-130d-11eb-89b3-aeb07dcfc656.png)

* Features of Monthly Sum Precipitation
  * July, August and September usually see highest precipitations
  * Winter remain dry
* 2001, 2008, 2013, and 2015: dry years
  * 2015: the driest year in data
  * 7 year periodicity has something to do with ENSO
* In relation to the construction of the weirs
  * During the construction (2009-2011): consistent
  * Post construction: typical pattern and two dry years followed by less consistent pattern

### How have seasonal precipitations been over time?
* Season: Spring (3-5); Summer (6-8); Autumn (9-11); Winter(12-2)
![H_Mean_Seasonal_Sum_Prep](https://user-images.githubusercontent.com/53538067/96632316-6e3f2000-130f-11eb-81c4-d6a18c903abd.png)

* Summer has been the wettest season.
* 2013 and 2015: driest summer (below 500 mm)
* 2001, 2008, 2013, 2015: dry summer
* 2016 summer relatively dry with Spring and Autumn seeing rise in precipitation
 
### Yearly Precipitation
![H_Yearly_Prep_by_Station](https://user-images.githubusercontent.com/53538067/96646388-f9c2ac00-1323-11eb-9705-786a700a924b.png)
* As we see above, 2015 is one of the driest years with 2001 and 2008 in all climate stations.

## Temperature:
### How daily temperatures have changed over time in study area?
![W_Temp_Int_TS_3Type_Site](https://user-images.githubusercontent.com/53538067/97727296-2915ad80-1ac8-11eb-9bab-5d3da1faed42.png)

### Time Series Decomposition
* Average Daily Low, Mean, High daily Temperature by day over time
* Perform TS Decomposition
![W_Temp_Intp_Group_Day_TS_Analysis](https://user-images.githubusercontent.com/53538067/97755569-5460c280-1af1-11eb-85bd-be12d348bbfc.png)
  * Trend: fluctuating and gradually increasing
  * High Daily Temperature have bigger variations
#### Trend in TS
![W_Temp_Intp_Group_Day_TS_Trend](https://user-images.githubusercontent.com/53538067/97760300-b5d95f00-1afa-11eb-85dd-cd7d60bba6e4.png)
  * Slope in equations: High > Mean > Low, but very marginal

#### Does Temperature see any temporal/spatial variations?
##### First, How Low, Mean, High Monthly Temp data look like?
![W_Temp_Intp_Month_TS_C_High_Mean_Line](https://user-images.githubusercontent.com/53538067/97913889-e8779780-1d46-11eb-9084-f53012b884ec.png)
![W_Temp_Intp_Month_TS_C_Mean_Line](https://user-images.githubusercontent.com/53538067/97913890-e9a8c480-1d46-11eb-9ae5-db9f22bbe57a.png)
![W_Temp_Intp_Month_TS_C_Low_Mean_Line](https://user-images.githubusercontent.com/53538067/97913891-e9a8c480-1d46-11eb-9dee-80f90e57cd59.png)
   * They appear to have behaved similarly.
   * However, it's hard to tell any difference from this at naked eye.
##### TS Clustering: Dissimilarity and grouping
   * Perform Time Series Clustering Analysis for Monthly Temperature by weather stations
   * Monthly Data from 2002 to 2018 across 16 Stations (2 excluded)
###### 1) Dissimilarity: Correlation based dissimilarity for TS Clustering

###### 2) Grouping
   * North - South Division is seen, but the difference is marginal
   * 

