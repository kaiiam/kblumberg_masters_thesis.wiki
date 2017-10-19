A project to represent the knowledge about plankton ecology bloom processes etc, to be paired with AWI chlorophyll A satellite data compiled by Dr. Tillman, which Pier will analyze. 

# Index
[background](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/plankton-ecology#background)

[Ontology](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/plankton-ecology#ontology)

# background

[Diatom Phenology in the Southern Ocean: Mean Patterns, Trends and the Role of Climate Oscillations](https://pdfs.semanticscholar.org/b32c/41cfaa75f498a6dfed77d9589ae4d7003234.pdf) Associated with  Tillman satellite chlorophyll data and the plankton bloom ontology classes. 

Instructions from pier [here](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log#280917)

[Eduard Bauerfeind](https://www.researchgate.net/profile/Eduard_Bauerfeind) is a good source of publications on the subject. 

Add sea ice controlled bloom as a subclass of algal bloom [Janout et al 2016](http://epic.awi.de/42466/1/Janout_et_al-2016-Geophysical_Research_Letters.pdf) paper for reference Include zooplankton bloom as causally downstream of a phytoplankton bloom also make a note to add ice associated communities Add sea ice primary production Needs coordination with ECOCORE. So I need to make terms for zooplankton and phytoplankton blooms, link to ECOCORE, link to chlorophyll A data. 

The Janout et al 2016 paper is on sea ice retreat so hopefully ideas and terms from this can be connected to sea ice, and phytoplankton. 

From [this paper](https://academic.oup.com/plankt/article/22/1/91/1549635/The-relationship-between-phytoplankton-biovolume) Chlorophyll a is common to all photosynthetic organisms. Furthermore, it is the most abundant photosynthetic pigment and it is relatively easy and rapid to quantify.

[Influence of the physical environment on polar phytoplankton blooms: A case study in the Fram St](http://www.sciencedirect.com/science/article/pii/S0924796313002649) publication from Mariana Soppa about phytoplankton time series and phenology sent by Tilman. 

I will read chapter 3 of the modeling book to get some incites into how modelers deal with population and community growth and death dynamics, and I would like to generalize this to encoding some basic ecological population dynamics concepts into PCO. Perhaps I could make the population community growth events like plankton bloom have a more general superclass along the lines of a population bloom in PCO. Which may also fit in with concepts about overfishing and population collapse to get at the idea of fish stock collapse and restoration. 

# Ontology 
Ontologizing population blooms. Background ideas described [here](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log#051017) Describing lag phase, log phase/exponential phase, stationary phase, death phase, using the terms from the logistic growth equation in the definition.

**PCO:**

### supercritical population process
```
A population process during which a population's growth rate is beneath the carrying capacity supported by their environment.
```
``is a 'population process'``
``'occurs in' some CARO:'organism or virus or viroid'``

[dbxref](https://doi.org/10.1007/s00285-015-0903-2)

### population persistence process
```
A population process during which the reproductive rate of a population is of sufficient magnitude to approximately replace the same number of individuals lost from the population by emigration, death or predation. 
```
``is a 'supercritical population process'``
``'has exact synonym' 'population maintenance process'``

### carrying capacity saturation by a population
```
A population process during which a population of organisms, which have reached the carrying capacity of their environment, maintain a constant population size. 
```
> The population's growth rate is equal to the population's death rate

``is a 'supercritical population process'``
``'occurs in' some CARO:'organism or virus or viroid'``
``'has participant' some ENVO:'environmental system'``
``'has broad synonym' 'stationary phase'``
``'has broad synonym' 'stationary population growth'``

``has quality PCO:population growth rate``
``has quality PCO:population death rate``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### population establishment process
```
A process during which a population of organisms are introduced into a new environment, or are subject to different environmental conditions, and in which individuals of the population must undergo physiological transformations to be able to reproduce within their environment.
```
``is a 'supercritical population process'``
``'occurs in' some CARO:'organism or virus or viroid'``
``'has part' some 'population persistence process'``
``'has participant' some ENVO:'environmental system'``
``'has broad synonym' 'lag phase'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### population decline 
```
A process during which the size of a population decreases as the population's growth rate is lower than the death, predation, or emigration rate, typically experienced if a population has previously surpassed the carrying capacity for their environment.  
```
``is a 'supercritical population process'``
``'occurs in' some CARO:'organism or virus or viroid'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)


### subcritical population process
//should it be subcritical population growth process
//or would this be assuming that they have to be increasing to be growing. 
```
A population process during which a population's growth rate is above the carrying capacity supported by their environment.
```
``is a 'population process'``
``'occurs in' some CARO:'organism or virus or viroid'``
[dbxref](https://doi.org/10.1007/s00285-015-0903-2)

### multiplicative population growth
//existing PCO term: [exponential population growth](http://purl.obolibrary.org/obo/PCO_0000013)
> A population growth process that leads to an exponential increase in the number of individuals in a population.

new definition:
```
A population process during which a population of organisms grows at the rate of a factor multiplicative of the size of the population. 
```
``is a 'subcritical population process'``
``'has broad synonym' 'logarithmic population growth'``
``'has broad synonym' 'exponential population growth'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### [logistic population growth](http://purl.obolibrary.org/obo/PCO_0000012)
``has quality PCO:carrying capacity`` // or ECOCORE: carrying capacity
``'occurs in' some CARO'organism or virus or viroid'``




**Transitions** 

//based on the fact that their exists in NCIT the [G1 to S Transition Process](http://purl.obolibrary.org/obo/NCIT_C25868), I figure I can model the transitions between population growth processes as additional processes, (which will later come in handy for a bloom initiation process). 

### lagged to exponential population growth transition
```
A population growth process during which the size of a population transitions from not changing to increasing exponentially. This generally occurs as a population previously undergoing lagged growth has sufficiently adapted to their environmental conditions and begins to undergo exponential growth, increasing the rate of population increase above zero.   
```
``causally downstream of or within a lagged population growth``
``causally upstream of or within an exponential population growth``

### exponential to stationary population growth transition
```
A population growth process during which the size of a population transitions from increasing exponentially to a not changing (neither increasing nor decreasing). This generally occurs when a population size is nearing the maximum size dictated by the carrying capacity of its environment, subsequently slowing the rate of population increase to zero.  
```
``causally downstream of or within an exponential population growth``
``causally upstream of or within a stationary population growth``

### stationary to declining population growth transition
```
A population growth process during which the size of a population transitions from not changing to decreasing. This generally occurs when a population is nearing over consumption of an essential growth substrate or is being subject to increasingly unfavorable growth conditions, decreasing the rate of population increase to below zero.
```
``causally downstream of or within a stationary population growth``
``causally upstream of or within a declining population growth``


**PATO:**
//I think I need to get rid of these population growth rate classes, replacing them with simpler PATO qualities, like **exponential rate** **linear rate**. 

### lagged population growth rate
```
A quality of a single process inhering in a population of organisms by virtue of the populations's non changing rate of growth. Generally due to the population undergoing adaptation to environmental conditions such that they may begin to grow.
```
``is a PATO:growth quality of occurrent``

### exponential population growth rate
```
A quality of a single process inhering in a population of organisms by virtue of the populations's exponential rate of growth.
```
``is a PATO:growth quality of occurrent``

### stationary population growth rate
```
A quality of a single process inhering in a population of organisms by virtue of the populations's non changing rate of growth. Generally due to the population having reached the carrying capacity of a given environment. 
```
``is a PATO:growth quality of occurrent``

### declining population growth rate
```
A quality of a single process inhering in a population of organisms by virtue of the populations's decreasing rate of growth. Generally due to the population's growth rate being lower than the population's death rate.
```
``is a PATO:growth quality of occurrent``

**ECOCORE:**

### PCO:[carrying capacity](http://purl.obolibrary.org/obo/PCO_0000009)
//re-frame as quality of an ecosystem 
// make an issue on the PCO issue tracker, to transfer PCO:carrying capacity to ECOCORE. 

### limiting nutrient
// make and add to ECOCORE issue tracker. 

**ENVO:**

### plankton bloom
```
A hydrographic feature which arises from a rapid increase or accumulation in the population of plankton followed by a population crash. 
```
``is a hydrographic feature``
``has quality planktonic``
``has part PCO:plankton community`` //To create
``has part ENVO:plankton`` //To create

### phytoplankton bloom
```
A plankton bloom which arises from a rapid increase or accumulation in the population of phytoplankton followed by a population crash. 
```
``is a plankton bloom``
``participates in some ECOCORE:photoautotrophy``
``has part CHEBI:chlorophyll a``
``has part PCO:phytoplankton community`` //To create
``has part ENVO:phytoplankton`` //To create


//NOTE:  also we can probably move **algal bloom** to be a subclass of **phytoplankton bloom**

### zooplankton bloom
```
A plankton bloom which arises from a rapid increase or accumulation in the population of zooplankton, followed by a population crash. 
```
axioms:
``is a plankton bloom``
``participates in some ECOCORE:heterotrophy``
``has part PCO:zooplankton community`` //To create
``has part ENVO:zooplankton`` //To create


### plankton bloom process
```
A population growth process during which the populations in a community of plankton in a marine or freshwater ecosystem undergo rapid growth, resulting in high concentrations of plankton that occur only periodically and briefly in that ecosystem, relative to their concentrations through the majority of the planetary orbital period.
```
``is a PCO:exponential population growth``
``has participant plankton bloom``
``occurs in some aquatic environment``
``has participant some PCO:plankton community`` //To create
``has participant some ENVO:plankton`` //To create

### phytoplankton bloom process
```
A population growth process during which the populations in a community of phytoplankton in a marine or freshwater ecosystem undergo rapid growth, resulting in high concentrations of phytoplankton that occur only periodically and briefly in that ecosystem, relative to their concentrations through the majority of the planetary orbital period.
```
``is a PCO:plankton bloom process``
``has participant phytoplankton bloom``
``occurs in some aquatic environment``
``has participant some PCO:phytoplankton community`` //To create
``has participant some ENVO:phytoplankton`` //To create


//NOTE:  also we can probably move **algal bloom process** to be a subclass of **phytoplankton bloom process**

### zooplankton bloom process
```
An population growth process during which the populations in a community of zooplankton in a marine or freshwater ecosystem undergo rapid growth, resulting in high concentrations of zooplankton that occur only periodically and briefly in that ecosystem, relative to their concentrations through the majority of the planetary orbital period.
```
``is a PCO:plankton bloom process``
``has participant zooplankton bloom``
``occurs in some aquatic environment``
``has participant some PCO:zooplankton community`` //To create
``has participant some ENVO:zooplankton`` //To create


### plankton bloom initiation
```
A population growth process during which the growth and reproduction rate of a plankton population exceeds the rate of death, predation, and or transport, initiating a plankton bloom.
```
``is a PCO:lagged to exponential population growth transition``
``starts a plankton bloom process``
``causally upstream of or within a plankton bloom process``

### plankton bloom collapse
```
A population growth process during which the rapid growth of a plankton population that result in an plankton bloom ceases, and cell densities begin to fall due to death, predation, and transport.
```
``is a PCO:stationary to declining population growth transition``
``ends a plankton bloom process``
``causally downstream of or within a plankton bloom process``

### plankton bloom saturation process
```
A population growth process during which the size of a plankton population transitions from increasing exponentially to a non changing (neither increasing nor decreasing) population size. This occurs when a plankton population is nearing the maximum size dictated by the carrying capacity of its environment due to decreasing nutrient concentrations. Physical processes such as an increasing mixed layer depth reducing light availability could also affect a plankton population's environment, decreasing the carrying capacity. 
```
``is a PCO:exponential to stationary population growth transition``
``causally downstream of or within a plankton bloom process``

[xref](https://serc.carleton.edu/eet/phytoplankton/primer.html)

## algae 

### [algal bloom process](http://purl.obolibrary.org/obo/ENVO_02500018)
// move to be subclass of phytoplankton bloom process

### [algal bloom collapse](http://purl.obolibrary.org/obo/ENVO_02500021)
// move to be subclass of plankton bloom collapse

### [algal bloom process phase](http://purl.obolibrary.org/obo/ENVO_02500022)
// move to be perhaps subclass of 'stationary population growth phase' or 'phytoplankton bloom process' I'm not sure yet


### [alga](http://purl.obolibrary.org/obo/ENVO_02500019) 

// class should be moved to PCO and given a definition see [pato issue 58](https://github.com/PopulationAndCommunityOntology/pco/issues/58)

// To do next: create terms for processes like **remineralisation of organic matter**, **nutrient depletion**, **water stagnation** etc.  
// create ENVO: **plankton**, **phytoplankton**, **zooplankton**

// create PCO: **plankton community**, **phytoplankton community**, **zooplankton community**

// PCO:phytoplankton org which can't swim against currents in waterbody and photosynthesize. 
//general population or community

//pco phytoplankton community; assemblage of >1 species which are phytoplankton. 

currents etc prioritize in terms of key phenomena. 

data: ice cover and chlorophyll 

make links to the phenomena surrounding this. 