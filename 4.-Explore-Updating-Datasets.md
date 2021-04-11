# How to Update Data

Project AEDES relies on the following datasets as input data to the dashboard:

- **Satellite Data:** Satellite imaging data from [Sentinel Online Copernicus](https://sentinel.esa.int/web/sentinel/sentinel-data-access)
- **Local Weather Data:** Climate data from [DOST-PAGASA](http://bagong.pagasa.dost.gov.ph/climate/climatological-normals)
- **Google Data:** [Search trends for 'dengue' and related terms](https://trends.google.com/trends/explore?date=today%205-y&geo=PH&q=dengue)
- **Disease Surveillance Data**:  Regional cases and deaths data from [Department of Health](https://doh.gov.ph/statistics)

With its current prototype version, information on the dashboard is only available for a fixed period of time and pre-selected focus areas given the time constraints and limitations of developing an application during a hackathon.  With the exception of satellite data, all datasets covering monthly values for Philippine regions - NCR, Westrern Visayas, Eastern Visayas, and BARMM during the period of 2015-2018 were gathered, cleaned, and analyzed. Probable stagnant water locations were determined through satellite image data processing of water and vegetation indices  - Normalized Differenced Water Index (NDWI) and Fraction of Absorbed Photosynthetically Active Radiation (FAPAR), respectively.

## Google Search Trends

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b093e45f-cc71-4277-8d20-32e5c56fc228/dengue_-_Explore_-_Google_Trends_-_Google_Chrome_01_04_2021_1_52_55_pm_(2).png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b093e45f-cc71-4277-8d20-32e5c56fc228/dengue_-_Explore_-_Google_Trends_-_Google_Chrome_01_04_2021_1_52_55_pm_%282%29.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210409%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210409T121345Z&X-Amz-Expires=86400&X-Amz-Signature=ebba0035bf3c526ef5090c566e7c4b2c03d472a35682256e8d808ba912789ffa&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22dengue_-_Explore_-_Google_Trends_-_Google_Chrome_01_04_2021_1_52_55_pm_%282%29.png%22)

Search data of related dengue words from [Google Trends](https://trends.google.com/trends) are collected at the regional level using the following terms:

- *'dengue'*
- *'dengue fever'*
- *'dengue symptoms'*
- 'dengue medicine'
- *'dengue cure'*

The raw values, ranging between 0-100, represent search interest as proportion of all searches of the inputted term for a given period of time and location.  A value of 100 is the peak popularity of the term,  50 represents half of the popularity, and 0 means inadequate data. 

## Disease Surveillance Data

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6ba50f2d-29ba-4b69-a00f-8bde0df2a07c/Statistics___Department_of_Health_website_-_Google_Chrome_04_04_2021_9_12_12_am_%282%29.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210410%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210410T111428Z&X-Amz-Expires=86400&X-Amz-Signature=7a40e2e048728446f3a2dbc35f3ee6efd53187f93501ba336cecf4cfa0b2c3aa&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Statistics___Department_of_Health_website_-_Google_Chrome_04_04_2021_9_12_12_am_%282%29.png%22)

Monthly reported dengue cases and deaths of the selected regions from 2015 to 2018 were obtained from the public records of disease surveillance released by the Department of Health on their [website](https://doh.gov.ph/statistics). 

## Extract Weather Data

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f9efe7c4-2676-47bf-8bc6-9e5bb8280ee7/NAIA_-_Excel_10_04_2021_7_27_59_pm.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210410%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210410T112910Z&X-Amz-Expires=86400&X-Amz-Signature=a8fce1ffe81895f742edbeddc5f85d24f873a545d04e3c75ae688be3f8b632a2&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22NAIA_-_Excel_10_04_2021_7_27_59_pm.png%22)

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
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f3d32208-e25d-4dd5-83d1-e79cc38a5d69/image001.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T041959Z&X-Amz-Expires=86400&X-Amz-Signature=b7561fc12d18167378769aea5f2f9af40016ee4d23d205a3fb76d25bfb6f3e5d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image001.jpg%22)
  
  
**Expected Output:** Philippine image in Map window and Layer named Barangay will appear in

Layers window (see in QGIS window)

**1.5.** In the Layers window, right click on Barangays and choose Properties

**1.6.** Under Layer Properties > Source, click on Query Builder and fill out as shown (note: Name_2 field of

Barangay corresponds to the city name). Click TEST and OK.   

**QGIS Screenshot 2:** Setting up the City   
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f05f5648-7abb-4078-a030-98f04006f298/image003.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T043240Z&X-Amz-Expires=86400&X-Amz-Signature=9b543951e4885f670d2979cf7d99d60feeb5f5c1ccd9a3cc63a78eb6b3fb0e0a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image003.jpg%22)

**1.7.** Under Layer Properties > Source again, click APPLY and OK.

**1.8.** In the Layers window again, right click on Barangays and choose Export > Save Features As. Fill out the fields as shown then click OK  

**QGIS Screenshot 3:** Creating/Saving the City Shape File  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e4cf1014-7bce-4264-8596-2f5caa33364c/image005.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T043535Z&X-Amz-Expires=86400&X-Amz-Signature=3c34a41aadd7b86c23752bbfff11dc198f59e1d380199029c1c86feb551b4813&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image005.jpg%22)  

