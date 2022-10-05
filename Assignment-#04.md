# 1.  
library(sf)  
library(here)  
st_layers(here("prac3_data", "gadm36_AUS.gpkg"))  

![image](https://user-images.githubusercontent.com/112999828/193193707-c2faad6e-f4e4-4ffa-b4f0-696208a8f769.png)  
  
# 2.  
library(sf)   
Ausoutline <- st_read(here("prac3_data", "gadm36_AUS.gpkg"),   
                      layer='gadm36_AUS_0')  

![image](https://user-images.githubusercontent.com/112999828/193193899-9401e1b6-7f46-4516-8840-1715113dc9b8.png)  

# 3.   
print(Ausoutline)  
![image](https://user-images.githubusercontent.com/112999828/193194147-2295eea2-2d3a-44ee-8893-12a20d41b31e.png)

# 4  
library(sf)  
st_crs(Ausoutline)$proj4string  
![image](https://user-images.githubusercontent.com/112999828/193194411-47fa919f-ffe3-4d32-8442-28b034740c57.png)  

# 5  
Ausoutline <- Ausoutline %>%  
  st_set_crs(., 4326)  

 or more concisely  
Ausoutline <- st_read(here("w3", "gadm36_AUS.gpkg"),   
                      layer='gadm36_AUS_0') %>%   
  st_set_crs(4326)  
![image](https://user-images.githubusercontent.com/112999828/193194816-faccd286-e991-4e16-b934-def7c11e416c.png)  

# 6  
From sf to sp  
AusoutlineSP <- Ausoutline %>%  
  as(., "Spatial")  

From sp to sf  
AusoutlineSF <- AusoutlineSP %>%  
  st_as_sf()   
  
# 7  
library(raster)  
jan<-raster(here("prac3_data", "wc2.1_5m_tavg_01.tif"))  
have a look at the raster layer jan  
jan  
![image](https://user-images.githubusercontent.com/112999828/193196322-1957b728-ce62-4657-9cee-1359ec70e779.png)  

# 8   
plot(jan)  

![image](https://user-images.githubusercontent.com/112999828/193196532-81b4cdf0-42c4-4a87-a8a3-93e8b26cfe04.png)  

# 9  
set the proj 4 to a new object  
newproj<-"+proj=moll +lon_0=0 +x_0=0 +y_0=0 +ellps=WGS84 +datum=WGS84 +units=m +no_defs"  
get the jan raster and give it the new proj4  
pr1 <- jan %>%  
  projectRaster(., crs=newproj)  
plot(pr1)   








