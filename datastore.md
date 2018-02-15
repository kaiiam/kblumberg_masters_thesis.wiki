My working datastore of awi data compiled to simulate a pangaea sparql endpoint populated with relevant FRAM data. 

for now the datasets are located in the directory: ``/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/temp_other_datasets``

**conventions**

All data files will be named using as simple a name as possible from the pangaea name preferably the first two words becoming lowercase with underscores for example: ``Inorganic nutrients measured on water bottle samples at AWI HAUSGARTEN during POLARSTERN cruise MSM29.`` will be named: ``inorganic_nutrients``

csv files will be converted to triple in .nt format. 

supplemental files with annotations will be be of the same name but be in .ttl format to differentiate them from the .nt files which are the triple version of the csv data. Within the supplemental file triples will be added about the csv files to state that they are a data matrix. Expressed as a triple by: ``file a obo:OBCS_0000120`` where a is rdf:type and [data matrix](http://purl.obolibrary.org/obo/OBCS_0000120) is the OBCS class OBCS_0000120, which was [recommended here](https://github.com/information-artifact-ontology/IAO/issues/202). With the supplemental file another axiom, is about, will link the csv file to an ontobee term. for example: file obo:IAO_0000136 obo:ENVO_00001999 . is about a marine water body. 

All .nt and .ttl files will be merged into a single ``datastore.ttl`` file by which to query. 

**NOTE I will probably need to post compose the annotation for many of the data columns for example Water Depth should be something like: subclass of depth and inheres in a water body.**

# Table of Contents:

[inorganic_nutrients](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#inorganic_nutrients)

[physical_oceanography](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#physical_oceanography)

[chlorophyll_a](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#chlorophyll_a)

[global_chlorophyll_a](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#global_chlorophyll_a)

[biogenic_particle_flux](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#biogenic_particle_flux)

[snow_height](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#snow_height)

[influence_snow_depth](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#influence_snow_depth)

[ice_algal_chlorophyll](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#ice_algal_chlorophyll)

[genomic_data](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#genomic_data)


### [inorganic_nutrients](https://doi.pangaea.de/10.1594/PANGAEA.834685)

Example in datastore as ``inorganic_nutrients.csv``

```
any23 rover -t -p -f ntriples -o inorganic_nutrients.nt inorganic_nutrients.csv
```
The data [is about](http://purl.obolibrary.org/obo/IAO_0000136) a: ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999)

The Date Time column's values were changed to match the ones in the ``physical_oceanography``, for the example in ``/kblumberg_masters_thesis/testing/test_inorganic_chem``

**Parameters:**

column | pending term | post compositional annotation: 
---|---|---|
Event | | ['centrally registered identifier'](http://purl.obolibrary.org/obo/IAO_0000578) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['observing process'](http://purl.obolibrary.org/obo/BCO_0000003) or ['specimen collection process'](http://purl.obolibrary.org/obo/OBI_0000659))
Date Time | | [temporal instant](http://purl.obolibrary.org/obo/BFO_0000021)  
Latitude | | [latitude coordinate measurement datum](http://purl.obolibrary.org/obo/OBI_0001620) 
Longitude | | [longitude coordinate measurement datum](http://purl.obolibrary.org/obo/OBI_0001621)  
Elevation | | ([elevation](http://purl.obolibrary.org/obo/PATO_0001687) or [depth](http://purl.obolibrary.org/obo/PATO_0001595)) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999))
Water Depth | | ([elevation](http://purl.obolibrary.org/obo/PATO_0001687) or [depth](http://purl.obolibrary.org/obo/PATO_0001595)) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999))
Nitrate | concentration of nitrate in seawater | ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ([nitrate](http://purl.obolibrary.org/obo/CHEBI_17632) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))
Nitrite | concentration of nitrite in seawater | ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ([nitrite](http://purl.obolibrary.org/obo/CHEBI_16301) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))
Silicate | concentration of silicate in seawater | ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['silicate(4-)'](http://purl.obolibrary.org/obo/CHEBI_29241) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))
Phosphate | concentration of phosphate in seawater | ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ([phosphate](http://purl.obolibrary.org/obo/CHEBI_26020) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))
Ammonium | concentration of ammonium in seawater | ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ([ammonium](http://purl.obolibrary.org/obo/CHEBI_28938) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))


### [physical_oceanography](https://doi.pangaea.de/10.1594/PANGAEA.861860) 

Example in datastore as ``physical_oceanography.csv``

```
any23 rover -t -p -f ntriples -o physical_oceanography.nt physical_oceanography.csv
```

The data [is about](http://purl.obolibrary.org/obo/IAO_0000136) a [marine current flow](part of phytoplankton PR). Pending the release of such class. 

For now I will for now use: [is about](http://purl.obolibrary.org/obo/IAO_0000136) a: ['marine current'](http://purl.obolibrary.org/obo/ENVO_01000067)

Latitude and longitude metadata was changed to match certain values from ``inorganic_nutrients``

column | single term annotation | need to create class | post compositional annotation: 
---|---|---| ---|
Date Time | | | [temporal instant](http://purl.obolibrary.org/obo/BFO_0000021)
Gear Identification Number | | | (['centrally registered identifier'](http://purl.obolibrary.org/obo/IAO_0000578) and ['manufactured product'](http://purl.obolibrary.org/obo/ENVO_00003074))
Water Depth | | | ([elevation](http://purl.obolibrary.org/obo/PATO_0001687) or [depth](http://purl.obolibrary.org/obo/PATO_0001595)) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999))
Pressure |  | | [pressure](http://purl.obolibrary.org/obo/PATO_0001025) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))
Temperature | | | [temperature](http://purl.obolibrary.org/obo/PATO_0000146) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))
Salinity | [salinity] | yes part of my PR | [osmolarity](http://purl.obolibrary.org/obo/PATO_0001655) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['salt'](http://purl.obolibrary.org/obo/CHEBI_24866) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))
Horizontal Current Velocity |  | could instead be a new class for horizontal velocity | [velocity](http://purl.obolibrary.org/obo/PATO_0002242) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine current'](http://purl.obolibrary.org/obo/ENVO_01000067) and ['has quality'](http://purl.obolibrary.org/obo/RO_0000086) some ['horizontal'](http://purl.obolibrary.org/obo/PATO_0001855))
Current Direction |  | submited cardinal direction issue on pato tracker | [direction](http://purl.obolibrary.org/obo/PATO_0000039)
East-west Current Velocity |  | could instead be a new class for velocity in eastern direction | [velocity](http://purl.obolibrary.org/obo/PATO_0002242) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine current'](http://purl.obolibrary.org/obo/ENVO_01000067))
North-south Current Velocity |  | could instead be a new class for velocity in northern direction | [velocity](http://purl.obolibrary.org/obo/PATO_0002242) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine current'](http://purl.obolibrary.org/obo/ENVO_01000067))
Oxygen | concentration of oxygen in seawater | | ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ([dioxygen](http://purl.obolibrary.org/obo/CHEBI_15379) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))


### [chlorophyll_a](https://doi.pangaea.de/10.1594/PANGAEA.855799)

The data set [is about](http://purl.obolibrary.org/obo/IAO_0000136): ['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999))

column | post compositional annotation: 
---|---|
Event | ['centrally registered identifier'](http://purl.obolibrary.org/obo/IAO_0000578) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['observing process'](http://purl.obolibrary.org/obo/BCO_0000003) or ['specimen collection process'](http://purl.obolibrary.org/obo/OBI_0000659))
Date Time | [temporal instant](http://purl.obolibrary.org/obo/BFO_0000021) 
Latitude | [latitude coordinate measurement datum](http://purl.obolibrary.org/obo/OBI_0001620)  
Longitude | [longitude coordinate measurement datum](http://purl.obolibrary.org/obo/OBI_0001621) 
Elevation | ([elevation](http://purl.obolibrary.org/obo/PATO_0001687) or [depth](http://purl.obolibrary.org/obo/PATO_0001595)) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999))
Water Depth |  ([elevation](http://purl.obolibrary.org/obo/PATO_0001687) or [depth](http://purl.obolibrary.org/obo/PATO_0001595)) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999))
Chlorophyll A |  ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))

### [global_chlorophyll_a](https://doi.pangaea.de/10.1594/PANGAEA.875879)

``global_chlorophyll_a.csv``

```
any23 rover -t -p -f ntriples -o global_chlorophyll_a.nt global_chlorophyll_a.csv
```
see log from [24.11.17](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log#241117),

from paper [Synergistic Exploitation of Hyper- and Multi-Spectral Precursor Sentinel Measurements to Determine Phytoplankton Functional Types (SynSenPFT)](https://www.frontiersin.org/articles/10.3389/fmars.2017.00203/full)

The data [is about](http://purl.obolibrary.org/obo/IAO_0000136) a [marine water body](http://purl.obolibrary.org/obo/ENVO_00001999)

I could also go with: [is about](http://purl.obolibrary.org/obo/IAO_0000136): ['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999))

column | post compositional annotation:
---|---| 
Ordinal Number | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some [specimen](http://purl.obolibrary.org/obo/OBI_0100051)
Date Time | [temporal instant](http://purl.obolibrary.org/obo/BFO_0000021)
Latitude | [latitude coordinate measurement datum](http://purl.obolibrary.org/obo/OBI_0001620)  
Longitude | [longitude coordinate measurement datum](http://purl.obolibrary.org/obo/OBI_0001621) 
Water Depth | ([elevation](http://purl.obolibrary.org/obo/PATO_0001687) or [depth](http://purl.obolibrary.org/obo/PATO_0001595)) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999))
Total Chlorophyll A |  ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))
Diatom Chlorophyll A | ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some [Bacillariophyta](http://purl.obolibrary.org/obo/NCBITaxon_2836))))
Haptophyte Chlorophyll A | ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some [Coccolithales](http://purl.obolibrary.org/obo/NCBITaxon_418917))))
Prokaryote Chlorophyll A  |  ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some [Bacteria](http://purl.obolibrary.org/obo/NCBITaxon_2))))
Database Cross Reference | [hasDbXref](http://www.geneontology.org/formats/oboInOwl#hasDbXref)

The paper mentions that the cyanobacterial chlorophyll a fraction is actually all prokaryotes. Thus the column ``Prok Chl A`` is not ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some [Cyanobacteria](http://purl.obolibrary.org/obo/NCBITaxon_1117))))


### [biogenic_particle_flux](https://doi.pangaea.de/10.1594/PANGAEA.714844)

```
any23 rover -t -p -f ntriples -o biogenic_particle_flux.nt biogenic_particle_flux.csv
```
need to add lat and long to annotation file

data is about 'marine particle sinking process' //part of plankton ecology PR

For now I will go with is about: ['material transport process'](http://purl.obolibrary.org/obo/ENVO_03000010) and (['has input'](http://purl.obolibrary.org/obo/RO_0002233) some ['marine snow'](http://purl.obolibrary.org/obo/ENVO_01000158))

column | post compositional annotation:
---|---| 
Water Depth | ([elevation](http://purl.obolibrary.org/obo/PATO_0001687) or [depth](http://purl.obolibrary.org/obo/PATO_0001595)) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999))
Date Time | ['zero-dimensional temporal region'](http://purl.obolibrary.org/obo/BFO_0000148)
Date Time End | ['zero-dimensional temporal region'](http://purl.obolibrary.org/obo/BFO_0000148)
Duration | ['one-dimensional temporal region'](http://purl.obolibrary.org/obo/BFO_0000038)
Sample Label | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some [specimen](http://purl.obolibrary.org/obo/OBI_0100051)
Seston Flux | [flux](http://purl.obolibrary.org/obo/PATO_0001030) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['marine snow'](http://purl.obolibrary.org/obo/ENVO_01000158))
Calcium Carbonate Flux | [flux](http://purl.obolibrary.org/obo/PATO_0001030) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine snow'](http://purl.obolibrary.org/obo/ENVO_01000158)) and (['composed primarily of'](http://purl.obolibrary.org/obo/RO_0002473) some (['calcium carbonate'](http://purl.obolibrary.org/obo/CHEBI_3311) and ['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['organic molecular entity'](http://purl.obolibrary.org/obo/CHEBI_50860))))
Particulate Organic Carbon Flux | [flux](http://purl.obolibrary.org/obo/PATO_0001030) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine snow'](http://purl.obolibrary.org/obo/ENVO_01000158)) and (['composed primarily of'](http://purl.obolibrary.org/obo/RO_0002473) some (['carbon atom'](http://purl.obolibrary.org/obo/CHEBI_27594) and ['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['organic molecular entity'](http://purl.obolibrary.org/obo/CHEBI_50860))))
Particulate Organic Nitrogen Flux | [flux](http://purl.obolibrary.org/obo/PATO_0001030) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine snow'](http://purl.obolibrary.org/obo/ENVO_01000158)) and (['composed primarily of'](http://purl.obolibrary.org/obo/RO_0002473) some (['nitrogen atom'](http://purl.obolibrary.org/obo/CHEBI_25555) and ['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['organic molecular entity'](http://purl.obolibrary.org/obo/CHEBI_50860))))
Particulate Silicon Flux | [flux](http://purl.obolibrary.org/obo/PATO_0001030) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine snow'](http://purl.obolibrary.org/obo/ENVO_01000158)) and (['composed primarily of'](http://purl.obolibrary.org/obo/RO_0002473) some (['silicon atom'](http://purl.obolibrary.org/obo/CHEBI_27573) and ['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['organic molecular entity'](http://purl.obolibrary.org/obo/CHEBI_50860))))


### [snow_height](https://doi.pangaea.de/10.1594/PANGAEA.846861)

```
any23 rover -t -p -f ntriples -o snow_height.nt snow_height.csv
```

link to [awi epic for the data](http://epic.awi.de/41615/)

data is about: ['first year ice'](http://purl.obolibrary.org/obo/ENVO_03000071)

column | single term annotation | need to create class | post compositional annotation:
---|---| ---| ---| 
Date Time | | |['temporal instant'](http://purl.obolibrary.org/obo/BFO_0000021)
Latitude ||| ['latitude coordinate measurement datum'](http://purl.obolibrary.org/obo/OBI_0001620) 
Longitude ||| ['longitude coordinate measurement datum'](http://purl.obolibrary.org/obo/OBI_0001621) 
Snow Height Sensor 1 | snow thickness | Part of MIxS PR | [thickness](http://purl.obolibrary.org/obo/PATO_0000915) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406))
Snow Height Sensor 2 | snow thickness | Part of MIxS PR | [thickness](http://purl.obolibrary.org/obo/PATO_0000915) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406))
Snow Height Sensor 3 | snow thickness | Part of MIxS PR | [thickness](http://purl.obolibrary.org/obo/PATO_0000915) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406))
Snow Height Sensor 4 | snow thickness | Part of MIxS PR | [thickness](http://purl.obolibrary.org/obo/PATO_0000915) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406))
Snow Height Mean | snow thickness | Part of MIxS PR | ['expected value'](http://purl.obolibrary.org/obo/OBCS_0000083) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) min 2  (['data item'](http://purl.obolibrary.org/obo/IAO_0000027) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ([thickness](http://purl.obolibrary.org/obo/PATO_0000915) and ['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406)))
Atmospheric Pressure | atmospheric pressure | Part of MIxS PR | [pressure](http://purl.obolibrary.org/obo/PATO_0001025) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some [atmosphere](http://purl.obolibrary.org/obo/ENVO_01000267))
Air Temperature | | | [temperature of air](http://purl.obolibrary.org/obo/ENVO_09200001) 
Ice Temperature | | | [temperature](http://purl.obolibrary.org/obo/PATO_0000146) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['sea ice'](http://purl.obolibrary.org/obo/ENVO_00002200))

### [influence_snow_depth](https://doi.pangaea.de/10.1594/PANGAEA.870689)

From data collection: [Influence of snow depth and surface flooding on light transmission through Antarctic pack ice, supplementary data](https://doi.pangaea.de/10.1594/PANGAEA.870706) and [paper](https://doi.org/10.1002/2016JC012325)

```
any23 rover -t -p -f ntriples -o influence_snow_depth.nt influence_snow_depth.csv
```

column | Single term annotation | need to create class | post compositional annotation:
---|---| ---| ---|
Date Time | | | [temporal instant](http://purl.obolibrary.org/obo/BFO_0000021) 
Latitude | | | [latitude coordinate measurement datum](http://purl.obolibrary.org/obo/OBI_0001620) 
Longitude | | | [longitude coordinate measurement datum](http://purl.obolibrary.org/obo/OBI_0001621) 
Relative Distance X |  | | [distance](http://purl.obolibrary.org/obo/PATO_0000040) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['sea ice'](http://purl.obolibrary.org/obo/ENVO_00002200))
Relative Distance Y | | | [distance](http://purl.obolibrary.org/obo/PATO_0000040) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['sea ice'](http://purl.obolibrary.org/obo/ENVO_00002200))
Sea Ice Thickness | sea ice thickness | yes part of cryoMIxS PR | [thickness](http://purl.obolibrary.org/obo/PATO_0000915) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['sea ice'](http://purl.obolibrary.org/obo/ENVO_00002200))
Signal Strength | | | ['degree of illumination'](http://purl.obolibrary.org/obo/PATO_0015013) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['sea ice'](http://purl.obolibrary.org/obo/ENVO_00002200))
Database Cross Reference | | | [hasDbXref](http://www.geneontology.org/formats/oboInOwl#hasDbXref)

the signal strength is about under-ice optical measurements, also described as Under-ice solar radiation, downwelling planar under-ice spectral irradiance (320–950 nm). So I'm pretty sure this column is about PATO:[degree of illumination](http://purl.obolibrary.org/obo/PATO_0015013)

We could try to make a class referring to a sub-sea ice environment, which would probably link to the class **environment determined by seawater beneath sea ice** which is under consideration in the cryoMIxS PR. 

The data is about Antarctic pack ice

from the [wiki on arctic ice pack](https://en.wikipedia.org/wiki/Arctic_ice_pack) it says ``The Arctic ice pack is the ice cover of the Arctic Ocean and its vicinity.`` So I can probably use the class with synonym **sea ice cover** which is under consideration in the cryoMIxS PR. 

Or this data could be about an ice sheet, a class whose definition could use some cleaning up. 

Pending the release of the cryoMIxS PR I can use the following post-composition for now:

['physical quality'](http://purl.obolibrary.org/obo/PATO_0001018) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['marine water body'](http://purl.obolibrary.org/obo/ENVO_00001999) and (['adjacent to'](http://purl.obolibrary.org/obo/RO_0002220) some ['sea ice'](http://purl.obolibrary.org/obo/ENVO_00002200))))

### ice_algal_chlorophyll

Comparing Springtime Ice-Algal Chlorophyll a and Physical Properties of Multi-Year and First-Year Sea Ice from the Lincoln Sea, Lange et al 2015 [collection of datasets here](https://doi.pangaea.de/10.1594/PANGAEA.842377) link to paper [here](https://doi.org/10.1371/journal.pone.0122418)

I'll take two datasets out of this collection one about multi year ice and one about first year ice, so I can enhance my competency question to be data about subclasses of [sea ice](http://purl.obolibrary.org/obo/ENVO_00002200)

Old idea could also make classes for the **sea ice texture class** mentioned in the paper in table 2. probaly won't get to this. 

For the column: ``Areal Chlorophyll A``: we intended to use the term: [water-based planetary surface](http://purl.obolibrary.org/obo/ENVO_01001193) however it isn't on ontobee, hence I guess it hasn't been released yet, so I will instead use ['liquid planetary surface'](http://purl.obolibrary.org/obo/ENVO_01000636)


#### [ice_algal_chlorophyll_myi](https://doi.pangaea.de/10.1594/PANGAEA.842359)

Data is about: (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and ['multiyear ice'](http://purl.obolibrary.org/obo/ENVO_03000073))

column | post compositional annotation: 
---|---| 
Identification | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some [specimen](http://purl.obolibrary.org/obo/OBI_0100051)
Site | [site](http://purl.obolibrary.org/obo/BFO_0000029)
Sea Ice Type | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['multiyear ice'](http://purl.obolibrary.org/obo/ENVO_03000073)
Ice Or Snow Depth |  [depth](http://purl.obolibrary.org/obo/PATO_0001595) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['multiyear ice'](http://purl.obolibrary.org/obo/ENVO_03000073) or ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406)))
Minimum Ice Or Snow Depth | [depth](http://purl.obolibrary.org/obo/PATO_0001595) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['multiyear ice'](http://purl.obolibrary.org/obo/ENVO_03000073) or ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406)))
Maximum Ice Or Snow Depth | [depth](http://purl.obolibrary.org/obo/PATO_0001595) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['multiyear ice'](http://purl.obolibrary.org/obo/ENVO_03000073) or ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406)))
Chlorophyll A Concentration |  ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))
Areal Chlorophyll A |  ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149) and ['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['liquid planetary surface'](http://purl.obolibrary.org/obo/ENVO_01000636)))))
Salinity | [osmolarity](http://purl.obolibrary.org/obo/PATO_0001655) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['salt'](http://purl.obolibrary.org/obo/CHEBI_24866) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some [meltwater](http://purl.obolibrary.org/obo/ENVO_01000722))))
Ice Or Snow Temperature | [temperature](http://purl.obolibrary.org/obo/PATO_0000146) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['multiyear ice'](http://purl.obolibrary.org/obo/ENVO_03000073) or ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406)))
Brine Volume | ['volume'](http://purl.obolibrary.org/obo/PATO_0000918) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['brine'](http://purl.obolibrary.org/obo/ENVO_00003044) )
Texture | ['morphology'](http://purl.obolibrary.org/obo/PATO_0000051) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['multiyear ice'](http://purl.obolibrary.org/obo/ENVO_03000073))
Sea Ice Type Portion |  ['fiat object part'](http://purl.obolibrary.org/obo/BFO_0000024) and ['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['multiyear ice'](http://purl.obolibrary.org/obo/ENVO_03000073)


#### [ice_algal_chlorophyll_fyi](https://doi.org/10.1594/PANGAEA.842363)

Data is about: (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and ['first year ice'](http://purl.obolibrary.org/obo/ENVO_03000071))

column | post compositional annotation: 
---|---| 
Identification | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some [specimen](http://purl.obolibrary.org/obo/OBI_0100051)
Site | [site](http://purl.obolibrary.org/obo/BFO_0000029)
Sea Ice Type | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['first year ice'](http://purl.obolibrary.org/obo/ENVO_03000071)
Ice Or Snow Depth |  [depth](http://purl.obolibrary.org/obo/PATO_0001595) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['first year ice'](http://purl.obolibrary.org/obo/ENVO_03000071) or ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406)))
Minimum Ice Or Snow Depth | [depth](http://purl.obolibrary.org/obo/PATO_0001595) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['first year ice'](http://purl.obolibrary.org/obo/ENVO_03000071) or ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406)))
Maximum Ice Or Snow Depth | [depth](http://purl.obolibrary.org/obo/PATO_0001595) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['first year ice'](http://purl.obolibrary.org/obo/ENVO_03000071) or ['snow'](http://purl.obolibrary.org/obo/ENVO_01000406)))
Chlorophyll A Concentration |  ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149))))
Areal Chlorophyll A |  ['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149) and ['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['liquid planetary surface'](http://purl.obolibrary.org/obo/ENVO_01000636)))))
Salinity | [osmolarity](http://purl.obolibrary.org/obo/PATO_0001655) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['salt'](http://purl.obolibrary.org/obo/CHEBI_24866) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some [meltwater](http://purl.obolibrary.org/obo/ENVO_01000722))))
Texture | ['morphology'](http://purl.obolibrary.org/obo/PATO_0000051) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['first year ice'](http://purl.obolibrary.org/obo/ENVO_03000071))
Sea Ice Type Portion |  ['fiat object part'](http://purl.obolibrary.org/obo/BFO_0000024) and ['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['first year ice'](http://purl.obolibrary.org/obo/ENVO_03000071)



## genomic_data

Abyssal and Bathyal metagenomic data provided by Jose Rapp. Run using the metagenomicNGS assembly and annotation pipeline available from: [here](https://github.com/pbuttigieg/aphros/tree/master/metaNGS) I don't have access to view it, but I have the script saved ``/kblumberg_masters_thesis/working/genomic_workflow``

Samples 1 and 2 collected from depths of 1244m and 2403m which best correspond to ['marine bathyal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000026)

Samples 3 and 4 collected from depths of 3531m and 5525m which best correspond to ['marine abyssal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000027)

Neritic transcriptomic data provided by Dr. David Probandt, from from [sandy sediment](http://purl.obolibrary.org/obo/ENVO_01000118) of a [marine neritic benthic zone biome](http://purl.obolibrary.org/obo/ENVO_01000025) of about 8 m depth. Use the first 4 samples: labeled X1, X2, X3, X4. 



### molecular_function_bathyal

data is about some: ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['deep marine sediment'](http://purl.obolibrary.org/obo/ENVO_00002113) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine bathyal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000026))))))

column | post compositional annotation: 
---|---| 
Molecular Function | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674)
Sample 1 Molecular Function Count| ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674))))
Sample 2 Molecular Function Count| ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674))))

### molecular_function_abyssal

data is about some: ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['deep marine sediment'](http://purl.obolibrary.org/obo/ENVO_00002113) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine abyssal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000027))))))

column | post compositional annotation: 
---|---| 
Molecular Function | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674)
Sample 1 Molecular Function Count| ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674))))
Sample 2 Molecular Function Count| ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674))))


### molecular_function_neritic

data is about some: ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['sandy sediment'](http://purl.obolibrary.org/obo/ENVO_01000118) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine neritic benthic zone biome'](http://purl.obolibrary.org/obo/ENVO_01000025))))))

column | post compositional annotation: 
---|---| 
Molecular Function | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674)
Sample 1 Molecular Function Count| ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674))))
Sample 2 Molecular Function Count| ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674))))
Sample 3 Molecular Function Count| ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674))))
Sample 4 Molecular Function Count| ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['molecular_function'](http://purl.obolibrary.org/obo/GO_0003674))))




### cellular_components_bathyal

data is about some: ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['deep marine sediment'](http://purl.obolibrary.org/obo/ENVO_00002113) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine bathyal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000026))))))

column | post compositional annotation: 
---|---| 
Cellular Components | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575)
Sample 1 Cellular Components Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575))))
Sample 2 Cellular Components Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575))))


### cellular_components_abyssal

data is about some: ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['deep marine sediment'](http://purl.obolibrary.org/obo/ENVO_00002113) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine abyssal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000027))))))

column | post compositional annotation: 
---|---| 
Cellular Components | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575)
Sample 1 Cellular Components Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575))))
Sample 2 Cellular Components Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575))))



### cellular_components_neritic

data is about some: ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['sandy sediment'](http://purl.obolibrary.org/obo/ENVO_01000118) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine neritic benthic zone biome'](http://purl.obolibrary.org/obo/ENVO_01000025))))))



column | post compositional annotation: 
---|---| 
Cellular Components | ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575)
Sample 1 Cellular Components Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575))))
Sample 2 Cellular Components Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575))))
Sample 3 Cellular Components Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575))))
Sample 4 Cellular Components Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['cellular_component'](http://purl.obolibrary.org/obo/GO_0005575))))


### biological_process_bathyal

data is about some: ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['deep marine sediment'](http://purl.obolibrary.org/obo/ENVO_00002113) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine bathyal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000026))))))

column | post compositional annotation: 
---|---| 
Biological Process| ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150)
Sample 1 Biological Process Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150))))
Sample 2 Biological Process Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150))))



### biological_process_abyssal

data is about some: ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['deep marine sediment'](http://purl.obolibrary.org/obo/ENVO_00002113) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine abyssal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000027))))))

column | post compositional annotation: 
---|---| 
Biological Process| ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150)
Sample 1 Biological Process Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150))))
Sample 2 Biological Process Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150))))


### biological_process_neritic

data is about some: ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['sandy sediment'](http://purl.obolibrary.org/obo/ENVO_01000118) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine neritic benthic zone biome'](http://purl.obolibrary.org/obo/ENVO_01000025))))))

column | post compositional annotation: 
---|---| 
Biological Process| ['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and ['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150)
Sample 1 Biological Process Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150))))
Sample 2 Biological Process Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150))))
Sample 3 Biological Process Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150))))
Sample 4 Biological Process Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['categorical label'](http://purl.obolibrary.org/obo/OBI_0000963) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some ['biological_process'](http://purl.obolibrary.org/obo/GO_0008150))))



### microbial_taxonomy_bathyal

*in the annotation have classes be an ['operational taxonomic unit matrix'](http://purl.obolibrary.org/obo/OBI_0001968) (or part thereof) instead of a ['data matrix'](http://purl.obolibrary.org/obo/OBCS_0000120). Make sure to add query cases for these in the query script.

data is about some: ['community species diversity'](http://purl.obolibrary.org/obo/PCO_0000019) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['deep marine sediment'](http://purl.obolibrary.org/obo/ENVO_00002113) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine bathyal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000026))))))

column | post compositional annotation: 
---|---| 
Sample 1 Operational Taxonomic Unit Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['community species diversity'](http://purl.obolibrary.org/obo/PCO_0000019) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004))))
Sample 2 Operational Taxonomic Unit Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['community species diversity'](http://purl.obolibrary.org/obo/PCO_0000019) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004))))
Domain | ([Bacteria](http://purl.obolibrary.org/obo/NCBITaxon_2) or [Archaea](http://purl.obolibrary.org/obo/NCBITaxon_2157) or [Eukaryota](http://purl.obolibrary.org/obo/NCBITaxon_2759))
Phylum | [phylum](http://purl.obolibrary.org/obo/NCBITaxon_phylum)
Class | [class](http://purl.obolibrary.org/obo/NCBITaxon_class)
Order | [order](http://purl.obolibrary.org/obo/NCBITaxon_order)
Family | [family](http://purl.obolibrary.org/obo/NCBITaxon_family)
Genus | [genus](http://purl.obolibrary.org/obo/NCBITaxon_genus)

### microbial_taxonomy_abyssal

*in the annotation have classes be an ['operational taxonomic unit matrix'](http://purl.obolibrary.org/obo/OBI_0001968) (or part thereof) instead of a ['data matrix'](http://purl.obolibrary.org/obo/OBCS_0000120). Make sure to add query cases for these in the query script.

data is about some: ['community species diversity'](http://purl.obolibrary.org/obo/PCO_0000019) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some (['deep marine sediment'](http://purl.obolibrary.org/obo/ENVO_00002113) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['marine abyssal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000027))))))

column | post compositional annotation: 
---|---| 
Sample 1 Operational Taxonomic Unit Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['community species diversity'](http://purl.obolibrary.org/obo/PCO_0000019) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004))))
Sample 2 Operational Taxonomic Unit Count | ['discrete random variable'](http://purl.obolibrary.org/obo/OBCS_0000135) and (['is about'](http://purl.obolibrary.org/obo/IAO_0000136) some (['community species diversity'](http://purl.obolibrary.org/obo/PCO_0000019) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some ['microbial community'](http://purl.obolibrary.org/obo/PCO_1000004))))
Domain | ([Bacteria](http://purl.obolibrary.org/obo/NCBITaxon_2) or [Archaea](http://purl.obolibrary.org/obo/NCBITaxon_2157) or [Eukaryota](http://purl.obolibrary.org/obo/NCBITaxon_2759))
Phylum | [phylum](http://purl.obolibrary.org/obo/NCBITaxon_phylum)
Class | [class](http://purl.obolibrary.org/obo/NCBITaxon_class)
Order | [order](http://purl.obolibrary.org/obo/NCBITaxon_order)
Family | [family](http://purl.obolibrary.org/obo/NCBITaxon_family)
Genus | [genus](http://purl.obolibrary.org/obo/NCBITaxon_genus)
