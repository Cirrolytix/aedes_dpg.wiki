# How to Update Data

Project AEDES relies on the following datasets as input data to the dashboard:

- **Satellite Data:** Satellite imaging data from [Sentinel Online Copernicus](https://sentinel.esa.int/web/sentinel/sentinel-data-access)
- **Local Weather Data:** Climate data from [DOST-PAGASA](http://bagong.pagasa.dost.gov.ph/climate/climatological-normals)
- **Google Data:** [Search trends for 'dengue' and related terms](https://trends.google.com/trends/explore?date=today%205-y&geo=PH&q=dengue)
- **Disease Surveillance Data**:  Regional cases and deaths data from [Department of Health](https://doh.gov.ph/statistics)

With its current prototype version, information on the dashboard is only available for a fixed period of time and pre-selected focus areas given the time constraints and limitations of developing an application during a hackathon.  With the exception of satellite data, all datasets covering monthly values for Philippine regions - NCR, Westrern Visayas, Eastern Visayas, and BARMM during the period of 2015-2018 were gathered, cleaned, and analyzed. Probable stagnant water locations were determined through satellite image data processing of water and vegetation indices  - Normalized Differenced Water Index (NDWI) and Fraction of Absorbed Photosynthetically Active Radiation (FAPAR), respectively.

## Google Search Trends

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/1.png)

Search data of related dengue words from [Google Trends](https://trends.google.com/trends) are collected at the regional level using the following terms:

- *'dengue'*
- *'dengue fever'*
- *'dengue symptoms'*
- 'dengue medicine'
- *'dengue cure'*

The raw values, ranging between 0-100, represent search interest as proportion of all searches of the inputted term for a given period of time and location.  A value of 100 is the peak popularity of the term,  50 represents half of the popularity, and 0 means inadequate data. 

## Disease Surveillance Data

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/2.png)

Monthly reported dengue cases and deaths of the selected regions from 2015 to 2018 were obtained from the public records of disease surveillance released by the Department of Health on their [website](https://doh.gov.ph/statistics). 

## Extract Weather Data

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/3.png)

Average rainfall and temperature were sourced out from the available weather stations of the DOST-PAG-ASA in the targeted areas. Data is available via an official request addressed to the Climatology and Agrometeorology Division (CAD) of DOST-PAGASA with a corresponding paid service fee. More details on the request process can be found [here](http://bagong.pagasa.dost.gov.ph/climate/climatological-normals).


## Extract Satellite Data

In the following sections we describe in detail the step-by-step procedure on how to acquire and process Sentinel2 band satellite data using QGIS 3.4 to determine stagnant water locations in the specified city. The generated output is a CSV file which contains the coordinates of these potential Dengue hotspots computed from the FAPAR and NDWI of the satellite image.

### 1. Creating the QGIS Project for the City

**1.1.** Create a new folder for the project in Windows Explorer (note: you can assign the CityName as folder name)

**1.2.** Open **QGIS 3.4** and click Project > New

**1.3.** Click Project > Save as, go to the new folder you’ve just created and type CityName.qgz (note: you now have a blank project for the city)

**1.4.** Import Barangays.shp (note: download this file from PhilGis.org if not yet available) by clicking on Layer >

Data Source Manager > Vector. Fill out the fields as shown, then click ADD and CLOSE 

   
**QGIS Screenshot 1:** Setting up the Philippine Barangays    
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/4.jpg)
  
  
**Expected Output:** Philippine image in Map window and Layer named Barangay will appear in

Layers window (see in QGIS window)

**1.5.** In the Layers window, right click on Barangays and choose Properties

**1.6.** Under Layer Properties > Source, click on Query Builder and fill out as shown (note: Name_2 field of

Barangay corresponds to the city name). Click TEST and OK.   

**QGIS Screenshot 2:** Setting up the City   
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/5.jpg)

**1.7.** Under Layer Properties > Source again, click APPLY and OK.

**1.8.** In the Layers window again, right click on Barangays and choose Export > Save Features As. Fill out the fields as shown then click OK  

**QGIS Screenshot 3:** Creating/Saving the City Shape File  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/6.jpg)  

QGIS Screenshot 4: Loading the City Shape Layer   
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/7.jpg) 


**Expected Output:** new file CityName.shp (see in project folder), CityName layer in the Layer window and city map (see in QGIS window)

**1.9.** In the Layers window again, right click on CityName and choose Properties. Set Labels as shown then click APPLY. Set Symbology as shown then click APPLY. Click OK

**QGIS Screenshots 5 and 6:** Modifying the Labels and Symbology of the City Shape File

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/8.jpg)

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/9.jpg)  

**QGIS Screenshot 7:** City Map (sample output)  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/10.jpg) 

**Expected Output:** reformatted City map with barangay names (see in QGIS window)

**1.10.**  Save the project by clicking Project > Save (note: you now have a project with city map and layer)

