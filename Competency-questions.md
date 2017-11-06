Competency questions:

# completed

### 1
> "Can we find the author of an ontology term and if so give me their contact information"

[see Lookup author of ontology term](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/thesis-pieces#lookup-author-of-ontology-term)

# working

### 2
> "Are there any processes involving sea ice which may have an effect on phytoplankton blooms?"

Could also be asked as: 
> "What processes are causally downstream of sea ice melting?"

answer using a query for the causally down stream axioms which should link

**sea ice melting** -> **marine water body stratification** -> **marine environment determined by a phytoplankton community bloom**

### 3
> "By what processes is a phytoplankton bloom connected to the 'ocean floor'?"

//could revise wording

Answer:

**phytoplankton bloom process** is ``'part of' some 'surface photoautotrophic biomass formation'`` This can then be linked to classes within **aggregation of aquatic detritus in a water body** hierarchy which inherit the axiom ``'causally downstream of or within' some ('surface photoautotrophic biomass formation' and 'located in' some 'water body')`` **marine snow formation process** subclass of **aggregation of aquatic detritus in a water body** ``'has output' some 'marine snow'`` then the **marine particle sinking process** ``'has input' some 'marine snow'`` and finally ``'has output' some (('organic material' or ('part of' some 'biogenous sediment')) and 'part of' some 'ocean floor')``

All of this is contained in the more easily searchable union class **marine benthic carbon export process** which ``'has related synonym' 'biological carbon pump'``


### 4
> "Can ontology users create their own complex union class post compositionally to achieve the same effect as precomposed classes such as **marine environment determined by a diatom community** and **marine environment determined by a diatom community bloom**?

Answer:

For **marine environment determined by a diatom community**, Instead of using the **environment determined by an ecological community** hierarchy to get **marine environment determined by a diatom community** as a subclass with the axioms: ``is a 'marine environment determined by a phytoplankton community'`` and ``'determined by' some 'diatom-dominated community'``. An ontology user could instead create the class post compositionally using the axioms: ``is a 'environmental system'`` and ``'determined by' some (('ecological community' and 'composed primarily of' some Bacillariophyta) and 'marine water body')``

For **marine environment determined by a diatom community bloom** ... same idea. 



### 5
> "What genes are involved in 'accumulation of toxins from algal bloom process'?"

// Similar to the [ontobee sparql tutorial](http://www.ontobee.org/sparql) example query #7


### 6
> "What processes are involved in the 'degradation of toxins from algal bloom process'?


### 7
> "What compounds play a role as algae metabolites?"

//Make use of the CHEBI class: [algal metabolite](http://purl.obolibrary.org/obo/CHEBI_84735)
//could have a link to this from soon to be PCO:alga for example ``'has part' some CHEBI'algal metabolite'``

### 8
> "Can PCO classes describing bloom dynamics be used to represent knowledge about where and when a phytoplankton bloom may have occurred within satellite chlorophyll data?"

Discussion with Pier about the Tilman satellite data it's a bit sparse but we can try to use the bloom semantics I created to represent parts of the data, demonstrating the value of the semantic work. Could maybe make a figure regarding this. 

# old/other ideas
> "What classes are associated with nitrate in a marine water body?"
I'm not sure about his yet perhaps I need to revise it. 

> What metabolic functions can be assigned with an environment such as a polar ice sheet?

> What data do we have that can access the the natural capital of sea ice?

> What ecosystem services can be performed by sea ice?

> What do changes in ecosystem services provided by sea ice imply for indigenous populations in the Arctic?

> What can be bioprospected for in the deep sea?

> What Polar ecosystem services may be affected by marine litter?