QGIS Screenshot 4: Loading the City Shape Layer   
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/db9f5acf-bd80-4259-ad14-94c2d7ebb5ef/image007.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T043814Z&X-Amz-Expires=86400&X-Amz-Signature=56130c11cf1cff2d62e879b447284065b235d215ad5eab3f935c3b0acd5d4d1e&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image007.jpg%22) 


**Expected Output:** new file CityName.shp (see in project folder), CityName layer in the Layer window and city map (see in QGIS window)

**1.9.** In the Layers window again, right click on CityName and choose Properties. Set Labels as shown then click APPLY. Set Symbology as shown then click APPLY. Click OK

**QGIS Screenshots 5 and 6:** Modifying the Labels and Symbology of the City Shape File

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/cb0f53ed-001d-436b-9825-035b15ff06a4/image009.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T045417Z&X-Amz-Expires=86400&X-Amz-Signature=81b1f98e9297325537d7c9f63f22c192e48d1a89922fa346c22a8b45a7923d7a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image009.jpg%22)

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d0984fc2-dde4-4a2e-969c-45bebcb4c5c8/image010.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T045508Z&X-Amz-Expires=86400&X-Amz-Signature=ace6606f7ea7b4c6d4ece4f05a345637ebac926d99255ac86a58c0be6ac5cdf4&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image010.jpg%22)  

**QGIS Screenshot 7:** City Map (sample output)  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/08c4e688-0d9c-4dc0-aaec-964547c38717/image012.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T050437Z&X-Amz-Expires=86400&X-Amz-Signature=bf490a8d46d9a633d1c030afe3267ae5f871afa7b8b6b2c47838a69f8f5c0bfb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image012.jpg%22) 

**Expected Output:** reformatted City map with barangay names (see in QGIS window)

**1.10.**  Save the project by clicking Project > Save (note: you now have a project with city map and layer)

### 2. Downloading Satellite Images of the City

**2.1.** Click on SCP then Download Products and fill out Login data as shown (note: you should create your

Sentinel account in scihub.copernicus.eu before this step). Do not click RUN yet.

**QGIS Screenshot 8:** SCP Login Data
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/132a2cd6-7f46-48d2-a0fc-a9e028279f60/image014.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T051209Z&X-Amz-Expires=86400&X-Amz-Signature=a37b45b1a6294e069ba03c9c307bcd59b929bfc6d0ddb45c5a50d6cbdc07f3e4&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image014.jpg%22)  

**2.2.** Still under SCP > Download products, set Download options as shown (note: only Sentinel-2 bands 3,

4, 5 and 8 should be selected). Do not click RUN yet. 

**QGIS Screenshot 9:** SCP Download options  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d692c74a-0142-4b3c-b071-7e53d825e295/image016.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T051319Z&X-Amz-Expires=86400&X-Amz-Signature=a2216bf5e6ebcfab623b0d8a938076b4a39ba5b66d1716199e8c62de8566b9ea&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image016.jpg%22)

2.3. Still under SCP > Download products, fill out Search as shown and then click FIND ![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/583d5144-6be9-4bb7-8e20-24c792459b99/image017.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T051604Z&X-Amz-Expires=86400&X-Amz-Signature=92c277f68b21f27987087d7e0c390aae7502f155c5a8fca9afe1614693b34ac0&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image017.jpg%22).  
Do not click RUN yet  

**notes:** 

1. *Max cloud cover may be set to 30% - 50% to acquire a good satellite image*
2. *Date from and To are randomly selected (you may set to start and end of a specific year)*
3. *UL and LR correspond to the Upper-Left and Lower-Right coordinates [Long, Lat] of the city which may be acquired from google.com*

