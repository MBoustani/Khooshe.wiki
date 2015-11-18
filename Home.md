# Welcome to the Khooshe wiki!

## About Khooshe:
Khooshe is for visualizing Big Data Points (GeoSpatial points data (latitude and longitudes)).
It is defined to be independent of how small or big the data is.

## How it works:
1. gets all point data (longitude and latitude)
2. finds some cluster from all points
3. finds center of each cluster (centroid)
4. store all centroid as one layer
5. classifies points belongs to each centroid
6. repeat steps 2 to 5 till there are no more centroid available
7. stores actual points data as a layer

## How to use Khooshe:
1. Make sure install numpy and scipy
2. Check in code by "git clone https://github.com/MBoustani/Khooshe.git"
3. Copy [Sample Points](https://github.com/MBoustani/Khooshe/blob/master/sample_points/sample_points.csv) to the Khooshe folder
4. Run the Khooshe.py
5. After processed finished successfully, copy the 'tiles' folder to 'Visualizer/static' folder
6. Open the 'Visualizer/khoose_visualizer.html' file

##Note:
If you are using your data points, the format should be CSV file with Longitude in first column and Latitude in second column, see example [Sample Points](https://github.com/MBoustani/Khooshe/blob/master/sample_points/sample_points.csv)

##[Demo](http://mboustani.github.io/khooshe.html)