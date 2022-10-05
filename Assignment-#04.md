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
look in our folder, find the files that end with .tif and   
library(fs)  
dir_info("w3/")  
  
library(tidyverse)  
listfiles<-dir_info("w3/") %>%  
  filter(str_detect(path, ".tif")) %>%  
  dplyr::select(path)%>%  
  pull()  
  
have a look at the file names   
listfiles  


![image](https://user-images.githubusercontent.com/112999828/193980984-2176b5c3-a199-444c-b3e3-7223b4d0ab7e.png)  

# 10   
worldclimtemp <- listfiles %>%  
  stack()  

have a look at the raster stack  
worldclimtemp  

![image](https://user-images.githubusercontent.com/112999828/193981837-bf6d3f01-8060-4804-a98d-f6e06135a872.png)  

# 11  
 access the january layer  
worldclimtemp[[1]]    
![image](https://user-images.githubusercontent.com/112999828/193982110-3098014e-c8f9-4c81-a9c0-fc1d7a3fd82f.png)  

# 12  
access the january layer  
worldclimtemp[[1]]  

month <- c("Jan", "Feb", "Mar", "Apr", "May", "Jun",   
           "Jul", "Aug", "Sep", "Oct", "Nov", "Dec")  

names(worldclimtemp) <- month  

worldclimtemp$Jan  
![image](https://user-images.githubusercontent.com/112999828/193982367-d5d1ec20-4bd9-41fb-935c-4950246c7794.png)  

# 13   
site <- c("Brisbane", "Melbourne", "Perth", "Sydney", "Broome", "Darwin", "Orange",   
          "Bunbury", "Cairns", "Adelaide", "Gold Coast", "Canberra", "Newcastle",   
          "Wollongong", "Logan City" )  
lon <- c(153.03, 144.96, 115.86, 151.21, 122.23, 130.84, 149.10, 115.64, 145.77,   
         138.6, 153.43, 149.13, 151.78, 150.89, 153.12)  
lat <- c(-27.47, -37.91, -31.95, -33.87, 17.96, -12.46, -33.28, -33.33, -16.92,   
         -34.93, -28, -35.28, -32.93, -34.42, -27.64)  
#Put all of this inforamtion into one list   
samples <- data.frame(site, lon, lat, row.names="site")  
Extract the data from the Rasterstack for all points   
AUcitytemp<- raster::extract(worldclimtemp, samples)  
  
Aucitytemp2 <- AUcitytemp %>%   
  as_tibble()%>%   
  add_column(Site = site, .before = "Jan")  
![image](https://user-images.githubusercontent.com/112999828/193982556-bc1a2622-1ba2-44f2-9c1e-a34d14a2b24a.png)
   
# 14  
![image](https://user-images.githubusercontent.com/112999828/193983432-c9f081da-aabb-45d7-9ea9-7ff1cbaa347d.png)
 











