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

## PCO

**ecological community** 

**microbial community**

### Cyanobacteria dominated microbial community
```
A microbial community which is composed primarily of bacteria of the phylum Cyanobacteria.
```
``is a 'microbial community'``
``'composed primarily of' some NCBITaxon:Cyanobacteria`` [Cyanobacteria](http://purl.obolibrary.org/obo/NCBITaxon_1117)
``'causal agent in' some ECOCORE:'photoautotrophy'`` [photoautotrophy](http://purl.obolibrary.org/obo/ECOCORE_00000013)
``'participates in' some ENVO:'photoautotrophic biomass formation'``
``'has part' some CHEBI:'chlorophyll'`` [chlorophyll](http://purl.obolibrary.org/obo/CHEBI_28966)
``'has related synonym' 'blue-green algae'`` 
[dbxref](https://en.wikipedia.org/wiki/Cyanobacteria)

### bacteroidetes dominated microbial community
```
A microbial community which is composed primarily of bacteria of the phylum Bacteroidetes.
```
``is a 'microbial community'``
``'composed primarily of' some NCBITaxon:Bacteroidetes`` [Bacteroidetes](http://purl.obolibrary.org/obo/NCBITaxon_976)
[dbxref](https://en.wikipedia.org/wiki/Bacteroidetes)

### flavobacteria dominated microbial community
```
A microbial community which is composed primarily of bacteroidetes of the class Flavobacteriia.
```
``is a 'bacteroidetes dominated microbial community'``
``'composed primarily of' some NCBITaxon:Flavobacteriia`` [Flavobacteriia](http://purl.obolibrary.org/obo/NCBITaxon_117743)
``'has exact synonym' 'flavobacteriia dominated microbial community'``
[dbxref](https://en.wikipedia.org/wiki/Flavobacteriia)

### proteobacteria dominated microbial community
```
A microbial community which is composed primarily of bacteria of the phylum proteobacteria.
```
``is a 'microbial community'``
``'composed primarily of' some NCBITaxon:Proteobacteria`` [Proteobacteria](http://purl.obolibrary.org/obo/NCBITaxon_1224)
[dbxref](https://en.wikipedia.org/wiki/Proteobacteria)

### gammaproteobacteria dominated microbial community
```
A microbial community which is composed primarily of proteobacteria of the class Gammaproteobacteria.
```
``is a 'proteobacteria dominated microbial community'``
``'composed primarily of' some NCBITaxon:Gammaproteobacteria`` [Gammaproteobacteria](http://purl.obolibrary.org/obo/NCBITaxon_1236)
[dbxref](https://en.wikipedia.org/wiki/Gammaproteobacteria)

### oceanospirillales dominated microbial community
```
A microbial community which is composed primarily of gammaproteobacteria of the order Oceanospirillales.
```
``is a 'gammaproteobacteria dominated microbial community'``
``'composed primarily of' some NCBITaxon:Oceanospirillales`` [Oceanospirillales](http://purl.obolibrary.org/obo/NCBITaxon_135619)
[dbxref](https://en.wikipedia.org/wiki/Oceanospirillales)

### alteromonas dominated microbial community
```
A microbial community which is composed primarily of gammaproteobacteria of the genus Alteromonas.
```
``is a 'gammaproteobacteria dominated microbial community'``
``'composed primarily of' some NCBITaxon:Alteromonas`` [Alteromonas](http://purl.obolibrary.org/obo/NCBITaxon_226)
[dbxref](https://en.wikipedia.org/wiki/Alteromonas)

### alphaproteobacteria dominated microbial community
```
A microbial community which is composed primarily of proteobacteria of the class Alphaproteobacteria.
```
``is a 'proteobacteria dominated microbial community'``
``'composed primarily of' some NCBITaxon:Alphaproteobacteria`` [Alphaproteobacteria](http://purl.obolibrary.org/obo/NCBITaxon_28211)
[dbxref](https://en.wikipedia.org/wiki/Alphaproteobacteria)

### pelagibacteraceae dominated microbial community
```
A microbial community which is composed primarily of Alphaproteobacteria of the family Pelagibacteraceae, which includes the SAR11 clade. 
```
``is a 'alphaproteobacteria dominated microbial community'``
``'composed primarily of' some NCBITaxon:Pelagibacteraceae`` [Pelagibacteraceae](http://purl.obolibrary.org/obo/NCBITaxon_1655514)
``'has narrow synonym' 'sar11 dominated community'``
[dbxref1](https://dx.doi.org/10.1128%2FAEM.70.7.4129-4135.2004), [dbxref2](https://en.wikipedia.org/wiki/Pelagibacterales)

**ecological community**

### algae
// previous label: ENVO:[alga](http://purl.obolibrary.org/obo/ENVO_02500019)
//to be ceded to PCO see [pato issue 58](https://github.com/PopulationAndCommunityOntology/pco/issues/58)
```
An ecological community which consists of any type of photosynthetic organism unicellular or multicellular, sessile or non-sessile, residing in a body of water, including but not limited to phytoplankton, plants, protists and or cyanobacteria.   
```
``is a 'ecological community'``
``'adjacent to' some ENVO:'water body'``
``'causal agent in' some ECOCORE:'photoautotrophy'`` [photoautotrophy](http://purl.obolibrary.org/obo/ECOCORE_00000013)
``'participates in' some ENVO:'photoautotrophic biomass formation'``
``'has part' some CHEBI:'chlorophyll'`` [chlorophyll](http://purl.obolibrary.org/obo/CHEBI_28966)
``'has part' some CHEBI:'algal metabolite'`` [algal metabolite](http://purl.obolibrary.org/obo/CHEBI_84735)
``'has exact synonym' 'alga'``
``'has exact synonym' 'algal community'``
[dbxref1](https://en.wikipedia.org/wiki/Algae), [dbxref2](doi: 10.3732/ajb.91.10.1481), [dbxref2](http://www.wordnik.com/words/alga), [dbxref3](https://en.wikipedia.org/wiki/Heterokont), [dbxref4](https://www.algae.info/Algaecomplete.aspx)

### microphytobenthos community
```
An ecological community which consists of unicellular eukaryotic algae and or cyanobacteria, associated with illuminated benthic substrates.
```
comment:
```
Microphytobenthos have a subtle brownish or greenish appearance. They are usually found as single cells but may also occur as filamentous or colonial forms.
```
``is a 'ecological community'``
``'has part' some (algae or 'Cyanobacteria dominated microbial community')``
``'causal agent in' some ECOCORE:'photoautotrophy'`` [photoautotrophy](http://purl.obolibrary.org/obo/ECOCORE_00000013)
``'participates in' some ENVO:'photoautotrophic biomass formation'``
``'has part' some CHEBI:'chlorophyll'`` [chlorophyll](http://purl.obolibrary.org/obo/CHEBI_28966)
``'adjacent to' some ENVO:('illuminated biosphere part' and 'marine sediment')``
``'has exact synonym' 'microphytobenthos'``
``'has related synonym' 'benthic microalgae'``
[dbxref1](https://link.springer.com/referenceworkentry/10.1007%2F978-94-017-8801-4_291), [dbxref2](https://link.springer.com/article/10.2307/1352224)

### plankton community
```
An ecological community which reside in a body of water and are unable to sustain directed movement to overcome displacement by physical forces such as currents.
```
``is a 'ecological community'``
``'adjacent to' some ENVO:'water body'``
``'has exact synonym' 'plankton'``
[dbxref](https://en.wikipedia.org/wiki/Plankton)

### syndiniales dominated community
```
An plankton community which is composed primarily of endosymbiotic alveolates of the order Syndiniales.
```
comment:
```
Syndiniales are found exclusively as endosymbionts of the tintinnid ciliates, crustaceans, fish, protozoa, algae, and other dinoflagellates. Many are thought to be parasites.
```
``is a 'plankton community'``
``'composed primarily of' some NCBITaxon:Syndiniales`` 
``'causal agent in' some ECOCORE:'symbiosis, encompassing mutualism through parasitism'``
//order [Syndiniales](http://purl.obolibrary.org/obo/NCBITaxon_88547)
[dbxref1](https://en.wikipedia.org/wiki/Syndiniales), [dbxref2](http://aem.asm.org/content/78/11/3958)

### dinoflagellate dominated community 
```
A plankton community which is composed primarily of dinoflagellates.
```
``is a 'plankton community'``
``'composed primarily of' some NCBITaxon:Alveolata`` 
``'causal agent in' some ECOCORE:heterotrophy or autotrophy``

editors note:
> NCBITaxon does not contain the Phylum: Dinoflagellata of which this class should be composed primarily of.

//unranked group [Alveolata](http://purl.obolibrary.org/obo/NCBITaxon_33630)
[dbxref1](https://en.wikipedia.org/wiki/Dinoflagellate), [dbxref2](https://www.algae.info/Algaecomplete.aspx)

### dinophyceae dominated community 
```
A plankton community which is composed primarily of dinoflagellates of the class Dinophyceae.
```
``is a 'dinoflagellate dominated community'``
``'composed primarily of' some NCBITaxon:Dinophyceae`` 
//class: [Dinophyceae](http://purl.obolibrary.org/obo/NCBITaxon_2864)
[dbxref1](https://en.wikipedia.org/wiki/Dinoflagellate), [dbxref2](https://en.wikipedia.org/wiki/Dinophyceae)

### phytoplankton community
```
A plankton community which consists of photosynthetic organisms. 
```
``is a 'plankton community'``
``'causal agent in' some ECOCORE:'photoautotrophy'`` [photoautotrophy](http://purl.obolibrary.org/obo/ECOCORE_00000013)
``'participates in' some ENVO:'photoautotrophic biomass formation'``
``'has part' some CHEBI:'chlorophyll'`` [chlorophyll](http://purl.obolibrary.org/obo/CHEBI_28966)
``'has exact synonym' 'phytoplankton'``
[dbxref1](https://en.wikipedia.org/wiki/Plankton), [dbxref2](https://en.wikipedia.org/wiki/Phytoplankton)

### diatom dominated community
```
A phytoplankton community which is composed primarily of organisms of the phyla Bacillariophyta (also known as Ochrophyta).
```
``is a 'phytoplankton community'``
``'composed primarily of' some NCBITaxon:Bacillariophyta`` 
``'has part' some CHEBI:'silicic acid'`` [silicic acid](https://www.ebi.ac.uk/chebi/searchId.do?chebiId=26675)
//phyla: [Bacillariophyta](http://purl.obolibrary.org/obo/NCBITaxon_2836)
[dbxref1](https://en.wikipedia.org/wiki/Diatom), [dbxref2](https://en.wikipedia.org/wiki/Silicic_acid)

### Phaeocystaceae dominated community
```
An phytoplankton community which is composed primarily of organisms of the family Phaeocystaceae.
```
``is a 'phytoplankton community'``
``'composed primarily of' some NCBITaxon:Phaeocystaceae`` 
//family: [Phaeocystaceae](http://purl.obolibrary.org/obo/NCBITaxon_418920)
[dbxref](https://en.wikipedia.org/wiki/Phaeocystis)

### zooplankton community
```
A plankton community which consists of heterotrophic organisms
```
``is a 'plankton community'``
``'has exact synonym' 'zooplankton'``
``'causal agent in' some ECOCORE:heterotrophy`` 


*************************************************************************************************************
**population processes** 

### population persistence process
```
A population process during which the reproductive rate of a population is of sufficient magnitude to approximately replace the same number of individuals lost from the population by emigration, death or predation. 
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'has exact synonym' 'population maintenance process'``

### carrying capacity saturation by a population
```
A process during which a population, having reached the carrying capacity of their environment, maintains a constant population size. 
```
> The population's growth rate is equal to the population's death rate.

``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'has related synonym' 'stationary phase'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### population establishment process
```
A process during which a population is introduced into a new environment, or is subject to different environmental conditions, and in which individuals of the population must undergo physiological or behavioral changes in order for the population to realize its net potential reproduction rate within their new environment.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'has part' some 'population persistence process'``
``'has related synonym' 'lag phase'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### population decline
```
A process during which the size of a population decreases as the population's growth rate is lower than the death, predation, or emigration rate.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### multiplicative population growth
//existing PCO term: [exponential population growth](http://purl.obolibrary.org/obo/PCO_0000013)
> A population growth process that leads to an exponential increase in the number of individuals in a population.

new definition:
```
A population growth process during which the size of a population increases at a rate which is of a factor multiplicative of the size of the population. 
```
``is a 'population growth'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'has related synonym' 'logarithmic population growth'``
``'has related synonym' 'exponential population growth'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### [logistic population growth](http://purl.obolibrary.org/obo/PCO_0000012)
//existing PCO class add axioms:
``'has quality' some ECOCORE:'carrying capacity'``
``'occurs in' some ENVO:'ecosystem'``
``'has participant' some 'population of organisms'``

**Transitions** 
//based on the fact that their exists in NCIT the [G1 to S Transition Process](http://purl.obolibrary.org/obo/NCIT_C25868), I figure I can model the transitions between population growth processes as additional processes, (which will later come in handy for a bloom initiation process). 

### population establishment to multiplicative population growth transition
```
A population process during which the rate of growth of a population, previously becoming established in a new environment, transitions from not changing to a rate which is of a factor multiplicative of the size of the population.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'causally downstream of or within' some 'population establishment process'``
``'causally upstream of or within' some 'multiplicative population growth'``
``'has related synonym' 'lagged to exponential population growth transition'``

### multiplicative population growth to carrying capacity saturation transition
```
A population process during which the growth rate of a population transitions from a rate which is of a factor multiplicative of the size of the population, to an fixed population growth rate, constrained by the carrying capacity of the environment.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'causally downstream of or within' some 'multiplicative population growth'``
``'causally upstream of or within' some 'carrying capacity saturation by a population'``
``'has related synonym' 'exponential to stationary population growth transition'``

### population bloom saturation
```
A population process during which a population undergoing a bloom achieve a maximum growth rate and or population size. 
```
``is a 'multiplicative population growth to carrying capacity saturation transition'``
``'causally downstream of or within' some 'population bloom'``

### carrying capacity saturation to population decline transition
```
A population process during which the growth rate of a population transitions from being constrained by the carrying capacity of their environment to a decreasing growth rate.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'causally downstream of or within' some 'carrying capacity saturation by a population'``
``'causally upstream of or within' some 'population decline'``
``'has related synonym' 'stationary to declining population growth transition'``

### population bloom collapse
```
A population process during which the rapid growth of a population undergoing a population bloom ceases, and the population size decreases due to death, predation, and transport or displacement.
```
``is a 'carrying capacity saturation to population decline transition'``
``'has part' some 'population decline'
``ends some 'population bloom'``
``'causally downstream of or within' some 'population bloom'``

### population bloom
```
A population process during which a population within an ecosystem undergo rapid growth, resulting in high abundances that occur only periodically and briefly in that ecosystem, relative to their concentrations through the majority of the planetary orbital period.
```
``is a PCO:'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
[dbxref1](https://en.wikipedia.org/wiki/Bloom), [dbxref2](https://doi.org/10.1007/s10750-012-1048-6)

### population bloom initiation
```
A population process during which the growth and reproduction rate of a population exceeds the rate of death, predation, and or transport, initiating a population bloom.
```
``is a 'population establishment to multiplicative population growth transition'``
``starts some 'population bloom'``
``'causally upstream of or within' some 'population bloom'``
*************************************************************************************************************

**community processes**

```
multi-organism process
  community process
```

collection of organisms (A material entity that consists of two or more organisms, viruses, or viroids.)

multi-species collection of organisms (A collection of organisms that consists of two or more organisms from at least two species.)

ecological community (A community of at least two different species, living in a particular area. Must have at least two populations of different species as members.)

### community process
//could instead be about an ecological community
```
A multi-organism process that has as primary participant a community. 
```
``is a 'multi-organism process'``


### population persistence process
```
A population process during which the reproductive rate of a population is of sufficient magnitude to approximately replace the same number of individuals lost from the population by emigration, death or predation. 
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'has exact synonym' 'population maintenance process'``

### carrying capacity saturation by a population
```
A process during which a population, having reached the carrying capacity of their environment, maintains a constant population size. 
```
> The population's growth rate is equal to the population's death rate.

``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'has related synonym' 'stationary phase'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### population establishment process
```
A process during which a population is introduced into a new environment, or is subject to different environmental conditions, and in which individuals of the population must undergo physiological or behavioral changes in order for the population to realize its net potential reproduction rate within their new environment.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'has part' some 'population persistence process'``
``'has related synonym' 'lag phase'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### population decline
```
A process during which the size of a population decreases as the population's growth rate is lower than the death, predation, or emigration rate.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### multiplicative population growth
//existing PCO term: [exponential population growth](http://purl.obolibrary.org/obo/PCO_0000013)
> A population growth process that leads to an exponential increase in the number of individuals in a population.

new definition:
```
A population growth process during which the size of a population increases at a rate which is of a factor multiplicative of the size of the population. 
```
``is a 'population growth'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'has related synonym' 'logarithmic population growth'``
``'has related synonym' 'exponential population growth'``

[dbxref1](https://en.wikipedia.org/wiki/Population_growth) [dbxref2](https://en.wikipedia.org/wiki/Bacterial_growth) [dbxref3](ISBN-13: 978-0691123448)

### [logistic population growth](http://purl.obolibrary.org/obo/PCO_0000012)
//existing PCO class add axioms:
``'has quality' some ECOCORE:'carrying capacity'``
``'occurs in' some ENVO:'ecosystem'``
``'has participant' some 'population of organisms'``

**Transitions** 
//based on the fact that their exists in NCIT the [G1 to S Transition Process](http://purl.obolibrary.org/obo/NCIT_C25868), I figure I can model the transitions between population growth processes as additional processes, (which will later come in handy for a bloom initiation process). 

### population establishment to multiplicative population growth transition
```
A population process during which the rate of growth of a population, previously becoming established in a new environment, transitions from not changing to a rate which is of a factor multiplicative of the size of the population.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'causally downstream of or within' some 'population establishment process'``
``'causally upstream of or within' some 'multiplicative population growth'``
``'has related synonym' 'lagged to exponential population growth transition'``

### multiplicative population growth to carrying capacity saturation transition
```
A population process during which the growth rate of a population transitions from a rate which is of a factor multiplicative of the size of the population, to an fixed population growth rate, constrained by the carrying capacity of the environment.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'causally downstream of or within' some 'multiplicative population growth'``
``'causally upstream of or within' some 'carrying capacity saturation by a population'``
``'has related synonym' 'exponential to stationary population growth transition'``

### population bloom saturation
```
A population process during which a population undergoing a bloom achieve a maximum growth rate and or population size. 
```
``is a 'multiplicative population growth to carrying capacity saturation transition'``
``'causally downstream of or within' some 'population bloom'``


### plankton bloom saturation 
```
A population process during which a plankton population undergoing a bloom achieve a maximum growth rate and or population size. 
```
Comment:
```
This could result from a plankton population reaching the carrying capacity of their environment or from a decrease in the carrying capacity due to a physical processes altering the environment such as an increasing of the mixed layer depth reducing light availability.
```
``is a 'population bloom saturation'``
``'causally downstream of or within' some 'plankton bloom process'``
[dbxref](https://serc.carleton.edu/eet/phytoplankton/primer.html)

### phytoplankton bloom saturation
```
A population process during which a phytoplankton population undergoing a bloom achieve a maximum growth rate and or population size. 
```
``is a 'plankton bloom saturation'``
``'causally downstream of or within' some 'phytoplankton bloom process'``

### algal bloom saturation 
```
A population process during which a algal population undergoing a bloom achieve a maximum growth rate and or population size. 
```
``is a 'phytoplankton bloom saturation'``
``'causally downstream of or within' some 'algal bloom process'``

### zooplankton bloom saturation 
```
A population process during which a zooplankton population undergoing a bloom achieve a maximum growth rate and or population size. 
```
``is a 'plankton bloom saturation'``
``'causally downstream of or within' some 'zooplankton bloom process'``

### carrying capacity saturation to population decline transition
```
A population process during which the growth rate of a population transitions from being constrained by the carrying capacity of their environment to a decreasing growth rate.
```
``is a 'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
``'causally downstream of or within' some 'carrying capacity saturation by a population'``
``'causally upstream of or within' some 'population decline'``
``'has related synonym' 'stationary to declining population growth transition'``

**bloom collapse**

### population bloom collapse
```
A population process during which the rapid growth of a population undergoing a population bloom ceases, and the population size decreases due to death, predation, and transport or displacement.
```
``is a 'carrying capacity saturation to population decline transition'``
``'has part' some 'population decline'
``ends some 'population bloom'``
``'causally downstream of or within' some 'population bloom'``

### plankton bloom collapse
```
A population process during which the rapid growth of a plankton population undergoing a bloom ceases, and cell densities begin to fall due to death, predation, and transport.
```
``is a 'population bloom collapse'``
``ends some 'plankton bloom process'``
``'causally downstream of or within' some 'plankton bloom process'``

### phytoplankton bloom collapse
```
A population process during which the rapid growth of a phytoplankton population undergoing a bloom ceases, and cell densities begin to fall due to death, predation, and transport.
```
``is a 'plankton bloom collapse'``
``ends some 'phytoplankton bloom process'``
``'causally downstream of or within' some 'phytoplankton bloom process'``

### [algal bloom collapse](http://purl.obolibrary.org/obo/ENVO_02500021)
Existing definition:
> A process during which the rapid growth of algal populations that result in an algal bloom ceases, and cell densities begin to fall due to death, predation, and transport.

```
A population process during which the rapid growth of an algae population undergoing a bloom ceases, and cell densities begin to fall due to death, predation, and transport.
```
``is a 'phytoplankton bloom collapse'``
``ends some 'algal bloom process'``
``'causally downstream of or within' some 'algal bloom process'``

### zooplankton bloom collapse
```
A population process during which the rapid growth of a zooplankton population undergoing a bloom ceases, and cell densities begin to fall due to death, predation, and transport.
```
``is a 'plankton bloom collapse'``
``ends some 'zooplankton bloom process'``
``'causally downstream of or within' some 'zooplankton bloom process'``



**bloom process classes**

### population bloom
```
A population process during which a population within an ecosystem undergo rapid growth, resulting in high abundances that occur only periodically and briefly in that ecosystem, relative to their concentrations through the majority of the planetary orbital period.
```
``is a PCO:'population process'``
``'occurs in' some ENVO:ecosystem'``
``'has participant' some 'population of organisms'``
[dbxref1](https://en.wikipedia.org/wiki/Bloom), [dbxref2](https://doi.org/10.1007/s10750-012-1048-6)

### jellyfish bloom
```
A population bloom process during which the populations in a community of jellyfish in a marine or freshwater ecosystem undergo rapid growth, resulting in high concentrations of jellyfish that occur only periodically and briefly in that ecosystem, relative to their concentrations through the majority of the planetary orbital period.
```
``is a 'population bloom'``
``'has participant' some NCBITaxon:'Scyphozoa'`` [Scyphozoa](http://purl.obolibrary.org/obo/NCBITaxon_6142)//could add this but it would require NCBITaxon to be further imported into PCO 
[dbxref](https://link.springer.com/article/10.1007/s10750-012-1048-6#CR57)


### plankton bloom process
```
A population bloom process during which the populations in a community of plankton in a marine or freshwater ecosystem undergo rapid growth, resulting in high concentrations of plankton that occur only periodically and briefly in that ecosystem, relative to their concentrations through the majority of the planetary orbital period.
```
``is a 'population bloom'``
``'has participant' some 'plankton bloom'``
``'occurs in' some ENVO:'water body'`` OR should it be ``'occurs in' some ENVO:'aquatic environment'``
``'has participant' some 'plankton community'`` 
[dbxref](https://en.wikipedia.org/wiki/Plankton)

### phytoplankton bloom process
```
A population growth process during which the populations in a community of phytoplankton in a marine or freshwater ecosystem undergo rapid growth, resulting in high concentrations of phytoplankton that occur only periodically and briefly in that ecosystem, relative to their concentrations through the majority of the planetary orbital period.
```
``is a 'plankton bloom process'``
``'has participant' some ENVO:'phytoplankton bloom'``
``'has participant' some 'phytoplankton community'`` 
[dbxref](https://en.wikipedia.org/wiki/Phytoplankton)

### [algal bloom process](http://purl.obolibrary.org/obo/ENVO_02500018)
//To cede to PCO
``is a 'phytoplankton bloom process'``
``'has participant' some ENVO:'algal bloom'``
``'has participant' some PCO:'algae'``
[dbxref](https://en.wikipedia.org/wiki/Algal_bloom)

### zooplankton bloom process
```
An population growth process during which the populations in a community of zooplankton in a marine or freshwater ecosystem undergo rapid growth, resulting in high concentrations of zooplankton that occur only periodically and briefly in that ecosystem, relative to their concentrations through the majority of the planetary orbital period.
```
``is a 'plankton bloom process'``
``'has participant' some ENVO:'zooplankton bloom'``
``'has participant' some 'zooplankton community'`` 


**bloom initiation**

### population bloom initiation
```
A population process during which the growth and reproduction rate of a population exceeds the rate of death, predation, and or transport, initiating a population bloom.
```
``is a 'population establishment to multiplicative population growth transition'``
``starts some 'population bloom'``
``'causally upstream of or within' some 'population bloom'``

### plankton bloom initiation
```
A population growth process during which the growth and reproduction rate of a plankton population exceeds the rate of death, predation, and or transport, initiating a plankton bloom.
```
``is a 'population bloom initiation'``
``starts some 'plankton bloom process'``
``'causally upstream of or within' some 'plankton bloom process'``

### phytoplankton bloom initiation
```
A population growth process during which the growth and reproduction rate of a phytoplankton population exceeds the rate of death, predation, and or transport, initiating a phytoplankton bloom.
```
``is a 'plankton bloom initiation'``
``starts some 'phytoplankton bloom process'``
``'causally upstream of or within' some 'phytoplankton bloom process'``

### algal bloom initiation
```
A population growth process during which the growth and reproduction rate of a algal population exceeds the rate of death, predation, and or transport, initiating a algal bloom.
```
``is a 'phytoplankton bloom initiation'``
``starts some 'algal bloom process'``
``'causally upstream of or within' some 'algal bloom process'``

### zooplankton bloom initiation
```
A population growth process during which the growth and reproduction rate of a zooplankton population exceeds the rate of death, predation, and or transport, initiating a zooplankton bloom.
```
``is a 'plankton bloom initiation'``
``starts some 'zooplankton bloom process'``
``'causally upstream of or within' some 'zooplankton bloom process'``

*************************************************************************************************************














**PATO:**
### exponential rate
### linear rate
// both as: ``is a PATO:growth quality of occurrent``
// there also exists the class PATO:[growth rate](http://purl.obolibrary.org/obo/PATO_0001492) which is to be obsoleted. 


**ECOCORE:**

### PCO:[carrying capacity](http://purl.obolibrary.org/obo/PCO_0000009)
//re-frame as quality of an ecosystem 
// make an issue on the PCO issue tracker, to transfer PCO:carrying capacity to ECOCORE. 

current PCO definition:
> The maximum number of individuals that can be supported in a population that is growing according to logistic growth.
new definition:
```
A quality inherent in an an ecosystem, in which a population residing within and depending upon such ecosystem, is restricted to a maximum sustainable population size.
```
[dbxref](https://en.wikipedia.org/wiki/Carrying_capacity)

### limiting factor
```
A material or non material entity essential for the growth of a population of organisms within an ecosystem, which when lacking in an environment, will limit the growth of a population, despite the presence of other essential material or non material entities required for growth. 
```
[dbxref](https://en.wikipedia.org/wiki/Limiting_factor)
// make and add to ECOCORE issue tracker. 

### limiting nutrient
```
A limiting factor which consists of a nutrient essential for the growth of a population of organisms within an ecosystem, which when lacking in an environment, will limit the growth of a population, despite the presence of other essential material or non material entities required for growth. 
```
// make and add to ECOCORE issue tracker. 
``'has part' some CHEBI:'[nutrient](http://purl.obolibrary.org/obo/CHEBI_33284)'`` 


### light limitation
```
A limiting factor which consists of light from solar electromagnetic radiation, essential for the growth of a population of organisms within an ecosystem, which when lacking in an environment, will limit the growth of a population, despite the presence of other essential material or non material entities required for growth. 
```

To be able to express light there is an issue [NTRs: radiation](https://github.com/EnvironmentOntology/envo/issues/255) which uses NPO's way of modeling it. According to Chris on the [npo issue 6](https://github.com/sobolevnrm/npo/issues/6) the NPO definition for radiation came from NCIT. Pier suggests I should fork ENVO and try to import the relevant classes (the electromagnetic radiation hierarchy) from [NPO](http://bioportal.bioontology.org/ontologies/NPO)

I could also try to deal with the PAR issue [New class: photosynthetically active radiation #364](https://github.com/EnvironmentOntology/envo/issues/364) while I'm at it. 



**ENVO:**

### swarm or school
//something to capture the idea of a large mass of organism plus other accompanying material a swarm, school  look at some papers on this topic I guess?

### marine swarm or school
//adjacent to a waterbody

### plankton bloom
```
A hydrographic feature which arises from a rapid increase or accumulation in the population of plankton followed by a population crash. 
```
``is a 'hydrographic feature'`` //Pier wants to depopulate hydrographic feature so I'll try to think of better super class
``'has quality' 'planktonic'`` //To make in PATO
``'has part' some PCO:'plankton community'`` 


### phytoplankton bloom
```
A plankton bloom which arises from a rapid increase or accumulation in the population of phytoplankton followed by a population crash. 
```
``is a 'plankton bloom'``
``'participates in' some ECOCORE:'photoautotrophy'``
``'has part' some CHEBI:chlorophyll a``
``'has part' some PCO:'phytoplankton community'`` 

### [algal bloom](http://purl.obolibrary.org/obo/ENVO_2000004)
//existing ENVO class, definition:
> A feature that arises from a rapid increase or accumulation in the population of algae (typically microscopic) in an aquatic system.

New definition:
```
A phytoplankton bloom which arises from a rapid increase or accumulation in the population of algae followed by a population crash.
```
``is a 'phytoplankton bloom'``
``'has part' some CHEBI:chlorophyll``
``'has part' some PCO:'algae'`` 

### zooplankton bloom
```
A plankton bloom which arises from a rapid increase or accumulation in the population of zooplankton, followed by a population crash. 
```
axioms:
``is a 'plankton bloom'``
``'participates in' some ECOCORE:heterotrophy``
``'has part' some PCO:'zooplankton community'`` 




### [algal bloom process phase](http://purl.obolibrary.org/obo/ENVO_02500022)
// move to be perhaps subclass of 'stationary population growth phase' or 'phytoplankton bloom process' I'm not sure yet


// To do next: create terms for processes like **remineralisation of organic matter**, **nutrient depletion**, **water stagnation** etc.  


// PCO:phytoplankton org which can't swim against currents in waterbody and photosynthesize. 
//general population or community

//pco phytoplankton community; assemblage of >1 species which are phytoplankton. 

currents etc prioritize in terms of key phenomena. 

data: ice cover and chlorophyll 

make links to the phenomena surrounding this. 