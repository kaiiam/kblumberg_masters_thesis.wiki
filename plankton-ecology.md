A project to represent the knowledge about plankton ecology bloom processes etc, to be paired with AWI chlorophyll A satellite data compiled by Dr. Tillman, which Pier will analyze. 

# Index
[background](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/plankton-ecology#background)

[Ontology](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/plankton-ecology#ontology)

# background

[Diatom Phenology in the Southern Ocean: Mean Patterns, Trends and the Role of Climate Oscillations](https://pdfs.semanticscholar.org/b32c/41cfaa75f498a6dfed77d9589ae4d7003234.pdf) Associated with  Tillman satellite chlorophyll data and the plankton bloom ontology classes. 

instructions from pier [here](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log#280917)

[Eduard Bauerfeind](https://www.researchgate.net/profile/Eduard_Bauerfeind) is a good source of publications on the subject. 

Add sea ice controlled bloom as a subclass of algal bloom 
[Janout et al 2016](http://epic.awi.de/42466/1/Janout_et_al-2016-Geophysical_Research_Letters.pdf) paper for reference Include zooplankton bloom as causally downstream of a phytoplankton bloom also make a note to add ice associated communities Add sea ice primary production Needs coordination with ECOCORE 

make terms for zooplankton and phytoplankton blooms, link to ECOCORE, link to chlorophyll A data 

The Janout et al 2016 paper is on sea ice retreat so hopefully ideas and terms from this can be connected to sea ice, and phytoplankton. 

from [this paper](https://academic.oup.com/plankt/article/22/1/91/1549635/The-relationship-between-phytoplankton-biovolume) Chlorophyll a is common to all photosynthetic organisms. Furthermore, it is the most abundant photosynthetic pigment and it is relatively easy and rapid to quantify.

[Influence of the physical environment on polar phytoplankton blooms: A case study in the Fram St](http://www.sciencedirect.com/science/article/pii/S0924796313002649) publication from Mariana Soppa about phytoplankton time series and phenology sent by Tilman. 

I will read chapter 3 of the modeling book to get some incites into how modelers deal with population and community growth and death dynamics, and I would like to generalize this to encoding some basic ecological population dynamics concepts into PCO. Perhaps I could make the population community growth events like plankton bloom have a more general superclass along the lines of a population bloom in PCO. Which may also fit in with concepts about overfishing and population collapse to get at the idea of fish stock collapse and restoration. 

# Ontology 
Ontologizing population blooms. Background ideas described [here](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log#051017) Describing lag phase, log phase/exponential phase, stationary phase, death phase, using the terms from the logistic growth equation in the definition.

**PCO:**

### [logistic population growth](http://purl.obolibrary.org/obo/PCO_0000012)
//existing PCO term with definition:
> A population process that leads to an increase in the numbers of individuals in a population following a logistic (S-shaped) curve. Generally occurs when the population has a carrying capacity in a particular habitat.

new definition:
```
A population growth process during which the size of a population increases, following a logistic (S-shaped) curve controlled by both the population's growth rate and carrying capacity in a particular habitat. Models of such growth process generally assume that the population growth rate declines with increasing population as fewer resources are available to each individual within the population as the population size increases. 
```
``is a PCO:population growth``
``has quality PCO:carrying capacity``
``has quality PCO:population growth rate``
``occurs in NCBITaxon:cellular organisms``
//should the quality of a population hierarchy be ported to PATO?

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### lagged population growth 
```
A population growth process during which the size of a population does not change (increase or decrease) as the population adapts to environmental conditions such that they may begin to grow. 
```
``is a PCO:population growth``
``causally upstream of PCO:exponential population growth``
``has quality PATO:lagged population growth rate``
``BFO:occupies spatiotemporal region lagged population growth phase``
``occurs in NCBITaxon:cellular organisms``

//RO:contains process relation between the x population growth process, a material entity (NCBITaxon:cellular organisms) and spaciotemporal region (the phase class)

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### [exponential population growth](http://purl.obolibrary.org/obo/PCO_0000013)
//existing PCO term with definition:
> A population growth process that leads to an exponential increase in the number of individuals in a population.

new definition:
```
A population growth process during which the size of a population increases exponentially, controlled by the population's growth rate. Models of such growth process generally assume the amount of resources available to to each individual is constant regardless of the population size. 
```
``is a PCO:population growth``
``has synonym logarithmic population growth`` 
``causally upstream of PCO:stationary population growth``
``has quality PCO:population growth rate``
``has quality PATO:exponential population growth rate``
``BFO:occupies spatiotemporal region exponential population growth phase``
``occurs in NCBITaxon:cellular organisms``

Comment:
> Sometimes the terms logarithmic and exponential growth are used interchangeably. This class only represents a concept of a logarithmic growth process and should not be confused with logistic population growth which refers to the entire S curve model and not just the logarithmic phase. 

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### stationary population growth
```
A population growth process during which the size of a population does not change (increase or decrease) due to the population's growth rate being equal to the population's death rate. This occurs when a population has reached the carrying capacity for its environment.
```
``is a PCO:population growth``
``causally upstream of PCO:declining population growth``
``has quality PCO:population growth rate``
``has quality PCO:carrying capacity``
``has quality PCO:population death rate``
``has quality PATO:stationary population growth rate``
``BFO:occupies spatiotemporal region stationary population growth phase``
``occurs in NCBITaxon:cellular organisms``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### declining population growth
```
A population growth process during which the size of a population decreases due to the population's growth rate being lower than the population's death rate. This typically occurs when a population has over consumed an essential growth substrate or is subject to unfavorable growth conditions. 
```
``is a PCO:population growth``
``has quality PCO:population death rate``
``has quality PATO:declining population growth rate``
``BFO:occupies spatiotemporal region declining population growth phase``
``occurs in NCBITaxon:cellular organisms``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

**phases** 

### lagged population growth phase
```
A spatiotemporal region in which lagged population growth process occurs. 
```
`` is a BFO:spatiotemporal region``

### exponential population growth phase
```
A spatiotemporal region in which exponential population growth process occurs. 
```
`` is a BFO:spatiotemporal region``

### stationary population growth phase 
```
A spatiotemporal region in which stationary population growth process occurs. 
```
`` is a BFO:spatiotemporal region``

### declining population growth phase 
```
A spatiotemporal region in which declining population growth process occurs. 
```
`` is a BFO:spatiotemporal region``
``has synonym population death phase``
``has synonym population collapse phase``

**PATO:**

### lagged population growth rate
```
A growth quality of a process which describes the lagged growth rate of a population of organisms.
```
``is a PATO:growth quality of occurrent``

### exponential population growth rate
```
A growth quality of a process which describes the exponential growth rate of a population of organisms.
```
``is a PATO:growth quality of occurrent``

### stationary population growth rate
```
A growth quality of a process which describes the stationary growth rate of a population of organisms.
```
``is a PATO:growth quality of occurrent``

### declining population growth rate
```
A growth quality of a process which describes the declining growth rate of a population of organisms.
```
``is a PATO:growth quality of occurrent``


**ENVO:**