**QGIS Screenshot 10:** SCP Finding the Satellite  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b24f69ea-b373-4e67-b27d-af68b146fec5/image019.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T053402Z&X-Amz-Expires=86400&X-Amz-Signature=89b7b83d02d761d3360f8d89371d81cd22a961019d3314eae647e6b6c275daec&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image019.jpg%22)

**QGIS Screenshot 11:** SCP Product List
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ed247fd4-3d14-445e-9fc1-5aaf02ecab89/image021.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T053426Z&X-Amz-Expires=86400&X-Amz-Signature=61e70685f2d0f6a8796568e3cbb8a0a9f05af08d3ab00ab7c2ffe0a8414845dd&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image021.jpg%22)

**Expected output:** Product list will display satellite data for the specified city and dates

**2.4.** Look at the Product list, click on the Sentinel-2 Product with low CloudCover. This will load the preview image at the right. (note: you may need to try a few product no. before you can choose the one with the best image).

**QGIS Screenshot 12:** SCP Selecting the Satellite with Low CloudCover  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/36c015aa-24ab-4c95-a329-976dc098ea64/image023.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T054054Z&X-Amz-Expires=86400&X-Amz-Signature=c993e5af18fdd2ae3b5c7c73ade8240fd3dbae39d2b91a04ebdbf9a3b3c49e83&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image023.jpg%22)

**2.5.** Once the best Product has been chosen (highlighted in blue), click to preview the image in the Main Window

**QGIS Screenshot 13:** Image Preview of the Selected Satellite Data  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/901b0718-46ab-48fa-ad31-ef571372c5ae/image026.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T054117Z&X-Amz-Expires=86400&X-Amz-Signature=387a42dc12a60771a3f7c701e43df400b58c6e9bc2dc35ea9eba0195b97637e2&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image026.jpg%22)

**Expected output:** The blurred image of the city will appear in the Map and the corresponding

JP2 will appear in the Layers window

- Go back to SCP > Download products > Search, with the Sentinel-2 product selected or highlighted (see previous image), you may now click RUN. Select the Project Folder where to save the images. This will start downloading the satellite images. (note: downloading of satellite images takes around 1 to 2 hours). To check the status of Download, look at the QGIS Main window.

**QGIS Screenshot 14:** Downloading the Selected Satellite Data  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/604b0bf5-758c-4fb1-b23a-cceb72f8104e/image028.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T060102Z&X-Amz-Expires=86400&X-Amz-Signature=056d92dc43e93bb562e36244b09c139394c67ad5b0db75c5993f9fcc8c101894&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image028.jpg%22)

- After completion of download, confirm by checking the Layers window and the Project Folder

**QGIS Screenshot 15:** Layers Window with the Downloaded B03, B04, B05 and B08 Images  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/adfaa74c-974b-4076-9152-ca5803b303be/image030.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T060136Z&X-Amz-Expires=86400&X-Amz-Signature=29bb90debf118ac356ce4718b1ee18164b03d0133223149f552390c9b823cdfb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image030.jpg%22)

**Expected Output:** The 4 Sentinel Band images (B03, B04, B05 and B08)

**QGIS Screenshot 16:** Project Folder with the Downloaded B03, B04, B05 and B08 jp2 Files  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/720cd7fd-d47a-45e7-9ce7-19a5d54b60ff/image032.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T060302Z&X-Amz-Expires=86400&X-Amz-Signature=bcbc4b83fb13e67f433a9af27d32011d09962a41d342429a26b23dc392f76eda&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image032.jpg%22)

**Expected Output:** These 4 JP2 files are located inside the Project Folder

****Under SCP > Band Set, check that the 4 Bandset images are available. Refresh the window by clicking the button under Single band list 

**QGIS Screenshot 17:** Updated SCP Band Set  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/5e130b9f-f5db-4c74-9a0d-5108703b5809/image036.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T083347Z&X-Amz-Expires=86400&X-Amz-Signature=2db54b3e0a3481f1dc871582dc8d3b56946f0e2cb541767e8a12445f4fbad41d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image036.jpg%22) 


### 3. Processing the Satellite Images

**3.1.** Go to SCP > Band calc, click on the Refresh button  to update the Band list

**3.2.** To calculate NDWI, paste the following formula in Expression

**("bandset#b1"-"bandset#b4")/("bandset#b1"+"bandset#b4") **