### 2. Downloading Satellite Images of the City

**2.1.** Click on SCP then Download Products and fill out Login data as shown (note: you should create your

Sentinel account in scihub.copernicus.eu before this step). Do not click RUN yet.

**QGIS Screenshot 8:** SCP Login Data
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/11.jpg)  

**2.2.** Still under SCP > Download products, set Download options as shown (note: only Sentinel-2 bands 3,

4, 5 and 8 should be selected). Do not click RUN yet. 

**QGIS Screenshot 9:** SCP Download options  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/12.jpg)

2.3. Still under SCP > Download products, fill out Search as shown and then click FIND ![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/13.jpg).  
Do not click RUN yet  

**notes:** 

1. *Max cloud cover may be set to 30% - 50% to acquire a good satellite image*
2. *Date from and To are randomly selected (you may set to start and end of a specific year)*
3. *UL and LR correspond to the Upper-Left and Lower-Right coordinates [Long, Lat] of the city which may be acquired from google.com*

**QGIS Screenshot 10:** SCP Finding the Satellite  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/14.jpg)

**QGIS Screenshot 11:** SCP Product List
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/15.jpg)

**Expected output:** Product list will display satellite data for the specified city and dates

**2.4.** Look at the Product list, click on the Sentinel-2 Product with low CloudCover. This will load the preview image at the right. (note: you may need to try a few product no. before you can choose the one with the best image).

**QGIS Screenshot 12:** SCP Selecting the Satellite with Low CloudCover  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/16.jpg)

**2.5.** Once the best Product has been chosen (highlighted in blue), click to preview the image in the Main Window

**QGIS Screenshot 13:** Image Preview of the Selected Satellite Data  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/17.jpg)

**Expected output:** The blurred image of the city will appear in the Map and the corresponding

JP2 will appear in the Layers window

- Go back to SCP > Download products > Search, with the Sentinel-2 product selected or highlighted (see previous image), you may now click RUN. Select the Project Folder where to save the images. This will start downloading the satellite images. (note: downloading of satellite images takes around 1 to 2 hours). To check the status of Download, look at the QGIS Main window.

**QGIS Screenshot 14:** Downloading the Selected Satellite Data  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/18.jpg)

- After completion of download, confirm by checking the Layers window and the Project Folder

**QGIS Screenshot 15:** Layers Window with the Downloaded B03, B04, B05 and B08 Images  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/19.jpg)

**Expected Output:** The 4 Sentinel Band images (B03, B04, B05 and B08)

**QGIS Screenshot 16:** Project Folder with the Downloaded B03, B04, B05 and B08 jp2 Files  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/20.jpg)

**Expected Output:** These 4 JP2 files are located inside the Project Folder

****Under SCP > Band Set, check that the 4 Bandset images are available. Refresh the window by clicking the button under Single band list 

**QGIS Screenshot 17:** Updated SCP Band Set  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/21.jpg) 


### 3. Processing the Satellite Images

**3.1.** Go to SCP > Band calc, click on the Refresh button  to update the Band list

**3.2.** To calculate NDWI, paste the following formula in Expression

**("bandset#b1"-"bandset#b4")/("bandset#b1"+"bandset#b4") **

**QGIS Screenshot 18:** SCP Band calc for NDWI  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/22.jpg) 

### **3.3.** Click RUN and Save the Raster output as NDWI.tif 

**QGIS Screenshot 19:** NDWI.tif in Main Window    
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/23.jpg)

**Expected Output:** NDWI.tif in Project Folder and NDWI Layer and Image

**3.4.** After NDWI, calculate FAPAR by typing the following formula in Expression (still under SCP > Band calc)

**(("bandset#b4"-"bandset#b2")/("bandset#b4"+"bandset#b2")*(1.25-0.025))** 

**QGIS Screenshot 20:** SCP Band calc for FAPAR  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/24.jpg)

### **3.5.** Click RUN and Save the Raster output as FAPAR.tif

**QGIS Screenshot 21:** FAPAR.tif in Main Window  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/25.jpg)

**Expected Output:** FAPAR.tif in Project Folder and FAPAR Layer and Image

**3.6.** Click on Project > Save. (note: it is advisable to save the project every time a new data or image is generated)

### **3.7.** Click on Processing > Toolbox, search for and click “Clip raster by mask layer”  

**QGIS Screenshot 22:** Searching for Clip Raster by Mask Layer  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/26.jpg)  

**3.8.** Under Clip Raster by Mask Layer, set the Parameters as shown and click RUN. 

**QGIS Screenshot 23:** Generating NDWI_clipped Image  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/27.jpg) 

**3.9.** Check the Layers window, right click on Clipped (mask), then Export > Save As. This will open the Save Raster Layer window. Save as NDWI_clipped.tif 

