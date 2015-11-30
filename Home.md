# Welcome to the Khooshe wiki!

## About Khooshe:
Khooshe is for visualizing Big Data Points (GeoSpatial points data (latitude and longitudes)).
It is defined to be independent of how small or big the data is.

## How it works:
1. gets all point data (latitude and longitude)
2. finds some cluster from all points
3. finds center of each cluster (centroid)
4. store all centroid as one layer
5. classifies points belongs to each centroid
6. repeat steps 2 to 5 till there are no more centroid available
7. stores actual points data as a layer

## Requirements
1. Install gfortran and libatlas-base-dev. For mac users libatlas-base-dev is not required as it must be there already. You can install gcc through brew to get fortran compiler - `brew install gcc --without-multilib`
2. Install scipy - `pip install scipy`
3. Install numpy - `pip install numpy`

## How to use Khooshe:
1. Make sure you installed requirements
2. Check in code by "git clone https://github.com/MBoustani/Khooshe.git"
3. Copy [Sample Points](https://github.com/MBoustani/Khooshe/blob/master/sample_points/sample_points.csv) to the Khooshe folder
4. Run the Khooshe.py
5. After processed finished successfully, copy the 'tiles' folder to 'Visualizer/static' folder
6. Open the 'Visualizer/khoose_visualizer.html' with webserver (e.g. https://pypi.python.org/pypi/pyserve)

##Note:
If you are using your data points, the format should be CSV file with Latitude in first column and Longitude in second column, see example [Sample Points](https://github.com/MBoustani/Khooshe/blob/master/sample_points/sample_points.csv)

##[Demo](http://mboustani.github.io/khooshe.html)