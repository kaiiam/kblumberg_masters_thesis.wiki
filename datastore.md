My working datastore of awi data compiled to simulate a pangaea sparql endpoint populated with relevant FRAM data. 

**conventions**

All data files will be named using as simple a name as possible from the pangaea name preferably the first two words becoming lowercase with underscores for example: ``Inorganic nutrients measured on water bottle samples at AWI HAUSGARTEN during POLARSTERN cruise MSM29.`` will be named: ``inorganic_nutrients``

csv files will be converted to triple in .nt format

supplemental files with annotations will be be of the same name but be in .ttl format to differentiate them from the .nt files which are the triple version of the csv data. 

# Table of Contents:

[inorganic_nutrients](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#inorganic_nutrients-12-parameters)

[physical_oceanography](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#physical_oceanography-11-parameters)


### [inorganic_nutrients](https://doi.pangaea.de/10.1594/PANGAEA.834685) 12 parameters

Example in datastore as ``inorganic_nutrients.csv``

```
any23 rover -t -p -f ntriples -o inorganic_nutrients.nt inorganic_nutrients.csv
```

The Date Time column's values were changed to match the ones in the ``physical_oceanography``. 

**Parameters:**

sample | nitrate | temperature | status
---|---|---|---
1 | 0.4 | 3 | active
2 | 0.3 | 6 | dormant
... | ... | ... | ...

column | annotation | need to create class
---|---| ---|
Event | | 
Date Time | | 
Latitude | | 
Longitude | | 
Elevation | | 
Water Depth | | 
Nitrate | | 
Nitrite | | 
Silicate | | 
Phosphate | | 
Ammonium | | 




### [physical_oceanography](https://doi.pangaea.de/10.1594/PANGAEA.861860) 11 parameters 

Example in datastore as ``physical_oceanography.csv``

```
any23 rover -t -p -f ntriples -o physical_oceanography.nt physical_oceanography.csv
```

Latitude and longitude metadata was changed to match certain values from ``inorganic_nutrients``