**QGIS Screenshot 18:** SCP Band calc for NDWI  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/5e2cb830-2c00-4749-8f16-791192d7739b/image038.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T083551Z&X-Amz-Expires=86400&X-Amz-Signature=59b0e47e269f969e26994a14a77c76b19b8f8ab710ba07995e991793747181f8&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image038.jpg%22) 

### **3.3.** Click RUN and Save the Raster output as NDWI.tif 

**QGIS Screenshot 19:** NDWI.tif in Main Window    
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a1047451-b2ff-472f-9cc2-23e1f42be415/image040.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T083722Z&X-Amz-Expires=86400&X-Amz-Signature=c88af6627b380da88bc2da5ecdcae048bf123bb7f41a10b570857f47f577038f&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image040.jpg%22)

**Expected Output:** NDWI.tif in Project Folder and NDWI Layer and Image

**3.4.** After NDWI, calculate FAPAR by typing the following formula in Expression (still under SCP > Band calc)

**(("bandset#b4"-"bandset#b2")/("bandset#b4"+"bandset#b2")*(1.25-0.025))** 

**QGIS Screenshot 20:** SCP Band calc for FAPAR  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b1c66d35-1482-4c19-84fe-c98a132756a1/image042.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T084005Z&X-Amz-Expires=86400&X-Amz-Signature=fcdc3f74ac607b4ec83ca76911e3290bcc9d0f580aa70b981cf8bcfae0bde77f&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image042.jpg%22)

### **3.5.** Click RUN and Save the Raster output as FAPAR.tif

**QGIS Screenshot 21:** FAPAR.tif in Main Window  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/01b32d7d-f4bd-4d51-8e43-a41e68334917/image044.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T084047Z&X-Amz-Expires=86400&X-Amz-Signature=e254438a8ea1f0bef295b9fe19bac2cd34b4593aa5103e1e058c9806ca07ff5a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image044.jpg%22)

**Expected Output:** FAPAR.tif in Project Folder and FAPAR Layer and Image

**3.6.** Click on Project > Save. (note: it is advisable to save the project every time a new data or image is generated)

### **3.7.** Click on Processing > Toolbox, search for and click “Clip raster by mask layer”  

**QGIS Screenshot 22:** Searching for Clip Raster by Mask Layer  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3c252115-a2f1-4f2f-a880-29312611414b/image046.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T084224Z&X-Amz-Expires=86400&X-Amz-Signature=8d026fee0e72351ec810a6298fa9271fc548523d7c56dd672328578f0e14b474&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image046.jpg%22)  

**3.8.** Under Clip Raster by Mask Layer, set the Parameters as shown and click RUN. 

**QGIS Screenshot 23:** Generating NDWI_clipped Image  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/26d45ba9-229b-4424-8fd1-a7f6836c52a6/image048.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T085741Z&X-Amz-Expires=86400&X-Amz-Signature=6d7ad11209e65e947ac49ecfc119794379d753b528f4079ae1698536aef192cb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image048.jpg%22) 

**3.9.** Check the Layers window, right click on Clipped (mask), then Export > Save As. This will open the Save Raster Layer window. Save as NDWI_clipped.tif 

**QGIS Screenshot 24:** Exporting the Clipped Mask

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/abf5f56c-67aa-4779-9ae7-9856dc502cd5/image050.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T085844Z&X-Amz-Expires=86400&X-Amz-Signature=b8ee0e0a30604e2531000cc0494d2e11b4d4e3bbbb58138c9564631335a3fc62&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image050.jpg%22) 

**QGIS Screenshot 25:** Saving the NDWI_clipped Image  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e473bc9a-64f3-4902-8f23-5efbdd1ea097/image049.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T085941Z&X-Amz-Expires=86400&X-Amz-Signature=1aa551d1ddd51996cd57d4fe869e6150c96bcb905e59cc2386a68cb1f9ea323a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image049.jpg%22)

**3.10.** Do the same for FAPAR. Under Clip Raster by Mask Layer, set the Parameters as shown and click RUN. 

**QGIS Screenshot 26:** Generating FAPAR_clipped Image  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c170aebb-762c-4d7f-878b-75bb3c8cd104/image054.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T090110Z&X-Amz-Expires=86400&X-Amz-Signature=6250526ca01bd5d2772358696ea4d65caa2550a385219a9442ae339dff56961b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image054.jpg%22) 

**3.11.** Check the Layers window, right click on Clipped (mask), then Export > Save As. This will open the Save Raster Layer window. Save as FAPAR_clipped.tif 

