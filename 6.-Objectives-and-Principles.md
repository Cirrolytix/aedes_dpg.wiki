# Objectives and Principles

Our proposed solution intends to builds on this work by the following principles:

- We test and propose independent and mixed models that combine Google searches and climate data to detect possible factors that affect dengue cases and deaths as well as provide an accurate forecast.
- We provide the information on an easily navigable interactive web
application accessible by the public to help disseminate crucial
information and also assist in public health efforts to prevent and
contain the disease.

![https://github.com/aedesproject/nasa_hack/raw/master/deck/dengue_data.png](https://github.com/aedesproject/nasa_hack/raw/master/deck/dengue_data.png)

Logically, the behavior captured by the datasets in our study is:

1. First, precipitation and temperature climate creates mosquito-breeding environments
2. Mosquitoes spread and get infected by existing dengue cases, thereby spreading the disease
3. New infections cause alarm which drives internet searches for dengue
4. Dengue cases result in deaths
5. Cases and deaths are reported to public health officials

Therefore by detecting #1 and #3 we can address and hopefully disrupt the disease cycle before an epidemic spreads.

## 

## Selecting Pilot Areas For Prototype

For our initial prototype we decided to focus on four areas:

- National Capital Region (Quezon City as a focus)
- Eastern Visayas (Tacloban City as a focus)
- Western Visayas (Iloilo City as a focus)
- ARMM (Cotabato City as a focus)

We selected the above areas due to availability of local weather 
station in these locations. We decided on NCR as a default and added the
 three other cities due to the observed spike in Google Searches for 
dengue related terms indicating possible prevailing public panic in 
these areas.

Google Searches Spiking in July:

![https://github.com/aedesproject/nasa_hack/raw/master/deck/dengue_searches.png](https://github.com/aedesproject/nasa_hack/raw/master/deck/dengue_searches.png)

## 

## Predicting Dengue Cases and Deaths

We propose to forecast dengue cases and deaths using a combination of:

- Climate Data: Average monthly temperature readings from local weather stations
- Climate Data: Average monthly rainfall (precipitation) readings from local weather stations
- Google Data: Search index for 'dengue', 'dengue symptoms', 'dengue cure', and 'dengue medicine'
- Lagged values for Climate factors, Google data, and actual cases and deaths

![https://github.com/aedesproject/nasa_hack/raw/master/deck/dengue_model.png](https://github.com/aedesproject/nasa_hack/raw/master/deck/dengue_model.png)

## 

## Surfacing Mosquito Hotspots From Satellite Data

We propose calculating dengue hotspots from satellite images as the intersection of the following:

- Fraction of Absorbed Photosynthetically Active Radiation (FAPAR) to identify areas with vegetation.
- Normalized Difference Water Index (NDWI) to identify areas with water.

Combining the two indices and testing for various thresholds we can approximate areas that have stagnant water which are breeding grounds for mosquitoes.

![https://github.com/aedesproject/nasa_hack/raw/master/deck/satellite.png](https://github.com/aedesproject/nasa_hack/raw/master/deck/satellite.png)

## 

## Results

We visualized the resulting models on a web interface for easy navigation. Check the prototype [here](https://aedesproject.org/demo/).

The preliminary run of our forecast model shows we are able to approximate the trendmonth-to-date dengue cases (R 0.82). We also 
visualized the dengue hotspots on an interactive map that can zoom down to street level for public health sector targeting.