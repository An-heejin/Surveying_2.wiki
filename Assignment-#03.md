# 1
 install.packages(c("sf", "tmap", "tmaptools", "RSQLite", "tidyverse"),   
                 repos = "https://www.stats.bris.ac.uk/R/")  
  
![image](https://user-images.githubusercontent.com/112999828/190915133-8aeabfdc-f340-4ea8-83e6-70593a305c86.png)

  
# 2
library(sf)
 change this to your file path!!!  
shape <- st_read("C:/Users/1dksg/OneDrive/바탕 화면/측량학/과제 2/statistical-gis-boundaries-london (1)/statistical-gis-boundaries-london/ESRI/London_Borough_Excluding_MHW.shp")  
  
![image](https://user-images.githubusercontent.com/112999828/190916411-f58f8f53-cbb1-434d-92dd-fd3cb460f904.png)
  

# 3
shape <- st_read("London_Borough_Excluding_MHW.shp"), summary(shape)  
  
![image](https://user-images.githubusercontent.com/112999828/190916665-5a128674-1829-4b78-ab65-d7f68b36e947.png)  


# 4
plot(shape)  
  
![image](https://user-images.githubusercontent.com/112999828/190916751-51d61ef3-cde2-4564-8141-625a90995fe9.png)  


# 5
library(sf)  
shape %>%   
  st_geometry() %>%  
  plot()    
  
![image](https://user-images.githubusercontent.com/112999828/190916800-7de23006-f918-4c25-9cd2-de90dee4da25.png)    


# 6
library(tidyverse)  
this needs to be your file path again  
mycsv <- read_csv("C:/Users/1dksg/OneDrive/바탕 화면/측량학/과제 2/flytipping_borough.csv",locale = locale("ko", encoding = "euc-kr"))  
  
![image](https://user-images.githubusercontent.com/112999828/190919452-94f4b3a3-112c-4a1e-af6f-acfd74977a52.png)


# 7
mycsv   
shape <- shape%>%   
  merge(.,   
        mycsv,   
        by.x="GSS_CODE",    
        by.y="Row_Labels")     
shape%>%   
  head(shape, n=10)  
  
![image](https://user-images.githubusercontent.com/112999828/190922821-3d8bfd60-cb8e-4249-9596-d3bd67b39247.png)  


# 8
library(tmap)  
tmap_mode("plot")  
 change the fill to your column name if different  
shape %>%  
  qtm(.,fill = "2011-12")  
  
![image](https://user-images.githubusercontent.com/112999828/190922867-3c5a6102-d237-40b4-a8bf-7bb611146a54.png)  

# 9
shape %>%  
  st_write(.,"C:/Users/1dksg/OneDrive/바탕 화면/측량학/과제 2.gpkg",  
           "london_boroughs_fly_tipping",  
           delete_layer=TRUE)  

![image](https://user-images.githubusercontent.com/112999828/190967886-e4cd2b9f-46f2-484b-be1d-a703a3b0cfb4.png)
  
# 10
con <- dbConnect(RSQLite::SQLite(),dbname="C:/Users/1dksg/OneDrive/바탕 화면/측량학/과제 2.gpkg")  
con %>%   
  dbListTables()  
  
![image](https://user-images.githubusercontent.com/112999828/190969306-8a1e3ff4-782a-4320-bbec-bfaa8b6a9e4a.png)
  

# 11
con %>%   
  dbWriteTable(.,  
               "original_csv",  
               mycsv,  
               overwrite=TRUE)  

con %>%   
  dbDisconnect()  

![image](https://user-images.githubusercontent.com/112999828/191400358-422b43bc-9622-4b3f-a695-05a3792abbe5.png)





 