**QGIS Screenshot 24:** Exporting the Clipped Mask

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/28.jpg) 

**QGIS Screenshot 25:** Saving the NDWI_clipped Image  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/29.jpg)

**3.10.** Do the same for FAPAR. Under Clip Raster by Mask Layer, set the Parameters as shown and click RUN. 

**QGIS Screenshot 26:** Generating FAPAR_clipped Image  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/30.jpg) 

**3.11.** Check the Layers window, right click on Clipped (mask), then Export > Save As. This will open the Save Raster Layer window. Save as FAPAR_clipped.tif 

**QGIS Screenshot 27:** Exporting the Clipped Mask  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/31.jpg) 

**QGIS Screenshot 28:** Saving the FAPAR_clipped Image  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/32.jpg) 

**3.12.** Save the project.

**3.13.**  View the generated NDWI and FAPAR clipped images. Right click on NDWI_clipped or FAPAR_clipped > Properties, go to Symbology. Change the Render type to Singleband Pseudocolor. Under color ramp, choose Blues for NDWI and Greens for FAPAR. Click APPLY and OK. See sample images below. 

**QGIS Screenshot 29:** FAPAR_clipped Image with Greens  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/33.jpg) 

**QGIS Screenshot 30:** NDWI_clipped Image with Blues   

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/34.jpg) 

**3.14.** Compute for the Stagnant Water. Click on Raster then Raster Calculator. Type the following formula in the Raster Calculator Expression (and save the file as StagnantWater.tif):

**(("NDWI_clipped@1" > 0.xx) AND ("FAPAR_clipped@1" > 0.xx)) * 1**  

where 0.xx is variable depending on the FAPAR/NDWI values (note: you may set to 0.10 by default) 

**QGIS Screenshot 31:** Computing and Generating Stagnant Water Image  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/35.jpg) 

**QGIS Screenshot 32:** Stagnant Water Layer and Image 

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/36.jpg) 

**Expected Output:** StagnantWater.tif in Project Folder and StagnantWater Layer and Image 

### 4. Generating the Output Table

**4.1.** Under Processing > Toolbox, click Raster pixels to points to convert StagnantWater.tif to Vector points. Click RUN 

**QGIS Screenshot 33:** Converting StagnantWater Image to Vector Points  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/37.jpg)

**4.2.** In the Layer window, right click on the generated Vector points, select Properties > Source. Click Query Builder and set as shown (“VALUE” = 1). This will filter the Stagnant Water points when generating the table (note: without filtering, the output table will include even the zero values which will make the processing very slow). Click TEST and OK. 

**QGIS Screenshot 34:** Filtering the Stagnant Water Points  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/38.jpg) 

**4.3.** Back in the Layer window, right click on the Vector points, select Toggle Editing. Right click on the Vector points again, select Open Attribute Table. Click the Open Field Calculator button 

**QGIS Screenshot 35:** Vector points Attribute Table

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/39.jpg)

**4.4.** Fill out the Field Calculator as shown to add the Longitude field. Click OK. 

**QGIS Screenshot 36:** Adding the Longitude Field to the Vector Points  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/40.jpg)

**4.5.** Repeat for the Latitude field. Fill out the Field Calculator as shown then click OK. 

**QGIS Screenshot 37:** Adding the Latitude Field to the Vector Points  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/41.jpg) 

**4.6.** View the updated Vector points table and click the Toggle editing mode. Click SAVE. 

**QGIS Screenshot 38:** Updated Vector points Attribute Table
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/42.jpg) 

**Expected Output:** Vector Points with Longitude and Latitude Fields (GPS Coordinates)

**4.7.** Under Processing > Toolbox, click Join attributes by location and set as shown. This will generate the Joined layer (in the Layer window, right click on Joined Layer > Open Attribute Table – see below). 

**QGIS Screenshot 39:** Join Attributes by Location  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/43.jpg) 

**QGIS Screenshot 40:** Joined Layer Attribute Table  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/44.jpg) 

**Expected Output:** Joined Layer with GPS Coordinates and Barangay Fields

**4.8.** In the Layer window, right click on the generated Joined layer. Select Export > Save Features As and fill out as shown to save the Joined layer as CSV File 

**QGIS Screenshot 41:** Saving/Exporting the Joined Layer as CSV File 

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/45.jpg) 

**4.9.** The generated CSV file can be opened using Excel

**QGIS Screenshot 42:** CSV File of Potential Dengue Hotspots (Stagnant Water Locations) in the City  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/46.jpg) 

**Expected Output:** CSV File with Long, Lat and Barangay Fields

**4.10.** The CSV File output corresponds to the stagnant water locations (or potential Dengue hotspots) as shown below. These are the red dots when viewed using the OpenStreetMap. 

**QGIS Screenshot 43:** Stagnant Water Points in OpenStreetMap  
![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Explore%20Updating%20Datasets/47.jpg)