**QGIS Screenshot 27:** Exporting the Clipped Mask  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/af7cda50-9ec4-4e11-bc10-d7d6a912e38c/image056.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T090200Z&X-Amz-Expires=86400&X-Amz-Signature=ebed221eb15899809a2ea18ce74c64d67b4947eb56fc6a521de4cd5bae74005a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image056.jpg%22) 

**QGIS Screenshot 28:** Saving the FAPAR_clipped Image  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2cb9ac11-944e-44df-818f-a946b0f418e6/image058.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T092048Z&X-Amz-Expires=86400&X-Amz-Signature=905647cab09f0f6daf5513e6edbd6885fc677917a4aaab42df65d57fb1667cdb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image058.jpg%22) 

**3.12.** Save the project.

**3.13.**  View the generated NDWI and FAPAR clipped images. Right click on NDWI_clipped or FAPAR_clipped > Properties, go to Symbology. Change the Render type to Singleband Pseudocolor. Under color ramp, choose Blues for NDWI and Greens for FAPAR. Click APPLY and OK. See sample images below. 

**QGIS Screenshot 29:** FAPAR_clipped Image with Greens  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d51e4048-c89a-4e4a-b7fa-30d3ac53f118/image060.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T092308Z&X-Amz-Expires=86400&X-Amz-Signature=a79a3b082337c7c2127f26efb6daf8803d28a449689de865ab1c30f45de4dfdd&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image060.jpg%22) 

**QGIS Screenshot 30:** NDWI_clipped Image with Blues   

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6e4c1e1e-3d69-4e11-ba10-0e5620a474e2/image062.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T092430Z&X-Amz-Expires=86400&X-Amz-Signature=54d3a1421b7ddae3d457dc896db5746bca2bfd6c97a1845b8a8a200f05221765&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image062.jpg%22) 

**3.14.** Compute for the Stagnant Water. Click on Raster then Raster Calculator. Type the following formula in the Raster Calculator Expression (and save the file as StagnantWater.tif):

**(("NDWI_clipped@1" > 0.xx) AND ("FAPAR_clipped@1" > 0.xx)) * 1**  

where 0.xx is variable depending on the FAPAR/NDWI values (note: you may set to 0.10 by default) 

**QGIS Screenshot 31:** Computing and Generating Stagnant Water Image  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a8130cd7-c3d5-4c81-a6e4-69e6c2d94bb2/image064.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T092627Z&X-Amz-Expires=86400&X-Amz-Signature=e177dee2f2dad9b6f38428c4cfffbca86ac0fa06d6c5a3faaccf913a9ff7b1fb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image064.jpg%22) 

**QGIS Screenshot 32:** Stagnant Water Layer and Image 

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/90cae040-f448-4c84-a0cf-a7e02f9f3ecf/image066.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T092710Z&X-Amz-Expires=86400&X-Amz-Signature=ee933dc497fe79aec7e5fdb4582412a8d721e1fc5fe73dd19fc2ea8b91f0c2ad&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image066.jpg%22) 

**Expected Output:** StagnantWater.tif in Project Folder and StagnantWater Layer and Image 

### 4. Generating the Output Table

**4.1.** Under Processing > Toolbox, click Raster pixels to points to convert StagnantWater.tif to Vector points. Click RUN 

**QGIS Screenshot 33:** Converting StagnantWater Image to Vector Points  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a730b4e3-4dc4-414a-bb25-649f5758ba58/image070.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T092843Z&X-Amz-Expires=86400&X-Amz-Signature=bca11897a9abe1229df5444b0496499ef1c4b8ee966a9ad1366b9cff013c6fa4&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image070.jpg%22)

**4.2.** In the Layer window, right click on the generated Vector points, select Properties > Source. Click Query Builder and set as shown (“VALUE” = 1). This will filter the Stagnant Water points when generating the table (note: without filtering, the output table will include even the zero values which will make the processing very slow). Click TEST and OK. 

**QGIS Screenshot 34:** Filtering the Stagnant Water Points  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/092067bf-1f82-4454-8b1c-4d937cab4d21/image068.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T093510Z&X-Amz-Expires=86400&X-Amz-Signature=74c3d748fb57a9f746008140044e14672e95af22a89accb77771fe8412291497&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image068.jpg%22) 

**4.3.** Back in the Layer window, right click on the Vector points, select Toggle Editing. Right click on the Vector points again, select Open Attribute Table. Click the Open Field Calculator button 

**QGIS Screenshot 35:** Vector points Attribute Table

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/1304ebe0-3a76-4c6e-a7a3-be96df4bc954/image074.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T095641Z&X-Amz-Expires=86400&X-Amz-Signature=392382cfaf4de20f0fd49be9399b63e6088613b329b5ff43f7fe09f0238ffc62&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image074.jpg%22)

**4.4.** Fill out the Field Calculator as shown to add the Longitude field. Click OK. 

**QGIS Screenshot 36:** Adding the Longitude Field to the Vector Points  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3c95e709-ad67-490e-a71a-0db8c270a5b4/image076.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T095814Z&X-Amz-Expires=86400&X-Amz-Signature=202b53ce9d42ebec82590acf5f5ba0cebf7f2244255bfc8c53a7286eac292376&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image076.jpg%22)

**4.5.** Repeat for the Latitude field. Fill out the Field Calculator as shown then click OK. 

**QGIS Screenshot 37:** Adding the Latitude Field to the Vector Points  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c80e8f82-d9b4-40d7-b633-74065aec0b9b/image078.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T095859Z&X-Amz-Expires=86400&X-Amz-Signature=a0f2e37ede557556bd7442fc97c7443c76b134584de48a4251fba0b7d89c7d59&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image078.jpg%22) 

**4.6.** View the updated Vector points table and click the Toggle editing mode. Click SAVE. 

**QGIS Screenshot 38:** Updated Vector points Attribute Table
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/84a83389-69a6-4c7d-b056-21eea7121263/image080.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T101329Z&X-Amz-Expires=86400&X-Amz-Signature=8d4cc38dda645f5607188c95bf4ba7140ceda1876f413237a6c24fde9b3e9b8d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image080.jpg%22) 

**Expected Output:** Vector Points with Longitude and Latitude Fields (GPS Coordinates)

**4.7.** Under Processing > Toolbox, click Join attributes by location and set as shown. This will generate the Joined layer (in the Layer window, right click on Joined Layer > Open Attribute Table – see below). 

**QGIS Screenshot 39:** Join Attributes by Location  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/929342ad-9ba7-4379-bb90-818c1b92be5a/image082.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T101439Z&X-Amz-Expires=86400&X-Amz-Signature=1dfca1f718712fef0ec0b2555876ddd20818cccb1c130a486b779e147db8bf7f&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image082.jpg%22) 

**QGIS Screenshot 40:** Joined Layer Attribute Table  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8e678b3c-d287-4c6b-9edb-87c3d211ac36/image084.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T101509Z&X-Amz-Expires=86400&X-Amz-Signature=4a78e0810c6b392b505f8c126bac90bdddec7683b5acbd976af7d504e104ba6b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image084.jpg%22) 

**Expected Output:** Joined Layer with GPS Coordinates and Barangay Fields

**4.8.** In the Layer window, right click on the generated Joined layer. Select Export > Save Features As and fill out as shown to save the Joined layer as CSV File 

**QGIS Screenshot 41:** Saving/Exporting the Joined Layer as CSV File 

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/56f0f5d2-9362-4104-a02c-fe680e566650/image086.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T101558Z&X-Amz-Expires=86400&X-Amz-Signature=46ef93e539884b3810c9fdaa494cf98e1dbf58e4222f0ef6253d4fc101c3abe6&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image086.jpg%22) 

**4.9.** The generated CSV file can be opened using Excel

**QGIS Screenshot 42:** CSV File of Potential Dengue Hotspots (Stagnant Water Locations) in the City  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/5fcdfc71-db6e-40e3-b024-cbd1738b600d/image088.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T101640Z&X-Amz-Expires=86400&X-Amz-Signature=313ed792c474793df846f1760907b1d5df3ab0e89b31ab191d0b3566fb74815d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image088.jpg%22) 

**Expected Output:** CSV File with Long, Lat and Barangay Fields

**4.10.** The CSV File output corresponds to the stagnant water locations (or potential Dengue hotspots) as shown below. These are the red dots when viewed using the OpenStreetMap. 

**QGIS Screenshot 43:** Stagnant Water Points in OpenStreetMap  
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4a0d1f1e-027e-4cf8-9e9f-e67d02746d48/image090.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210411%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210411T101751Z&X-Amz-Expires=86400&X-Amz-Signature=841680c87f58ded27890f55c9a4670b7ae65c689801241fc0f038b656772d9b2&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22image090.jpg%22)