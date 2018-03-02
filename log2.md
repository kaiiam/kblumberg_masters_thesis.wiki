# Table of contents 
**week 14:**
[08.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#080118),
[09.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#090118),
[10.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#100118),
[11.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#110118),
[12.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#120118),

**week 15:**
[15.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#150118),
[16.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#160118),
[17.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#170118),
[18.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#180118),
[19.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#190118),
[21.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#210118),

**week 16:**
[22.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#220118),
[23.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#230118),
[24.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#240118),
[25.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#250118),
[26.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#260118),

**week 17:**
[29.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#290118),
[30.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#300118),
[31.01.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#310118),
[01.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#010218),
[02.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#020218),

**week 18:**
[05.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#050218),
[06.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#060218),
[07.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#070218),
[08.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#080218),
[09.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#090218),
[10.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#100218),
[11.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#110218),

**week 19:**
[12.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#120218),
[13.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#130218),
[14.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#140218),
[15.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#150218),
[17.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#170218),

**week 20:**
[22.02.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#220218),

**week 22:**
[02.03.18](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#020318),



# 08.01.18

Email from Beth Huffer

> The Metadata Enhancement Task Force, a sub-committee of the Research Data Alliance Data Discovery Paradigms Interest Group, is investigating methods for auto-generating structured metadata. Enhancing the metadata records associated with research data improves search and supports automation services such as data processing workflows. Reply to beth@lingualogica.net

I'm not quite ready to participate however, if once my thesis is completed it could serve as an example idea of a way in which to annotate data/metadata

There is an interesting session at the esip winter meeting about [Realizing the socioeconomic Value of Data](https://2018esipwintermeeting.sched.com/event/D6oC) it is the the COR Community ontology resource development workshop, (ask pier if he's going). This links to the [2015 - 2020 ESIP Strategic Plan](http://wiki.esipfed.org/index.php/2015-2020_Strategic_Plan) which I could use in my introduction. 

Tasks:

Datasore: Get back into annotation/querying the remaining data columns in the datastore. for the ``Snow Height Mean`` I may need to spend a bit more time make a separate script to test querying this. 

Thesis: I've installed pandoc so that I can write the thesis in markdown and easily convert it to docs and pdf. Now I need to figure out how to manage citations and add images in markdown. 

The documentation for [pandoc](http://pandoc.org/). In the demos example 24 there are the example Markdown citations:

```
pandoc -s --bibliography biblio.bib --filter pandoc-citeproc CITATIONS -o example24a.html
```
and the [Citation rendering section of the user guide](http://pandoc.org/MANUAL.html#citation-rendering)

good video on using [pandoc for citations](https://www.youtube.com/watch?v=nO4T8JDNYG0)

Notes from this:
``pdfinfo some_file.pdf`` gets doi (most of the time).

crossref.org has a bibtex exporter

he has a simple bash script to take a doi send it to the crossref api and get back the .bib info. I'll get that script.

Otherwise if no doi, use bibutils (bibliography conversion utilities) 
``cower -s bibutils`` 

can convert pubmedXML to bibtex file. he also wrote a pubmed to bibtex function

in markdown use:
```
% title
% author

# into

## sub1

## sub2

# body

# ref
```

The csl lets you use different citation styles. for example:

```
pandoc revelation.md --smart --standalone \
--bibliography /Users/chris/Dropbox/writing/library.bib \
--csl=/Users/chris/Dropbox/writing/chicago.csl -o revelation.docx
```

You get the csl from the zotero styles. [try this link to it](http://citationstylist.org/2011/10/19/abbreviations-for-zotero-test-release).)

If I do all the citations in .bib I don't need pandoc-citeproc

the doi2bib function, he made and added to his .bashrc:
```
doi2bib ()
{
	echo >> bib.bib;
	curl -s "http://api.crossref.org/works/$1/transform/application/x-bibtex" >> bib.bib;
	echo >> bib.bib;
}
```

Seems to work returning from ``doi2bib 10.5751/ES-03180-140232`` I get:

```
@article{Rockstr_m_2009,
	doi = {10.5751/es-03180-140232},
	url = {https://doi.org/10.5751%2Fes-03180-140232},
	year = 2009,
	publisher = {Resilience Alliance, Inc.},
	volume = {14},
	number = {2},
	author = {Johan Rockström and Will Steffen and Kevin Noone and {\AA}sa Persson and F. Stuart III Chapin and Eric Lambin and Timothy M. Lenton and Marten Scheffer and Carl Folke and Hans Joachim Schellnhuber and Björn Nykvist and Cynthia A. de Wit and Terry Hughes and Sander van der Leeuw and Henning Rodhe and Sverker Sörlin and Peter K. Snyder and Robert Costanza and Uno Svedin and Malin Falkenmark and Louise Karlberg and Robert W. Corell and Victoria J. Fabry and James Hansen and Brian Walker and Diana Liverman and Katherine Richardson and Paul Crutzen and Jonathan Foley},
	title = {Planetary Boundaries:  Exploring the Safe Operating Space for Humanity},
	journal = {Ecology and Society}
}
```

For cases where we don't have a DOI. 

can use the [bibutils tools](http://bibutils.refbase.org/) which can convert from a variety of formats to .bib. I could for example put an citation (a random pdf or website) into zotero, then use it to ``Export item`` to biblaTex or MODS or whatever, then use bibutils to get into to .bib format. Installed this added it to my .bashrc

His function for pubmed to bib: 
```
pmid2bib ()
{
	curl -s "https://www.ncbi.nlm.nih.gov/pubmed/$1?report=xml&format=raw" | sed -e 's/&gt;/>/g' -e 's/&lt;/</g' | med2xml | xml2bib -nb -b >> bib.bib
}
```

his version uses the -nb removes blank marking character, which the linux version doesn't seem to have so I'll remove it. 

```
pmid2bib ()
{
	curl -s "https://www.ncbi.nlm.nih.gov/pubmed/$1?report=xml&format=raw" | sed -e 's/&gt;/>/g' -e 's/&lt;/</g' | med2xml | xml2bib -b >> bib.bib
}
```
works run example: ``pmid2bib 29299290`` results in:
```
@Article{Ben-Ami2017,
author={Ben-Ami, Frida},
title={The virulence-transmission relationship in an obligate killer holds under diverse epidemiological and ecological conditions, but where is the tradeoff?},
journal={Ecol Evol},
year={2017},
month={Dec},
day={17},
volume={7},
number={24},
pages={11157--11166},
abstract={Parasite virulence is a leading theme in evolutionary biology. Modeling the course of virulence evolution holds the promise of providing practical insights into the management of infectious diseases and the implementation of vaccination strategies. A key element of virulence modeling is a tradeoff between parasite transmission rate and host lifespan. This assumption is crucial for predicting the level of optimal virulence. Here, I test this assumption using the water flea Daphnia magna and its castrating and obligate-killing bacterium Pasteuria ramosa. I found that the virulence-transmission relationship holds under diverse epidemiological and ecological conditions. In particular, parasite genotype, absolute and relative parasite dose, and within-host competition in multiple infections did not significantly affect the observed trend. Interestingly, the relationship between virulence and parasite transmission in this system is best explained by a model that includes a cubic term. Under this relationship, parasite transmission initially peaks and saturates at an intermediate level of virulence, but then it further increases as virulence decreases, surpassing the previous peak. My findings also highlight the problem of using parasite-induced host mortality as a \&quot;one-size-fits-all\&quot; measure of virulence for horizontally transmitted parasites, without considering the onset and duration of parasite transmission as well as other equally virulent effects of parasites (e.g., host castration). Therefore, mathematical models may be required to predict whether these particular characteristics of horizontally transmitted parasites can direct virulence evolution into directions not envisaged by existing models.},
issn={2045-7758},
doi={10.1002/ece3.3532}
}
```

The A in ``Article`` is upper case in stead of lower, which resulted from the doi2bib script, we'll see if that's a problem. 

Now I'll make an example.md file with this bib.bib file with 2 citations and try compiling it. done in ``/kblumberg_masters_thesis/working/pandoc-test/example_md``

I'll use atom to edit the .md file as it can serves as both a text editor and work processor. It can do spell check and auto complete. 

got it to compile with the bibliography: ```pandoc -s example.md -o example.pdf --bibliography bib.bib```

[really useful post](http://tech.lauritz.me/easy-latex-with-markdown-pandoc/) about a simple way of including just load a single or few LaTeX packages, they say just add:the includes at the beginning of the document using YAML front matter.

```
---
header-includes:
  - \usepackage{cleveref}
---
``` 
[This post](http://kesdev.com/you-got-latex-in-my-markdown/) also had something similar but more complex using a latex template available from: [jgm/pandoc-templates](https://github.com/jgm/pandoc-templates/blob/master/default.latex)

I got the line ``\usepackage[labelfont=bf]{caption}``

[from here](https://tex.stackexchange.com/questions/32459/figure-how-to-have-figure-1-5-in-bold#32463) [documentation page for it](http://www.ctex.org/documents/packages/float/caption.pdf)

To atom I'm adding the [autocomplete-bibtex package](https://atom.io/packages/autocomplete-bibtex)

I'm also installing the [academic package](https://atom.io/packages/academic) hopefully that's useful. This gives automated work wraping adding a dash in a seemingly coherent place. I also installed the [markdown-preview-enhanced package](https://atom.io/packages/markdown-preview-enhanced)

For citation style I'll go with my all time favorite: International Journal of Systematic and Evolutionary Microbiology. Styles available from the [Zotero style repository](https://www.zotero.org/styles)

got the cls added: call the whole thing with:
```
pandoc -s example.md -o example.pdf --bibliography bib.bib --csl=international-journal-of-systematic-and-evolutionary-microbiology.csl
```
Now I'll make this a make file so it's easier to call. Take an input file type and output file type, example call: ```./make.sh md pdf```

Master's thesis document and associated files in directory: ```/kblumberg_masters_thesis/thesis```

# 09.01.18
Worked on writing my thesis and an email to Prof. Dr. Anya Waite. 

# 10.01.18

Checking out [Anya Waite's page](https://www.awi.de/en/about-us/organisation/staff/anya-waite.html) she is the section head of the [Polar Biological Oceanography](https://www.awi.de/en/science/biosciences/polar-biological-oceanography.html) section. 

Of the groups within the section I've used the [ice_algal_chlorophyll](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#ice_algal_chlorophyll) data from the [iceflux group](https://www.awi.de/en/science/junior-groups/iceflux.html), the [biogenic_particle_flux](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/datastore#biogenic_particle_flux) from the [Arctic phytoplankton and particle flux under climate change](https://www.awi.de/en/science/biosciences/polar-biological-oceanography/main-research-focus/phytoplankton-ecology-particle-flux-in-the-arctic-ocean.html) section

and Nöthig, Eva-Maria's [chlorophyll_a](https://doi.pangaea.de/10.1594/PANGAEA.855799) 

Completed the first draft of my email to Anya Waite and send it to Pier. 


# 11.01.18

Investigating being a [wikipedia editor](https://www.wikihow.com/Become-a-Wikipedia-Editor), my goal would be to change the types of relevant classes such as for example glacier which you access via dbpedia like this: http://dbpedia.org/page/glacier. 

[get dbpedia editor rights](https://stackoverflow.com/questions/14456507/how-to-get-permission-to-edit-the-ontology#14466753) [instructions](http://mappings.dbpedia.org/index.php/Main_Page) and [how to edit the dbpedia ontology](http://mappings.dbpedia.org/index.php/How_to_edit_the_DBpedia_Ontology)

The dbpedia ontology has a [github issue tracker page](https://github.com/dbpedia/ontology-tracker/issues) for people to suggest changes. 

I submitted an issue to to dpbedia tracker [here](https://github.com/dbpedia/ontology-tracker/issues/27) about allowing me to align with ENVO glacial terms. 

I am now also a wikipedia editor see my [sandbox here](https://en.wikipedia.org/wiki/User:Kaiiam/sandbox). 

really useful tool [Table Generator](http://www.tablesgenerator.com/markdown_tables) use it to paste in from excel/libreoffice and it auto generates a markdown table for us. 

Used it to generate the table for the **What compounds play a role as algae metabolites?** question in my thesis. 

change X to ontology_class or similar. 

Small notes strip the ^^<http://www.w3.org/2001/XMLSchema#string> from the labels so it is cleaner in the table. Either find a way to fix or make a note that the select distinct sometimes gives duplicate answers for a class which can have multiple labels. for example ``http://purl.obolibrary.org/obo/CHEBI_15756`` has labels: ``hexadecanoic acid`` and ``Hexadecanoic acid``

really useful seeming post on [Pandoc: Markdown to PDF, without cutting off code block lines that are too long](https://tex.stackexchange.com/questions/179926/pandoc-markdown-to-pdf-without-cutting-off-code-block-lines-that-are-too-long#179956) used this to add ``--listings -H listings-setup.tex`` to my make file, I may want to re-examine this because the code number lines make copy/pasting the code difficult. 

trying the css file from here [buttondown.css](https://gist.github.com/ryangray/1882525#file-buttondown-css)


# 12.01.18

Found a way to use latex tables in md. Take the output of the http://www.tablesgenerator.com/latex_tables put that in a markdown then use pandoc to convert that to a tex, then put that code for the longtable into the master  md file. This allows for tex tables in the md which get put in the correct postion. 

[This page](https://tex.stackexchange.com/questions/258098/how-do-i-change-the-style-of-a-longtable-caption) almost worked to make the Table x.x bold bud no cigar 

try this to have an seperate title page. https://superuser.com/questions/601654/generate-document-with-table-of-contents-containing-page-numbers-using-markdown

# 15.01.18

Find example for anya email. To finish this section here: 

> I will formulate a synthesis case study showing how knowledge guided data handling and analysis can reveal new insights.

> For example...  ADD BETTER EXAMPLE like the knowledge layer would link local data sets a b c with external data sets d e , and perform show their relevance to questions about process p . I would then use the layer to prototype a system that  dynamically merges and analyses these data when new data are introduced.

Step one find an interesting example process, relevant to her interests and preferably along the line of what I did in my [plankton ecology](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/plankton-ecology) ontology term development work. She's an author on the [Sea-ice retreat controls timing of summer plankton blooms in the Eastern Arctic Ocean](http://epic.awi.de/42466/) paper about retreating sea ice and plankton blooms, themes I was trying to get at in my ontology work. 

Processes: 
 * water body stratification
 * vertical water mass mixing in a water body
 * sea ice melting
 * plankton blooms

For example semantic representation of the causal linkages between sea ice melting, increasing stratification and decreasing vertical mixing could be used to mobilize and integrate relevant data to better understand ice-melt associated phytoplankton blooms. The knowledge layer could be programmed to link AWI autonomous buoy sea ice thickness and physical oceanography temperature and salinity data, with external NASA earth observatory and National Snow and Ice Data Center satellite chlorophyll and sea ice cover data. Semantically linked into a machine readable knowledge graph, in-depth questions concerning the interplay between sea ice melting and phytoplankton bloom processes could be asked of these data. Additionally, this semantic layer could be used to prototype a system which dynamically merges and analyses these data, integrating new data as it is published. 

# 16.01.18

Emailed eddie about genomic data. Back to [this link](https://superuser.com/questions/601654/generate-document-with-table-of-contents-containing-page-numbers-using-markdown) about using multiple md inputs to generate a file in pandoc. 

have the yaml meta data in a separate file to make it cleaner. simply add ``metadata.yaml`` to the make scipt.

Now try to get the title page break. [try this post](https://stackoverflow.com/questions/25591517/pandoc-inserting-pages-before-generated-table-of-contents#39853290). Instead what I need to do is understand how to Pandoc Templates and setting variables work. 

Another great resrouce for [writing academic papers in markdown](https://sylvaindeville.net/2015/07/17/writing-academic-papers-in-plain-text-with-markdown-and-jupyter-notebook/)

ok figured it out. Based on [this post](https://tex.stackexchange.com/questions/139139/adding-headers-and-footers-using-pandoc) about adding headers and footers, I figured out what I've been trying to do all along is edit the latex template. 

done in folder ``/kblumberg_masters_thesis/working/pandoc-test/header_footer_test``

run with 
```
pandoc -s -N --template=template.latex doc.md -o doc.pdf --toc
```
I simply changed the place of the abstract code block
```
%-----------------------------------
% Adding the abstract

$if(abstract)$
\begin{abstract}
$abstract$
\end{abstract}
$endif$
```
putting it before the ``$if(toc)$``

To be able to format to match the Marmic Specs, I can just modify the template and probably make use of the ``$for(include-before)$`` to be able to print the extra text for the institution name etc. Unfortunately this doesn't show up in the word docx, however it may suffice not to have this in the docx for reviewing. Either I can add it manually each time or just leave it out for reviewing.  

use ``pandoc -D latex`` to generate the latex template code, save as file add with ``--template=template.latex``

# 17.01.18

Send the mail to Anya. Figure out how to edit the latex template for pandoc. [Jose's thesis](https://www.mpi-bremen.de/Binaries/Binary3056/Josephine-Rapp-MSc-Thesis.pdf) to serve as an example. 

## Gene ontology and genomic data:

Eddie's data isn't ready, he suggested asking Jose about functional and otu data which he thinks she may have.

I checked out her papers: 

reading the [Functional genomics](https://en.wikipedia.org/wiki/Functional_genomics) and [Gene set enrichment analysis](https://en.wikipedia.org/wiki/Gene_set_enrichment_analysis#AmiGO_2) wiki pages. 

[AmiGO papaer](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2639003/)

> web-based application that allows users to query, browse and visualize ontologies and gene product annotation data. In addition, it also has a BLAST tool, tools allowing analysis of larger data sets,and an interface to query the GO database directly.

Also Blast2Go [wiki](https://en.wikipedia.org/wiki/Blast2GO) [Blast2go page](https://www.blast2go.com/) which is proprietary software (with free basic version).


# 18.01.18

Got data from Jose, I don't know if it will work as I need, its all just from one environment: muddy deep sea sediment but it's otu and go terms output from a commonly used pipeline.

She has another dataset which is only otu's which comes from a wider variety of environments that she just submitted, so I may want to ask her for that if need be.

Also the cryoomics lab in alaska may have whole genome sequencing products from the Arctic. 

idea how to handle the omics info. Get some metagenomes (or metagenome fragments), each associated with a different ENVO term. Do a GO blast to get the go terms associated with an envo term. If this can be in an abundance table do a statistical test like PCA or a machine learning clustering approach to differentiate ENVO terms by their go terms. 

For the OTU data which is dominated by a particular taxa for example epsilons we could annotate it with 'microbial community' primarily composed of some 'epsilonproteobacteria' or which ever. Get different samples from different environments and compare. 

Could also be 'microbial community' primarily composed of some 'epsilonproteobacteria' part of some 'ENVO term'. 

Try this idea: get Jose's otu data with multiple ENVO terms to do OTU's. and Find other data to do the functional analysis? 

Examining the first file Jose gave me ``MetaG_R_output.xlsx`` which I understand to be 4 metagenomes from muddy sediments which have been run through a standard pipeline. The pipeline outputs a variety of things including OTU taxonomy with a counts table (sheet1), PFam counts table, and GO term frequency tables for GO: molecular_function, biological_process and cellular_components. 

Here are my ideas about what I could do with this. The data structure of this is cool and interesting and I could annotate the OTU table and one (or more of some combination of) the GO counts tables.

Jose's 4 metagenomes are all about muddy sediments, but it would be cool to have different environments, sea ice, permafrost melt-ponds etc. So I could do one of 2 things:

1) To generate dummy data from the existing data I could randomize the values inside the columns, or take the existing template of the data and just assign it random vectors of integers, to simulate new data and just randomly assign these to being data about sea ice or cryoconite holes etc.  

2) More work but more interesting idea: grab some existing metagenomes, for example from this paper [Metagenomic analysis of a permafrost microbial community reveals a rapid response to thaw.](https://www.ncbi.nlm.nih.gov/pubmed?Db=pubmed&DbFrom=bioproject&Cmd=Link&LinkName=bioproject_pubmed&LinkReadableName=PubMed&ordinalpos=1&IdsFromResult=72925) has permafrost metagenomes. So perhaps I could find a couple such metagenomes (Jose's the permafrost ones and perhaps one more) and run them through the same pipeline as Jose did.

Either way I would next take the results of the pipeline: the OTU and or GO term tables , annotate them as another dataset and add that to my data store. Then in competency questions I could use the system to query for any genomic data about ... pull in the functional or otu data and do something like a PCA analysis on the go terms comparing the "samples" annotated with different ENVO terms. 
 
Go terms: 

[biological_process](http://purl.obolibrary.org/obo/GO_0008150)

For the datastore's column's for counts of the go term types e.g. ``biological_process count``, we could use  'OBSC:[measured expression level](http://purl.obolibrary.org/obo/OBI_0000101)' and 'is about' some '[biological_process](http://purl.obolibrary.org/obo/GO_0008150)'

There is also '[DNA sequence data](http://purl.obolibrary.org/obo/OBI_0001573)' and '[data about an ontology part](http://purl.obolibrary.org/obo/IAO_0000102)' defined as: *Data about an ontology part is a data item about a part of an ontology, for example a term*

'[operational taxonomic unit matrix](http://purl.obolibrary.org/obo/OBI_0001968)'

# 19.01.18

I'm really surprised that GO doesn't seem to make sure of the BFO upper level terms. The hierarchy is super shallow, it only has the classes: Molecular Function, Cellular Components, Biological Process, as subclasses of Thing. No entity, occurrent or contintuant classes. They claim to be aligned to BFO but are they really?

In trying to come up with the proper annotations for the metagenome biomes, I was looking into ['neritic mesopelagic zone biome'](http://purl.obolibrary.org/obo/ENVO_01000043) the neritic zone is that above the continental shelf (before the dropoff to the continental slope). So I should check if hausgarten station 470 is in the shelf of slope. it's lat/long info is 79°8,01'N and 6°6,39'E checking that on the map on page 49 of [HAUSGARTEN: Multidisciplinary Investigations at a Deep-Sea, Long-Term Observatory in the Arctic Ocean](https://tos.org/oceanography/article/hausgarten-multidisciplinary-investigations-at-a-deep-sea-long-term-observa) in the end after having check with a variety of sources and people such as [this noaa bathymetry viewer](https://maps.ngdc.noaa.gov/viewers/bathymetry/) and antje's ``geomicrobiology_IV`` lecture, the appropriate annotation is ['marine bathyal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000026).  ['neritic mesopelagic zone biome'](http://purl.obolibrary.org/obo/ENVO_01000043) refers to the water column. 

In the end it works out to having 2 samples from the ['marine bathyal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000026) and two from the ['marine abyssal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000027) according to the current definitions in envo which come from the book ISBN:044482619X Ecosystems of the deep oceans. The depth differentiation definitions Antje provided in her ``geomicrobiology_IV`` lecture are slightly different, there saying bathypelagic goes down to 4000m, where as in Ecosystems of the deep oceans they say the bathypelagic zone goes down to 3000m depth. Thus I've decided to follow the ENVO definitions and classify the station at 3531m as abyssal. which from the Ecosystems of the deep oceans ENVO sets the range between 2500-6000m. 

I believe this is the citation for the NCBI_taxon ontology [Formalization of taxon-based constraints to detect inconsistencies in annotation and ontology development](http://dx.doi.org/10.1186/1471-2105-11-530)

### thesis:
I should add a section to the introduction talking about webdata/semantic web tech: rdf, rdfs, turtle, N3, owl near where I explain ontologies.  

# 21.01.18

Useful pandoc/latex stuff:

[page for yaml headers in pandoc](https://stackoverflow.com/questions/26395374/what-can-i-control-with-yaml-header-options-in-pandoc), [bold font in latex](https://tex.stackexchange.com/questions/41681/correct-way-to-bold-italicize-text#41718), [title size in template ](https://tex.stackexchange.com/questions/128153/how-can-i-change-the-font-size-of-the-title-and-the-font-size-of-the-authors-in#128154), [latex center](https://tex.stackexchange.com/questions/23650/when-should-we-use-begincenter-instead-of-centering#23653), [In Pandoc, how do I add a newline between authors through the YAML metablock without modifying the template?](https://stackoverflow.com/questions/32512790/in-pandoc-how-do-i-add-a-newline-between-authors-through-the-yaml-metablock-wit#32525849) but this didn't quite work as expected so I had to use a [minipage](https://www.tug.org/tutorials/latex2e/minipage.html) instead of a [parbox](https://www.tug.org/tutorials/latex2e/$5cparbox.html)

More useful stuff: [linespacing](https://tex.stackexchange.com/questions/819/double-line-spacing) and [adding the line-spacing to the template](https://stackoverflow.com/questions/14883525/set-double-spacing-and-line-numbers-when-converting-from-markdown-to-pdf-with-pa#29643267). [Interesting page on Pandoc and Python](http://www.practicallyefficient.com/2016/12/04/pandoc-and-python.html) didn't need it (yet). 

for [fonts](https://tex.stackexchange.com/questions/234786/how-to-set-a-font-family-with-pandoc#234796) try this later need to get the .otf files of a font family. [useful latex demo video](https://www.youtube.com/watch?v=gFAQd0ueIMc), [new blank page latex](https://tex.stackexchange.com/questions/34934/add-a-new-empty-page), [more on minipages](https://tex.stackexchange.com/questions/70714/center-horizontally-and-vertically-a-block-of-text), [what I ended up using in as far as minipages](https://tex.stackexchange.com/questions/2326/vertically-center-text-on-a-page#2327), [hanging indentation](https://stackoverflow.com/questions/3254054/latex-indent-from-second-line#3254257), [vspace](https://www.maths.tcd.ie/~dwilkins/LaTeXPrimer/WhiteSpace.html), [more about spacing](https://tex.stackexchange.com/questions/62448/remove-vertical-space-at-start-of-latex-document) could be useful for geometry with unequal right/left margins for binding. [Signature page](https://tex.stackexchange.com/questions/48152/dynamic-signature-date-line#48156)

[page for pandoc tricks](https://github.com/jgm/pandoc/wiki/Pandoc-Tricks) maybe useful. 

for the lstset it's the ``basicstyle=\ttfamily`` that makes the line numbers not play nice when copy pasting the code block. But it's not just this. Thus I'll keep using ``--listings --pdf-engine=xelatex`` with the lstset setting in the ``metadata.yaml`` file. [Really useful page to have multiple listings styles](https://tex.stackexchange.com/questions/25471/how-to-use-different-lstset-settings-for-listings#25472), I ended up going with removing this line ``\lstset{language=SPARQL}`` from the ``metadata.yaml`` and I just add this in the text before the text box, with language=Python or SPARQL to get the beautiful text box effects. This is further documented in the [listings docs](http://www.texdoc.net/texmf-dist/doc/latex/listings/listings.pdf), Language can also be ``R`` I'll include any R scripts like when I do the ecological analysis PCA on the go terms. 

Finally another useful [latex template](http://www.latextemplates.com/template/arsclassica-article) example. 


# 22.01.18

Funding, to potentially work on Anya's group. [DAAD scholarships](https://www.daad.de/deutschland/stipendium/datenbank/en/21148-scholarship-database/?status=4&origin=44&subjectGrps=C&daad=1&q=&page=2&back=1)

Also mabye useful [research in germany](www.research-in-germany.org/funding_phd)

[Helmholtz Research Schools and Graduate Schools](http://www.research-in-germany.org/en/research-funding/funding-programmes/helmholtz-international-helmholtz-research-schools-and-graduate-schools.html) maybe we could write a phd proposal to the Helmholtz Research School or Graduate School, assuming AWI has one. 

[POLMAR Helmholtz Graduate School for Polar and Marine Research](http://polmar.awi.de/) 

[pandoc references before apendix](https://stackoverflow.com/questions/16427637/pandoc-insert-appendix-after-bibliography#16428699) Got it to work, theoretically I now have almost all the correct formating figured out. Minus the font, I'll have to figure out how to use a good font like Times New Roman. 

[Creating and Hosting a Personal Site on GitHub](http://jmcglone.com/guides/github-pages/). I'd like to make my own blog page, post some tech stuff such as sparql queries, doi2bib etc. Ideally I'd like to host my masters thesis code there for people to download and try for themselves, to use as an adversistment for myself as a data scientists. This would be following the advice of [David Robinson](http://varianceexplained.org/r/start-blog/) as suggested by Matt. I'd post my first page and ask David to re-tweet it for me as he said he would do for beginning data scientists. 

Palatino is theoretically a nice font. Post on [Using Palatino and Euler Math](https://tex.stackexchange.com/questions/84770/using-palatino-and-euler-math#84853) suggests using [TeX Gyre Pagella](http://www.tug.dk/FontCatalogue/texgyrepagella/) as Palatino like font. Try it with this page on [setting a font family with pandoc](https://tex.stackexchange.com/questions/234786/how-to-set-a-font-family-with-pandoc#234796)

I tested both texgyreschola and texgyrepagella. I prefer texgyreschola. It does a better job at bolding than texgyrepagella and the default latex font: Computer Modern. 

Many fonts are available at the [latex FontCatalogue](http://www.tug.dk/FontCatalogue/) tried [latinmodernroman](http://www.tug.dk/FontCatalogue/latinmodernroman/) which is really similar to the default computer modern, it's a variation on it, which I kindof prefer to texgyreschola. 

and tried [stix](http://www.tug.dk/FontCatalogue/stix/) which is suppose to be like Times. It really looks like times new roman, and I like it. I'm going to go with it. Acording this [](https://tex.stackexchange.com/questions/59702/suggest-a-nice-font-family-for-my-basic-latex-template-text-and-math#59706) it is used for the ``mathptmx`` latex package. Finally [how to access folders in yaml metadata](https://conda.io/docs/user-guide/tasks/build-packages/define-metadata.html)

# 23.01.18

Last night I basically finished the formating pandoc latex stuff, the only possible remaining thing would be to have the uneven left/right margins to print. 

I emailed the dbpedia-discussion@lists.sourceforge.net, reposting the [message I put on the tracker](https://github.com/dbpedia/ontology-tracker/issues/27) 2 weeks ago, hopefully someone will notice. I say a masters student from the czech republic frantically begging for editor rights saying they didn't respond for a month so we'll see, hopefully it was on the ignored issue tracker for a month not a month long ignored email.

Goal for today figure out the querying issue for the ``Snow Height Mean`` column. If successful annotate the rest of the ``snow_height`` and ``influence_snow_depth``.

Querying the restriction ``(W1 and W2 ... and 'any property' min N (X1 and X2 ... and  'any property' some (Y1 and Y2 and ... 'any property' some Z)))``

When I get into the owl class representing the ``min 2`` 

```
[ rdf:type owl:Restriction ;
owl:onProperty <http://purl.obolibrary.org/obo/IAO_0000136> ;
owl:minQualifiedCardinality "2"^^xsd:nonNegativeInteger ;
owl:onClass [ ...
```

``/rdf:rest*/rdf:first/owl:onProperty`` gets the ``http://purl.obolibrary.org/obo/IAO_0000136``

but ``/rdf:rest*/rdf:first/rdf:rest*/rdf:first/`` does not. My understanding (of the logic) is that  if I called rest/first/onProp then rest/first/rest/first should also get the onProp. 

I just realized that in the ``some`` case ``/rdf:rest*/rdf:first`` doesn't get the ``owl:onProperty X`` I've been infact neglecting to query for these, doing so may actually be acceptable for my purposes. As when I mobilize data annotated with ``pressure and ('inheres in' some atmosphere)`` I strongly suspect (at least for now) that I'll only be querying for things that are pressure and atmosphere together, not necessarily the 'inheres in' part. Now I know that I'm not doing this. I'll make a [issue](https://github.com/kaiiam/kblumberg_masters_thesis/issues/24) here that I could address this if is seems pertinent but I will skip it for now. 

The important thing to note about querying restrictions is that it replaces ``owl:someValuesFrom`` with ``owl:onClass``. I finished the query cases for the ``Snow Height Mean`` column. Now on to annotate the rest of the data set and then the ``influence_snow_depth`` dataset.  

I finished the ttl files for those data with everything queryable (besides the ``owl:onProperty`` values) I moved on to the genomic data. I created all the csv files, I tried to create the first .ttl file molecular_function_bathyal.ttl, but when I added columns I got a bug while running the ``merge_triples_to_datastore.py`` script. Perhaps I screwed up the columns annotation in the ttl file?

I suspected the problem was that the go terms in the ``Molecular Function`` column for example ``GO:0016887`` may be the issue with the ``:`` so I tried removing that column but the but persits. Hence I suspect the .ttl file's columns annotations. I previously had it working when it was just the csv's annotation. I'll redo that whole thing from scratch to try to fix the bug, because when I examined it I coudln't find any obvious error. 

Next, once that's solved, I'll have to write a little script maybe a bash function to convert the go terms from the current ``GO:0016887`` format to ``http://purl.obolibrary.org/obo/GO_0016887`` should be fairly simple put the beginning of the purl in front and replace the ``:`` with ``_``. 

Solved the issue above, I probably used the csv file annotation template instead of the column annotation template. Got all 3 columns working, just a silly error on my part earlier. Tomorrow finish the rest of the genomic data ttl files then fix the GO term formatting. 

# 24.01.18

Goal 1: finish annotation of genomic data sets (ttl files). **DONE**

Goal 2: Deal with converting the GO purls. (I could do this in a python script to practice/figure out how to do the next steps with the ``annotation_of_data_files.py`` to make it take a input column number. **DONE** I just quickly did it find/replace with sublime text. 

Goal 3: Get the proper csv data into the csv file (now that the headers and ttl's are complete). Bring it all together as a completed datastore. 

Goal 4: work on ``annotation_of_data_files.py`` 

I noticed in the original global_chlorophyll_a csv file, there are columns for ``Reference (database/cruise)`` and ``Reference (paper or URL)``. I'll incorporate the latter in an extra column in the csv file ``Database Cross Reference`` with the annotation [hasDbXref](http://www.geneontology.org/formats/oboInOwl#hasDbXref), this way I can have a competency question about get me any data about 'chlorophyll a' and get me any reference doi's or links to database and or publications associated with the data. This way people's publications can be exposed in the machine 
readable layer, just asking for data about 'chlorophyll a' and geting back a link to specific doi's. Could do this for a subset of the data to make the point because there are a lot of reference to datasets here. I will make these dbxrefs as space delimited lists within the csv file's last column. I'm not sure if this is the best idea but I'll try it for now can fix it later if need be. 

While doing this I notice some errors in the metadata.

1) There is no Peeken and Hoffmann (2014a) listed in the metadata, I went to pangeae and figured it out it should be [this pangaea publication](https://doi.org/10.1594/PANGAEA.869829)

2) Some of the values had ``Peeken and Quack (1017)`` instead of 2017 (most were correct but the last couple were wrong. 

3) The meta data only contained one Taylor et al. 2011, but has (2011a and 2011b). There are 51 Taylor et al 2011 datasets on pangaea.  hence I'm not sure data set is Taylor et al. (2011b). For my purposes I'll only use the one that's there and omit b but perhaps if we fix this later we can bring this up.  

This competency question can be extended to ask how many papers have been published which use this data. Then talk about the importance of an institute like AWI being about to ask such questions, would go a long way toward answering questions like how many papers did AWI publish last year, recall Anjte asking Pier such a question recently. 

The ``merge_triples_to_datastore.py`` runs pretty slowly with the ``global_chlorophyll_a.csv`` data as there are 91290 data points. I was worried it was going to throw a ram or memory error but it didn't my computer finally got a workout. I think it's interesting to note that for this global_chlorophyll example the .nt file is 79M while the datastore which is the .nt + the .ttl annotation file stored in the much more compact ttl format is only 17M. I can probably talk about this difference between storing files as .nt and .ttl. I may consider changing the .nt files to .ttl and rename the .ttl annotation files as to run the ``merge_triples_to_datastore.py`` faster or if it breaks when running on all the data. 

running the ``annotation_of_data_files.py`` file on this datastore also takes a bit on my computer. 

it takes about 2 minutes with the influence of snow depth dataset with 124320 data points. I think it would be best to modify the ``create_rdf_triples_from_csv_files.py`` script to output .ttl files instead of .nt files. The former are much more compact, and will take less time to process in the next script: ``merge_triples_to_datastore.py`` which has the line: ``f.write(''.join([line for line in fileinput.input(selected_files)]))``. Less lines in a ttl file will mean better runtime. 

Hence in file: ``create_rdf_triples_from_csv_files.py`` Change 
```
#run any23 rover for all csv files
for f in file_names :
    run('any23 rover -t -p -f ntriples -o %s.nt %s.csv' % (f, f))
```
to:
```
#run any23 rover for all csv files
for f in file_names :
    run('any23 rover -t -p -f ntriples -o %s.ttl %s.csv' % (f, f))
```
I'll do this in a test environment with a couple small test files. to make sure this doesn't screw up because the annotation files are also .ttl, I think I'll have to rename all of them by adding ``_annotation.ttl`` so they don't overlap with the data.ttl files. 

This simple fix seems to work, I noticed a bug ``biogenic_particle_flux_annotation.ttl`` is missing the annotation for ``Sample Label`` Fixed this.

Made the change ``create_rdf_triples_from_csv_files.py`` in it's original working dir, so the original source copy is updated. 

Next change the .ttl files to ``_annotation.ttl``

I noticed in the change to ``create_rdf_triples_from_csv_files.py`` I didn't change from ntriples to turtle. Also fixed this in the original script. Doing so created nt formatted files which were only named .ttl. Doing so really reduces the size of the data files. for example physical_oceanography.nt is 273.8MB, 662415 lines long, whereas physical_oceanography.ttl is 176.3MB and 837765.

trying to run ``merge_triples_to_datastore.py`` on all files started 27 after. It isn't slowing my computer down nearly as much as running it on the nt files. Finished 36 after. ~10 mins not to bad, however I notice the datastore.ttl was created at 35 after, which means reading and parsing and rewriting the entire datastore.ttl took a minute, whereas, writing out all the .ttl files to a ``temp_datastore.ttl`` file took the majority of the time. I can probably get a serious runtime improvement if instead of writing all lines of all ttl files to the tempfile, I called graph.parse() on the list of ttl files. skiping the writing out step. I call graph.serialize() afterward anywhere which is where the annotation files get matched up with their csv. 

Final ``datastore.ttl`` is only 114.8 MB not bad considering I previously had .nt files which were larger. 

# 25.01.18

HAPPY BIRTHDAY 2 ME!!!!

Changed ``merge_triples_to_datastore.py`` to parse all the ttl files in the directory instead of first writing them all to a temp file (which in retrospect was quite a silly thing to do). Updated the changes in it's original folder. Trying it with all the data. started 19 after. Maxing out 1 cpu using 4-5G memory. finished ~26/27 after. Hence a bit faster runtime, not substantially but from my rough timing a bit faster by 1-2 mins. I wonder if this could be multi-threaded, as it was just using 1 core. Future problems. 

Next steps, work on the ``query_annotation_of_data_files.rq`` add the option for data to be about an 'operational taxonomic unit matrix' (or part thereof) instead of a 'data matrix'. Make sure to add query cases for these in the query script. While I'm at it, try to get the script to use an OR instead of a UNION to get the data matrix or columns. That wold probably increase the runtime of the querying script. 

I'm trying to run the ``annotation_of_data_files.py`` with the values block but only with 1 purl (chl a) it's definitely taking a while and making my computer work. I didn't time when I started it but I modified the .rq file at 1:42 so probably around then. If it always takes this long it'll be waiting around a ton, if modifying the query to remove the union doesn't seriously help the runtime, I may have to trim down some of the larger csv files in the datastore, or look into using virtuoso. I didn't time the ending but it was over 10 minutes. I'll probably have to do a combination of get rid of the union, and reduce the size of the datastore. 

results:
```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/ice_algal_chlorophyll_fyi.csvArealChlorophyllA | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/ice_algal_chlorophyll_fyi.csvChlorophyllAConcentration | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/global_chlorophyll_a.csvHaptophyteChlorophyllA | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/ice_algal_chlorophyll_myi.csv | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/global_chlorophyll_a.csvTotalChlorophyllA | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/chlorophyll_a.csv | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/chlorophyll_a.csvChlorophyllA | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/global_chlorophyll_a.csvDiatomChlorophyllA | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/global_chlorophyll_a.csvProkaryoteChlorophyllA | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/global_chlorophyll_a.csv | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/ice_algal_chlorophyll_fyi.csv | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/ice_algal_chlorophyll_myi.csvArealChlorophyllA | http://purl.obolibrary.org/obo/CHEBI_18230
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/ice_algal_chlorophyll_myi.csvChlorophyllAConcentration | http://purl.obolibrary.org/obo/CHEBI_18230
```

working on querying the datastore, in query file ``query_annotation_of_data_files_working.rq``, the following lines allow us to grab all data in a given csvColumn:

```
?row a ns1:rfc4180Row ;
  ?c ?x .
```
where ?c is the column. This says get me any thing which is a row which has such column and return its value. 

also added``(group_concat(DISTINCT ?value; separator=", ") as ?value)`` to the select clause. 

This done with a values block will get a column which is about the list of input values anded together. Which works for a query like "give me all data about sea ice, multiyear ice, first year ice or chlorophyll a"

Unfortunately, this doesn't work for a query like "give me data about marine snow **AND** calcium carbonate?". Fortunately, however, I figured out a way to be able to ask such a query. by adding the line:

```
(group_concat(DISTINCT ?value; separator=", ") as ?value)
```
To the Select clause. I've added a third column to the SPARQL output which is a list of the purls passed into the VALUES block. for example passing in the VALUES 'marine snow' and 'calcium carbonate', and we get an output like:
```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvCalciumCarbonateFlux | 3.49, 14.43, 13.3, 1.99, 40.48, 3.28, 4.3, 5.15, 1.62, 6.85, 15.31, 3.01, 14.62, 1.41, 4.25, 24.2, 2.85, 44.9, 3.49, 14.43, 13.3, 1.99, 40.48, 3.28, 4.3, 5.15, 1.62, 6.85, 15.31, 3.01, 14.62, 1.41, 4.25, 24.2, 2.85, 44.9 | http://purl.obolibrary.org/obo/ENVO_01000158, http://purl.obolibrary.org/obo/CHEBI_3311
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvParticulateSiliconFlux | 0.19, 0.13, 0.39, 0.36, 0.06, 0.05, 1.03, 0.61, 0.06, 0.42, 1.15, 0.14, 16.92, 0.35, 5.51, 0.07, 0.63, 2.34 | http://purl.obolibrary.org/obo/ENVO_01000158
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvSestonFlux | 45.55, 17.89, 32.14, 11.29, 20.42, 12.8, 17.27, 292.88, 40.16, 69.33, 15.53, 7.99, 12.54, 29.89, 9.84, 23.1, 232.72, 30.53 | http://purl.obolibrary.org/obo/ENVO_01000158
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvParticulateOrganicNitrogenFlux | 0.37, 1.49, 0.36, 0.35, 0.36, 0.68, 0.18, 0.17, 0.43, 0.4, 7.1, 0.6, 0.67, 0.6, 0.7, 4.02, 0.23, 1.66 | http://purl.obolibrary.org/obo/ENVO_01000158
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvParticulateOrganicCarbonFlux | 7.18, 6.46, 1.14, 1.14, 3.05, 2.29, 41.97, 13.87, 4.82, 12.25, 49.37, 1.9, 3.75, 2.19, 7.61, 4.03, 6.55, 3.62 | http://purl.obolibrary.org/obo/ENVO_01000158
```
Which I can then parse in the python script to only return the 
```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvCalciumCarbonateFlux | 3.49, 14.43, 13.3, 1.99, 40.48, 3.28, 4.3, 5.15, 1.62, 6.85, 15.31, 3.01, 14.62, 1.41, 4.25, 24.2, 2.85, 44.9, 3.49, 14.43, 13.3, 1.99, 40.48, 3.28, 4.3, 5.15, 1.62, 6.85, 15.31, 3.01, 14.62, 1.41, 4.25, 24.2, 2.85, 44.9 | http://purl.obolibrary.org/obo/ENVO_01000158, http://purl.obolibrary.org/obo/CHEBI_3311
```
which is about both. 

I could write a series of functions such as: "query for data about any of these input purls", "query for data about  all of these input purls" (the **logical and** case I just described), "query for data about any 2 of these terms being together in an annotation."

The third case could be cool for example querying for any data annotated with a grouping of two or more of these terms: 'chlorophyll a', 'sea water', 'multiyear ice' would yield data about ``Chlorophyll A Concentration`` from ``ice_algal_chlorophyll_myi``, ``Total Chlorophyll A`` from ``global_chlorophyll_a`` ... could be an interesting idea. 

Separated the log into this new page as it was having trouble rendering on github. 

I have saved this query as ``query_annotation_of_data_files_columns_logical_AND.rq``

Now back in query file ``query_annotation_of_data_files_working.rq`` I want to be able to get all the data in columns which are part of a csv with a input annotation. 

This is to be able to ask a question like: "Get me any data columns and their values from a data matrix about a list of input purls. 

was able to get the query to output: |csv| csv annotations | csv's columns |

saved it as ``query_annotation_of_data_files_csv_annotations_columns.rq`` in ``kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/queries``

I got this case to work:
| column or csv | annotation purls list | if column list of data |

named the query: ``query_annotation_of_data_files_data_or_columns_about_input.rq``
example results:
```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvCalciumCarbonateFlux | http://purl.obolibrary.org/obo/ENVO_01000158, http://purl.obolibrary.org/obo/CHEBI_3311 | 44.9, 3.28, 1.62, 4.25, 2.85, 1.99, 1.41, 5.15, 13.3, 40.48, 6.85, 3.49, 24.2, 3.01, 4.3, 14.62, 14.43, 15.31, 44.9, 3.28, 1.62, 4.25, 2.85, 1.99, 1.41, 5.15, 13.3, 40.48, 6.85, 3.49, 24.2, 3.01, 4.3, 14.62, 14.43, 15.31
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvSestonFlux | http://purl.obolibrary.org/obo/ENVO_01000158 | 292.88, 17.89, 12.8, 40.16, 15.53, 17.27, 9.84, 11.29, 45.55, 232.72, 23.1, 12.54, 69.33, 20.42, 7.99, 30.53, 29.89, 32.14
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvParticulateOrganicCarbonFlux | http://purl.obolibrary.org/obo/ENVO_01000158 | 49.37, 7.18, 3.75, 4.03, 3.05, 6.55, 2.19, 2.29, 13.87, 41.97, 6.46, 1.9, 12.25, 1.14, 1.14, 4.82, 3.62, 7.61
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csv | http://purl.obolibrary.org/obo/ENVO_03000010, http://purl.obolibrary.org/obo/ENVO_01000158 | 
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvParticulateSiliconFlux | http://purl.obolibrary.org/obo/ENVO_01000158 | 16.92, 0.06, 0.42, 1.15, 0.63, 0.14, 0.39, 0.06, 0.19, 5.51, 0.35, 0.13, 2.34, 0.61, 0.05, 0.36, 1.03, 0.07
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/biogenic_particle_flux.csvParticulateOrganicNitrogenFlux | http://purl.obolibrary.org/obo/ENVO_01000158 | 7.1, 0.4, 0.35, 0.6, 0.36, 0.67, 0.36, 0.37, 1.49, 4.02, 0.68, 0.23, 1.66, 0.18, 0.17, 0.6, 0.43, 0.7
```


I'm thinking these query types should be organized as demonstration cases?

# csv's or csv columns about input purls

## query for data about any of these input purl
Do we have any data or columns about X? could be really simple example, just showing a case like
| column or csv | annotation purls list | if column list of data | see ``query_annotation_of_data_files_data_or_columns_about_input.rq``

## query for data about all of these input purls
(**logical and** case) for example data about marine snow and calcium carbonate v.s marine snow generally

## query for data about any 2 of these terms being together in an annotation

# columns from csv's about input purls
Do we have any data about X if so what are included as its columns and what are the values of the columns?

# data matching input purls from csv's about input purls 
(moblize go terms which are subclasses of a higher go term from the csv about deep sediment from the bathypelagic) 

Trimming down the datastore:

files: snow_height.csv, physical_oceanography.csv, influence_snow_depth.csv, global_chlorophyll_a.csv were trimmed down. 

running ``time ./merge_triples_to_datastore.py`` to time how long it takes to assemble the datastore on my computer I got real (time) 0m13.577s. Much better than 10 minutes. 

it took 38 seconds to run the query for data about input purls, so not too bad. We now have a rough but complete and queryable model, now time to structure the writing and the creation of querying scripts to answer questions. 

# 26.01.18

Today goal, make the demo case/competency question: "Get me any data about subclasses of sea ice"

to do this I'll weave the output of the query for subclasses script to the query annotations script, making it parse the list of the 3rd column. 

``kblumberg_masters_thesis/testing/script_prototyping/query_for_subclasses_of_input_purl`` has the script for querying for subclasses 

I have to think about how to really make an interesting example out of this question. When I run it as get me all data matrices and columns about subclasses of "water ice" or "sea ice", it dumps a lot of data. the columns like ``SeaIceType`` and ``SeaIceTypePortion`` really add a lot of output repeating purls or long strings like ``upper multi-year portion of MYI (MY)``. For an example like this it would probably be better presented with some additional constraints. 

For a first question I could just ask do we have any data bout sea ice and just show that I can get all these csvs and csv columns.

Then for a second question or I say do we have any data about the depth subclasses of sea ice. I'd have to make use of a **logical and** case filtering in python or sparql. 

Then for a different question or I say do we have any data about the depth or temperature of subclasses of sea ice. I would have to make use of and cases: anding together the elements of the subclass list with one of the constraints and doing this for each constraint using python to filter the sparql output showing only sparql output rows which have columns with both temp and or depth in the labels. 

Staring this first question: ``/kblumberg_masters_thesis/datastore/competency_questions/data_about_subclasses_of_sea_ice``

Got it working, we can now query for subclasses of a given input class of interest such as ['sea ice'](http://purl.obolibrary.org/obo/ENVO_00002200) with the script:

```
./query_for_subclasses_of_input_purl.py http://purl.obolibrary.org/obo/ENVO_00002200
```

generating the list:
```
http://purl.obolibrary.org/obo/ENVO_03000073
http://purl.obolibrary.org/obo/ENVO_03000072
http://purl.obolibrary.org/obo/ENVO_03000071
```

Next we use the list of subclasses file ``subclasses_of_ENVO_00002200.txt`` generated in the previous step, and query the datastore for data columns and matrices about any of these terms. 

```
./annotation_of_data_files.py subclasses_of_ENVO_00002200.txt
```
which outputs:
```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_myi.csvTexture | http://purl.obolibrary.org/obo/ENVO_03000073
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_myi.csvIceOrSnowTemperature | http://purl.obolibrary.org/obo/ENVO_03000073
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_myi.csvMaximumIceOrSnowDepth | http://purl.obolibrary.org/obo/ENVO_03000073
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_fyi.csvIceOrSnowDepth | http://purl.obolibrary.org/obo/ENVO_03000071
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_fyi.csvSeaIceTypePortion | http://purl.obolibrary.org/obo/ENVO_03000071
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_myi.csvSeaIceType | http://purl.obolibrary.org/obo/ENVO_03000073
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_fyi.csvTexture | http://purl.obolibrary.org/obo/ENVO_03000071
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_myi.csv | http://purl.obolibrary.org/obo/ENVO_03000073
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_fyi.csv | http://purl.obolibrary.org/obo/ENVO_03000071
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/snow_height.csv | http://purl.obolibrary.org/obo/ENVO_03000071
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_fyi.csvMaximumIceOrSnowDepth | http://purl.obolibrary.org/obo/ENVO_03000071
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_fyi.csvMinimumIceOrSnowDepth | http://purl.obolibrary.org/obo/ENVO_03000071
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_myi.csvMinimumIceOrSnowDepth | http://purl.obolibrary.org/obo/ENVO_03000073
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_myi.csvSeaIceTypePortion | http://purl.obolibrary.org/obo/ENVO_03000073
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_myi.csvIceOrSnowDepth | http://purl.obolibrary.org/obo/ENVO_03000073
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/ice_algal_chlorophyll_fyi.csvSeaIceType | http://purl.obolibrary.org/obo/ENVO_03000071
```

Need to be able to parse the query return object of type ``<class 'rdflib.plugins.sparql.processor.SPARQLResult'>``
to be able to post sparql filter the data for **AND** cases

object looks like:
```
[(rdflib.term.URIRef(u'ice_algal_chlorophyll_fyi.csvIceOrSnowDepth'), rdflib.term.Literal(u'ENVO_03000071')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_myi.csvIceOrSnowTemperature'), rdflib.term.Literal(u'ENVO_03000073')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_myi.csvMaximumIceOrSnowDepth'), rdflib.term.Literal(u'ENVO_03000073')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_myi.csvTexture'), rdflib.term.Literal(u'ENVO_03000073')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_fyi.csvSeaIceTypePortion'), rdflib.term.Literal(u'ENVO_03000071')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_myi.csvSeaIceType'), rdflib.term.Literal(u'ENVO_03000073')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_fyi.csvTexture'), rdflib.term.Literal(u'ENVO_03000071')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_myi.csv'), rdflib.term.Literal(u'ENVO_03000073')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_fyi.csv'), rdflib.term.Literal(u'ENVO_03000071')), (rdflib.term.URIRef(u'snow_height.csv'), rdflib.term.Literal(u'ENVO_03000071')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_fyi.csvMaximumIceOrSnowDepth'), rdflib.term.Literal(u'ENVO_03000071')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_fyi.csvMinimumIceOrSnowDepth'), rdflib.term.Literal(u'ENVO_03000071')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_myi.csvMinimumIceOrSnowDepth'), rdflib.term.Literal(u'ENVO_03000073')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_myi.csvSeaIceTypePortion'), rdflib.term.Literal(u'ENVO_03000073')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_myi.csvIceOrSnowDepth'), rdflib.term.Literal(u'ENVO_03000073')), (rdflib.term.URIRef(u'ice_algal_chlorophyll_fyi.csvSeaIceType'), rdflib.term.Literal(u'ENVO_03000071'))]
```
I could also try to parse it using the rdf specs (probably better) example [here](https://stackoverflow.com/questions/16829351/is-there-a-hello-world-example-for-sparql-with-rdflib#16846574)

# 29.01.18

Paper from pier: [Introducing the Global Register of Introduced and Invasive Species](https://www.nature.com/articles/sdata2017202) maybe I could use it, but I'm leaning more toward no. 

[ESR Project 15: Semantic publication, dissemination, visualization and re-use of biodiversity-related genomic and metagenomic data](http://www.itn-ignite.eu/projects/11569_esr-project-15-semantic-publication-dissemination-visualization-and-re-use-of-biodiversity-related-genomic-and-metagenomic-data/) Send from Stephano this is the kind of thing I would be qualified for after this masters. 

notes from Pier:
UN decade of ocean science for sustainable development 2021-2030. This is related to his work on ocean best practices (to generate such data): as there will be be an influx of ocean sciences big data such as sensor networks. SWE SOS and SENSORML look more into this. Ontologies and this kind of semantic work will be important for mobilize this large data generated by sensor networks, for ocean best practices decade of ocean science. My work will help prepare for this on slot of coming big data using the awi data case study. 

outlook/discussion: This kind of system can work but the data needs to be consistently structured, have a common standard. This isn't too much to ask for, examples like neon national ecological observatory network, tara or osd have fixed standards for data and or metadata. 

### Add a script to query for parts of input classes:
has to deal with cases such as: classes part of X, X has part ... classes. 

I can do the AND filtering data about calcium carbonate and marine snow, in python, I just need to note that the data must be annotated with is about ... and cannot use negations, For example data is about marine snow and not calcium carbonate, because that would in the python filtering step return the data about calcium carbonate and marine snow, when the data isn't about calcium carbonate. 

Tasks:

* write the ``query_for_parts_associated_with_input_class.py``

* figure out how to parse the query return data using python to handle and cases (e.g. filter for data about marine snow and calcium carbonate). 

moved scripts in ``/kblumberg_masters_thesis/testing/script_prototyping`` to ``/kblumberg_masters_thesis/datastore/scripts``

To query for the parts of a input. In this example querying the class [soil](http://purl.obolibrary.org/obo/ENVO_00001998) for any ['has part'](http://purl.obolibrary.org/obo/BFO_0000051) subclasses 

```
PREFIX obo: <http://purl.obolibrary.org/obo/> 
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> 
PREFIX owl: <http://www.w3.org/2002/07/owl#> 
PREFIX html: <http://tools.ietf.org/html/>
SELECT DISTINCT ?v
WHERE {
<http://purl.obolibrary.org/obo/ENVO_00001998> rdf:type owl:Class ;
   rdfs:subClassOf ?s .

?s owl:onProperty ?p ;
   (owl:someValuesFrom) | (owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first) ?v

VALUES (?p) {
(<http://purl.obolibrary.org/obo/BFO_0000051>)
(<http://purl.obolibrary.org/obo/BFO_0000050>)
}
}
```

returns:
```
http://purl.obolibrary.org/obo/ENVO_00002982
http://purl.obolibrary.org/obo/ENVO_01000016
http://purl.obolibrary.org/obo/ENVO_01000017
http://purl.obolibrary.org/obo/ENVO_01000155
http://purl.obolibrary.org/obo/ENVO_01000256
nodeID://b3244248
nodeID://b43827707
nodeID://b43878915
nodeID://b3244249
http://purl.obolibrary.org/obo/CHEBI_24431
```


Here is how to query for ['part of'](http://purl.obolibrary.org/obo/BFO_0000050) or ['has part'](http://purl.obolibrary.org/obo/BFO_0000051) some input class, in this example [soil](http://purl.obolibrary.org/obo/ENVO_00001998). 

```
PREFIX obo: <http://purl.obolibrary.org/obo/> 
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> 
PREFIX owl: <http://www.w3.org/2002/07/owl#> 
PREFIX html: <http://tools.ietf.org/html/>
SELECT DISTINCT ?s
WHERE {

?s rdf:type owl:Class ;
   rdfs:subClassOf ?subs.

?subs (owl:someValuesFrom) | (owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first) <http://purl.obolibrary.org/obo/ENVO_00001998>;
   owl:onProperty ?p . 

VALUES (?p) {
(<http://purl.obolibrary.org/obo/BFO_0000051>)
(<http://purl.obolibrary.org/obo/BFO_0000050>)
}
}
```
yields: 
```
http://purl.obolibrary.org/obo/ENVO_01000910
http://purl.obolibrary.org/obo/ENVO_01000000
http://purl.obolibrary.org/obo/ENVO_01000001
http://purl.obolibrary.org/obo/ENVO_00000043
http://purl.obolibrary.org/obo/ENVO_01000190
http://purl.obolibrary.org/obo/ENVO_01000195
```

Notes form pier: Discuss the design patterns I've come up with discuss the difference in knowledge representation while buiding ontologies of having a detailed phylosiphical description of a class vs having simpler concise and pattern fiting axioms which are better for mobilizing data. I need to discuss if my  model is fit for purpose need  a table of false positives/negatives for queries. because for my  model I have a tailored solution it should be near 100% hits, but I could try some general querying patterns on my model which wouldn't yield much so I could talk about that and how I'd have low hit as such.

perhaps in order to address this I could use the example from above of querying using the basic ``owl:someValuesFrom`` pattern or more advanced: ``owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first``

The simple case:

```
?subs owl:someValuesFrom <http://purl.obolibrary.org/obo/ENVO_00001998>;
   owl:onProperty ?p .
```
yields only: 
```
http://purl.obolibrary.org/obo/ENVO_01000910
http://purl.obolibrary.org/obo/ENVO_01000000
http://purl.obolibrary.org/obo/ENVO_01000001
```

Whereas the more complex case:
```
?subs (owl:someValuesFrom) | (owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first) <http://purl.obolibrary.org/obo/ENVO_00001998>;
   owl:onProperty ?p .
```
yields all of:
```
http://purl.obolibrary.org/obo/ENVO_01000910
http://purl.obolibrary.org/obo/ENVO_01000000
http://purl.obolibrary.org/obo/ENVO_01000001
http://purl.obolibrary.org/obo/ENVO_00000043
http://purl.obolibrary.org/obo/ENVO_01000190
http://purl.obolibrary.org/obo/ENVO_01000195
```


Pier wants a list of tables/figures by the end of the week about what all's going in, we'll see if I can do that. 

I need to have a narrative to communicate the strengths/ weaknesses of my model address if ontologies are fit for purpose. Try breaking the querying cases, perhaps the min 2 cardinality case. show how that's less intuitive.  

email christiane about if it makes sense to have pier reviewing/grading my thesis seeing as he's the primary supervisor. 

I Finished the ``query_for_parts_associated_with_input_class.py`` script located ``kblumberg_masters_thesis/datastore/scripts/query_for_parts_associated_with_input_class/`` It works for soil and ocean classes, it doesn't get all the cases which are present in some of the subclasses of ['environmental zone'](http://purl.obolibrary.org/obo/ENVO_01000408) such as: ``has part some (X1 OR X2 ...)`` maybe this is the kind of thing I could write about to get those fit for purpose question to test the model? I'm not sure yet. 

TODO later tonight:

extend the ``annotation_of_data_files.py`` script in folder ``/kblumberg_masters_thesis/datastore/competency_questions/data_about_subclasses_of_sea_ice`` to be able to query my datastore like the queries cases in the folder: ``kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/queries/`` to cover the different cases.

I implemented the ``query_annotation_of_data_files_data_or_columns_about_input.rq`` case in ``/kblumberg_masters_thesis/datastore/scripts/annotation_of_data_files``

to deal with the query results object perhaps check out [this post](https://stackoverflow.com/questions/17144088/using-python-rdflib-how-to-include-literals-in-sparql-queries) alternatively I may want to use the tuple data structure. 

# 30.01.18

moved the script of the same name that I was working on yesterday to the folder ``query_annotation_of_data_files_data_or_columns_about_input``

working on the ``query_annotation_of_data_files_csv_annotations_columns`` case currently in the ``annotation_of_data_files`` folder. I was able to implement the script to retrieve and return the following as columns: the csv about a given annotation term, the annotation term(s), the columns of the csv file, the data from such column. 

Was able to filter the column data on a list of go terms. 

Changed the script to send out a second query to get the row and column data associated with the GO results from the first query. 
currently running as ``./annotation_of_data_files.py test_list.txt go_list.txt`` where the test_list has envo classes of interest, to search for data about, and the go_list is a list of go terms which we are interested in. Next I will pass a more extensive GO list, which I'll generate from the subclass script to get all the subclasses of some molecular function of interest. renamed the folder: ``query_GO_annotation_of_data_files_csv_annotations_columns``

I'm going to do a test run to look for data about subclasses of ['transition metal ion binding'](http://purl.obolibrary.org/obo/GO_0046914) in bathyl samples. 

run with:

```
./query_for_subclasses_of_input_purl.py http://purl.obolibrary.org/obo/GO_0046914
./annotation_of_data_files.py test_list.txt subclasses_of_GO_0046914.txt
```

this returns:

```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvSample2MolecularFunctionCount | 169, 394, 9805, 526, 3165, 763, 1871, 503, 10100
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvMolecularFunction | http://purl.obolibrary.org/obo/GO_0050897, http://purl.obolibrary.org/obo/GO_0008198, http://purl.obolibrary.org/obo/GO_0008270, http://purl.obolibrary.org/obo/GO_0030145, http://purl.obolibrary.org/obo/GO_0005507, http://purl.obolibrary.org/obo/GO_0008199, http://purl.obolibrary.org/obo/GO_0030151, http://purl.obolibrary.org/obo/GO_0016151, http://purl.obolibrary.org/obo/GO_0005506
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvSample1MolecularFunctionCount | 113, 286, 7776, 459, 2340, 521, 1569, 399, 8944
```

interpreting these results we have in our bathyl sediments the go terms for:

cobalt ion binding, ferrous iron binding, zinc ion binding, manganese ion binding, copper ion binding, ferric iron binding, molybdenum ion binding, nickel cation binding, and iron ion binding

where ['zinc ion binding'](http://purl.obolibrary.org/obo/GO_0008270), and ['iron ion binding'](http://purl.obolibrary.org/obo/GO_0005506) are much more prevalent than the other transition metal ion binding molecular functions. 

******************************************************************************************************
Unfortunately the script doesn't (yet) work to search with multiple envo terms in the test_list.txt, but I can still run it separately with ['marine abyssal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000026) and I get these results:

```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvSample2MolecularFunctionCount | 3165, 9805, 394, 10100, 503, 169, 526, 1871, 763
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvMolecularFunction | http://purl.obolibrary.org/obo/GO_0005507, http://purl.obolibrary.org/obo/GO_0008270, http://purl.obolibrary.org/obo/GO_0008198, http://purl.obolibrary.org/obo/GO_0005506, http://purl.obolibrary.org/obo/GO_0016151, http://purl.obolibrary.org/obo/GO_0050897, http://purl.obolibrary.org/obo/GO_0030145, http://purl.obolibrary.org/obo/GO_0030151, http://purl.obolibrary.org/obo/GO_0008199
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvSample1MolecularFunctionCount | 2340, 7776, 286, 8944, 399, 113, 459, 1569, 521
```
run with ['marine abyssal zone biome'](http://purl.obolibrary.org/obo/ENVO_01000027):
```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_abyssal.csvMolecularFunction | http://purl.obolibrary.org/obo/GO_0005507, http://purl.obolibrary.org/obo/GO_0008198, http://purl.obolibrary.org/obo/GO_0050897, http://purl.obolibrary.org/obo/GO_0005506, http://purl.obolibrary.org/obo/GO_0016151, http://purl.obolibrary.org/obo/GO_0008270, http://purl.obolibrary.org/obo/GO_0008199, http://purl.obolibrary.org/obo/GO_0030151, http://purl.obolibrary.org/obo/GO_0030145
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_abyssal.csvSample1MolecularFunctionCount | 2389, 285, 135, 7161, 362, 7638, 548, 1355, 419
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_abyssal.csvSample2MolecularFunctionCount | 2702, 256, 141, 8522, 343, 8363, 603, 1488, 507
```
In this preliminary examination the two samples don't seem any different.

I've extended to script to take a proper list of multiple envo term in the first argument position. Now I can aks for any subclass of a ['marine biome'](http://purl.obolibrary.org/obo/ENVO_00000447)

```
./query_for_subclasses_of_input_purl.py http://purl.obolibrary.org/obo/ENVO_00000447
./annotation_of_data_files.py subclasses_of_ENVO_00000447.txt subclasses_of_GO_0046914.txt
```

returns:
```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvSample1MolecularFunctionCount | 521, 7776, 399, 2340, 8944, 1569, 459, 113, 286
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvSample2MolecularFunctionCount | 763, 9805, 503, 3165, 10100, 1871, 526, 169, 394
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_abyssal.csvSample1MolecularFunctionCount | 419, 135, 2389, 548, 7161, 1355, 285, 362, 7638
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_abyssal.csvSample2MolecularFunctionCount | 507, 141, 2702, 603, 8522, 1488, 256, 343, 8363
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_abyssal.csvMolecularFunction | http://purl.obolibrary.org/obo/GO_0030145, http://purl.obolibrary.org/obo/GO_0050897, http://purl.obolibrary.org/obo/GO_0005507, http://purl.obolibrary.org/obo/GO_0008199, http://purl.obolibrary.org/obo/GO_0005506, http://purl.obolibrary.org/obo/GO_0030151, http://purl.obolibrary.org/obo/GO_0008198, http://purl.obolibrary.org/obo/GO_0016151, http://purl.obolibrary.org/obo/GO_0008270
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvMolecularFunction | http://purl.obolibrary.org/obo/GO_0008199, http://purl.obolibrary.org/obo/GO_0008270, http://purl.obolibrary.org/obo/GO_0016151, http://purl.obolibrary.org/obo/GO_0005507, http://purl.obolibrary.org/obo/GO_0005506, http://purl.obolibrary.org/obo/GO_0030151, http://purl.obolibrary.org/obo/GO_0030145, http://purl.obolibrary.org/obo/GO_0050897, http://purl.obolibrary.org/obo/GO_0008198
```

# 31.01.18

created in folder ``query_for_data_about_exclusive_and``the script ``annotation_of_data_files.py``

EXTEND the script which currently queries for anything column or csv about an input list (inclusive OR) and does a python filtering step to make it an exclusive AND. For example seach for DEPTH and any subclass of sea ice. 

I'll probably have to make the AND term in a second argument. 

Won't quite work as I first described, I need to instead: do two queries the first one uses a values filtering block on ?value, to get columns/csvs of the desired input annotations, the second time retrieves all the annotations (values of ?value)

I may be able to instead do it in one query if I call the query_property_path_func() twice, the first time as I've been doing to filter ?value in a VALUES block, the second time to just get all the annotation values of ?c. 

try this with a different variable call it ?annotations and return that instead of ?value in the select block. That actually worked. Now I'll need to figure out how to filter the ?annotation column for blank nodes such as 'ub2bL21986C52' and keep only the strings which are purls. I can use the ``column.append(unicodedata.normalize('NFKD', pred.toPython()).encode('ascii','ignore'))`` parsing I figured out in the query_GO script. 

I think the regex filtering is working however my strings are a list of substrings: such as: 'ub2bL21526C72, ub2bL21524C79, http://purl.obolibrary.org/obo/PATO_0001595, http://purl.obolibrary.org/obo/ENVO_01000406, http://purl.obolibrary.org/obo/ENVO_03000071, ub2bL21523C52'

So I'll have to figure out how to seperate the string into individual strings. 

I've  managed to separate them out and filter the non obo purls strings. Next I need to be able to search over the each of these lists of strings and only keep the ones which satisfy an and condition. 
Finished the script.

see
``/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/scripts/query_for_data_about_exclusive_and`` README

Now I'll make all the data fetching scripts write out to csv, so that the outputs are standardized to make my life easier. 

## prep for discussion with Anya:

### semantic data annotation and mobilization model

Discuss how I've used ontology semantics (some of which I created in my lab rotation) to annotate data in a what that make the data machine search-able.

**Questions:**

> "Do we have any data about sea ice and if so can we use semantic annotations to retrieve such data?"

Can semantics be used to refine such a search to questions such as:

> "Do we have any data about the depth of any type of sea ice?" "About the temperature of sea ice.?"

Can a semantic knowledge graph guide scientists toward data which is relevant to a natural process they are studying?

for example:

> What kinds of data could be used to assess the phenomena of ice formation?

My workflow assembles useful and expected data such as: minimum and maximum sea ice depth, sea ice temperature, the degree of illumination of sea ice, sea ice texture, and thickness of snow on sea ice,

Also retrieved are some unexpected but potentially useful data such as: sea water salinity, sea water chlorophyll and areal chlorophyll a concentration, sea water phosphate and nitrate concentrations. 

When assessing the potential of some seawater to freeze, data about the water's salinity valuable as per the relationship between salinity and the freezing point of water. 

Nutrient data to asses the role of nutrient limitation on bloom termination, post sea ice retreat. 

Also potentially valuable to asses such sea water for it's potential to freeze are data about nitrate, phosphate and chlorophyll, as they are indicators of the biotic activities in such seawater which are most likely linked to the extent to which the ice is freezing. This leads to the generation of more hypothesis about relationships between for example sea ice and nutrient concentrations or chlorophyll which can be harvested into the knowledge graph. Examples of which include the occurrence of blooms associated with the melting of sea ice, or the effects of sea ice melting on on water body stratification, which could potentially inhere in the nutrient data. Codifying such relationships into the semantic layer and using that layer to annotate and mobilize data provides a way illuminate the connections between otherwise disparate data sets, for example using nitrate and phosphate data in combination with other data such as temperature, to help report on the potential freezing or melting processes. 

### Connecting GO and ENVO terms

Can we use the semantic layer to get any genomic annotation data about a given set of molecular functions in any type of X environment for example:

> What 'transition metal ion binding' molecular functions are found in marine benthic biomes?

From a preliminary look it appears that in such biomes 'zinc ion binding', and 'iron ion binding' are much more prevalent than the other transition metal ion binding molecular functions.


### biogeochemical cycling


> What types of in interdisciplinary data about the Biogeochemical Silicon Cycle would we expect to access?

1) Genomic data annotated with GO terms about silicate metabolic process, silicate transmembrane transporter activity, silicate transport,

2) concentration of silicate in seawater

3) Data about Particulate Silicon Flux (from the Arctic phytoplankton and particle flux under climate change)


### outlook
This work is timely for as it could help to with the managment of data projects generated by the AWI, and serve to get more knowledge out of existing and future data, both internal and external. For example incorporating existing AWI sea ice, physical oceanography data with NASA and NOAA satellite ice and chlorophyll data. This also ties in well with the UN decade of ocean science for sustainable development 2021-2030, of which we are expecting large data from sensor networks, which Pier is helping to formalized via his work on the standardization of ocean best practices. My work will help prepare for this on slot of coming big data using the awi data case study. I would like to open up and integrate AWI data in a machine readable way using semantics modeled after the work of the MONARCH initiative. I intend to lay the foundation for the creation of a integrated AWI/PANGAEA data collection, such as has been done at the woods hole Biological and Chemical Oceanography Data Management Office.

# 01.02.18

continuing work on [prep discussion with Anya](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log2#prep-for-discussion-with-anya) from yesterday. 

Of the groups within the section I've used the ice_algal_chlorophyll data from the iceflux group, the biogenic_particle_flux from the Arctic phytoplankton and particle flux under climate change section and Nöthig, Eva-Maria's chlorophyll_a

### Fair compliance is data:
AWI data is currently Findable and accessable at a high level for example within Pangaea files. Improvements would be to make the data findable and accessible. Improve Polar data re-usability with the cryo-MIXS extension paper in prep.  Most importantly Interoperability, a formally controlled and machine accessible vocabulary, through ontologies, (ENVO, PATO, PCO, ECOCORE). 

### Anya's work
Harvest her expert knowledge into ontologies to capturing phenomena such as the "wineglass effect" distribution of mesoscale eddies, and the spacial relationships to carbon fluxes and deep sea export. Also link knowledge about the  effects of cyclones, zooplankton migrations, Zooplanton traits (through work on the phenotype and trait ontology PATO). 

From the Sea-ice retreat controls timing of summer plankton blooms in the Eastern Arctic Ocean paper:

>  The challenge remains to generate comprehensive sets of physical, biogeochemical, and higher trophic level observations, which are needed to gain a solid understanding of the present state in order to provide meaningful predictions for Arctic ecosystems under a changing climate.

We could help with the organization of data to such effect. 

# 02.02.18

Working on [Vocamp hackathon](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/Vocamp)

can add a competency question about if the glacial semantics created in an ontology are satisfy domian experts. Example with vocamp hackathon (have contributors in supplement) Say yes overall it does satisfy them and the following knowledge was used...



# 05.02.18

Fill in the gap between rigorous ontology and practical system at pensoft. Pier met them through [Biodiversity Information Standards (TDWG)](https://en.wikipedia.org/wiki/Biodiversity_Information_Standards) collaborative standards. Pier would be will collaborate to bridge their services with OBO. I'd be the bridge knowing both systems. 

[Lyubomir Penev](https://pensoft.net/lyubomir_penev)


# 06.02.18

worked on pensoft/IGNITE application and letter to Prof. Matwin. 

# 07.02.18

finished First draft of email to Prof. Matwin. Working on thesis writing. 

# 08.02.18

for the competency questions of ``Querying exclusive AND annotations`` and ``Querying parts of annotation``

I will making tables of how many results are returned using a full querying vs a partial querying schema, the partial representing a novice or non standard user of the system to simulate how much knowledge you'd retrieve if not acustom or used to the system. 

Here are my notes on how to limit the complete list of querying cases: in ``/kblumberg_masters_thesis/testing/test_annotation_of_data_files/build_datastore_annotations_and_queries/query_annotation_of_data_files_working.rq``

to only a partial set in the ``query_property_path_func_partial(in_var, out_var):`` function in the ``/kblumberg_masters_thesis/datastore/competency_questions/querying_exclusive_AND_annotations/sea_ice/query_for_data_about_exclusive_and.py``


```
   # X in (X)
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom) |
   # X1-Xn in (X1 or X2 or ...)
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:unionOf/rdf:rest*/rdf:first) | 
   # X1-Xn in (X1 and X2 and ...)
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first) |
   # X1-Xn in ((X1 or X2 or ...) and ... )
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:first/owl:unionOf/rdf:rest*/rdf:first) |
   # Y and Z in (X1 and X2 ... and ('any property' some Y and 'any property' some Z))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom) |
   # Y in (X1 and X2 ... and ('any property' some Y))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom) |
   # Y1-Yn in (X1 and X2 ... and ('any property' some (Y1 and Y2 and ... )))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first) |
   # Y1-Yn in (X1 and X2 ... and ('any property' some (Y1 or Y2 or ... )))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom/owl:unionOf/rdf:rest*/rdf:first) |
   # Z in (X1 and X2 ... and ('any property' some (Y1 and Y2 and ... and ('any property' some Z))))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom) |
   #Y in (W and ('any property' some ('any property' some X) and ('any property' some (Y and 'any property' some Z))))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first) | 
   #Z in (W and ('any property' some ('any property' some X) and ('any property' some (Y and 'any property' some Z))))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom) |
   # X1-n in (W1 and W2 ... and 'any property' min N (X1 and X2 ... and  'any property' some (Y1 and Y2 and ... 'any property' some Z)))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:intersectionOf/rdf:rest*/rdf:first/owl:onClass/owl:intersectionOf/rdf:rest*/rdf:first) |
   # Y1-n in (W1 and W2 ... and 'any property' min N (X1 and X2 ... and  'any property' some (Y1 and Y2 and ... 'any property' some Z)))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:intersectionOf/rdf:rest*/rdf:first/owl:onClass/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first) |
   # Z in (W1 and W2 ... and 'any property' min N (X1 and X2 ... and  'any property' some (Y1 and Y2 and ... 'any property' some Z)))
   (rdf:type/owl:equivalentClass/owl:intersectionOf/rdf:rest/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:intersectionOf/rdf:rest*/rdf:first/owl:onClass/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom/owl:intersectionOf/rdf:rest*/rdf:first/owl:someValuesFrom)
```


I'm going to remove the or (unionOf) cases.

Remove cases: 2, 4, 5 , 8 , remove 9-end 

keep:1, 3, 6, 7 

This is a pretty extreme trimming but I'm hoping it will illustrate the point about needing consistent annotation patterns. If too extreme I'll add cases 5 and 9 back in. 

I notice I have the issue in the ``/kblumberg_masters_thesis/datastore/scripts/query_for_data_about_exclusive_and/query_for_data_about_exclusive_and.py`` script that the way I'm using group_concat and select distinct it returns the same data multiple times. I need to fix this and maybe check the parts script as well. 


# 09.02.18

fixed the bug now generating the figure. For same topic as above. 

Make 3 querying cases basic intermediate advanced

querying cases included int the 3 levels:

basic 1,2,3, 6

intermediate: 1, 2, 3, 6, 7, 9

advanced: all

possible test query cases:

```
sea ice depth

sea ice temperature 

snow thickness

sea water chlorophyll a

marine current velocity

concentration of chlorophyll a

microbial community species diversity
```


save marine water body depth for the parts questions. 


if basic and intermediate are too similar based on query case 6

could remove that query case and add another case:

centrally registered identifier manufactured product

or an example: bacteria or archaea. 

used this [page for latex figures help](https://www.latex-tutorial.com/tutorials/figures/)

also the last answer from [this page](https://stackoverflow.com/questions/9434536/how-do-i-make-a-reference-to-a-figure-in-markdown-using-pandoc#10253949) helped out and [this one for the h t b !](http://www.andy-roberts.net/writing/latex/floats_figures_captions)

change the OR statemnts:

make intermedate become advanced additionally give it the case for sea ice and depth

make basic be intermediate

have basic by only 1,2,3

add the case for bacteria and archaea. to ensure basic gets one. 

```
basic: 1,2,3
intermediate: 1,2,3,6
advanced: 1,2,3,6,7,8,9  
complete: all
```

```
Bacteria and Archaea

concentration of chlorophyll a

marine current velocity

microbial community species diversity

sea ice depth

sea ice temperature 

sea water chlorophyll a

snow thickness
```


# 10.02.18

for querying_parts_of_annotation evaluation of competency question  ``/kblumberg_masters_thesis/datastore/competency_questions/querying_parts_of_annotation`` I've found 8 options, which have parts or are parts of terms we have data annotated with. I could either use this as before with the subclasses of exclusive and, to calculate how experienced the querying level needs to be to access these things. 

I could maybe come up with a different way to use these, to answer a different competency question relating directly to parts of things. Maybe if I can think of a clever question for this. 

Can use the ``query_for_classes_linked_by_input_classes_and_input_properties`` scripts to do a dummy PCA, addressing a question which is something like: "using ... how feasibly can disperate data be integrated to perform an ecological analysis."

or can phrase it:

"How feasible is the combination of disperate data, which are interconnected via annotation with ontology terms?"

"How feasible is it to combine and mobilze disperate data, interconnected via annotation with ontology terms, to perform an ecological analysis? GO with something like this, and use the data retrieved from the ``classes_related_by_ENVO_01000950_classes_and_RO_0000057_properties.csv``, (stuff which participates in a water ice formation process) example detailed toward the end of the ``Can a semantic knowledge graph guide scientists toward data which is relevant to a natural process they are
studying?`` section. I could use the outputs of, retrieveing all the data which is about something that participates in a sea ice formation process. Merge the columns together and  break the rows into 2 groups. (like the PCA test example with 2 species and and many factors. Perhaps I can split it on First year ice and second year ice as the 2 things to differentiate using the other columns and do something like a CCA, seeing which parameters have the most influence on splitting it up. Rational is were examining influence of all the different types of data which are sampled in the vicinity of sea ice (were pretending that), and seeing if any of these things linked by the knolwedge graph/particaptes in process script, could correlate with the different ice types. Like for example could nutrient concentrations or cholrophyll or degree of illumination ... explain what kind of ice is there?

setting up the querying parts of annotation competency question part to address querying expertise. 

same difficulty levels as before, (basic, intermediate, advanced, complete)

### parts associated with cases:

'brine channel' http://purl.obolibrary.org/obo/ENVO_03000041

'carbon atom' http://purl.obolibrary.org/obo/CHEBI_27594

'cation' http://purl.obolibrary.org/obo/CHEBI_36916

'centrally registered identifier symbol' http://purl.obolibrary.org/obo/IAO_0000577

'glacier' http://purl.obolibrary.org/obo/ENVO_00000133

'marine biome' http://purl.obolibrary.org/obo/ENVO_00000447

'melt pond' http://purl.obolibrary.org/obo/ENVO_03000040

'ocean' http://purl.obolibrary.org/obo/ENVO_00000015

Figure 2 complete!

moving to PCA's from the output of my connecting go and envo function

``/kblumberg_masters_thesis/datastore/competency_questions/connecting_GO_and_ENVO/``

Using this [dplyr/tidyverse tutorial](https://rpubs.com/bradleyboehmke/data_wrangling) for reference. 

the data output by my sparql function is in wide format. for example:
```
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvSample1MolecularFunctionCount	132377	26827
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvSample2MolecularFunctionCount	162657	32992
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_abyssal.csvSample1MolecularFunctionCount	24968	121192
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_abyssal.csvSample2MolecularFunctionCount	27494	139738
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_abyssal.csvMolecularFunction	 http://purl.obolibrary.org/obo/GO_0016887	 http://purl.obolibrary.org/obo/GO_0005524
file:/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/datastore/build_datastore/molecular_function_bathyal.csvMolecularFunction	 http://purl.obolibrary.org/obo/GO_0005524	 http://purl.obolibrary.org/obo/GO_0016887
```

I want to make it long, so I think I need the tidyr gather() function which 

> takes multiple columns, and gathers them into key-value pairs: it makes “wide” data longer

thanks to [this page](https://stackoverflow.com/questions/27528907/how-to-convert-data-frame-column-from-factor-to-numeric#27528953) for dealing with converting between numeric and factors etc. 


# 11.02.18 

I now have the scripts for doing mf, cc, bp analysis with the go data working and outputing a pcoa. Now try to find if some go terms and their subclasses will differentiate the samples. 

An example:

subclasses of [periplasmic space](http://purl.obolibrary.org/obo/GO_0042597) 

fetches data about this term plus [outer membrane-bounded periplasmic space](http://purl.obolibrary.org/obo/GO_0030288), which differentiate the abyssal and bathyl samples in the PcoA. 


For Biological processes:

transport http://purl.obolibrary.org/obo/GO_0006810
ion transport http://purl.obolibrary.org/obo/GO_0006811
response to stress http://purl.obolibrary.org/obo/GO_0006950

I wasn't able to query for subclasses of due to virtuoso memory error. 

Starting with a PCoA of subclasses of [transport](http://purl.obolibrary.org/obo/GO_0006810), I examined some of the factors which pulled the data more such as: [exocytosis](http://purl.obolibrary.org/obo/GO_0006887), [retrograde transport, endosome to Golgi](http://purl.obolibrary.org/obo/GO_0042147) and [intra-Golgi vesicle-mediated transport](http://purl.obolibrary.org/obo/GO_0006891)

lead me to try a pcoA on subclasses of [vesicle-mediated transport](http://purl.obolibrary.org/obo/GO_0016192)

[ER to Golgi vesicle-mediated transport](http://purl.obolibrary.org/obo/GO_0006888) leading me to try subclasses of [Golgi vesicle transport](http://purl.obolibrary.org/obo/GO_0048193)

*note to get subclasses of transport I had to change the query for subclasses of script to have a where clause ``WHERE {' + '?s rdfs:subClassOf{3}`` to avoid the virtuoso memory error

Rerun these with a large image size to get better quality images ``transport=GO_0006810`` ``vesicle-mediated transport=GO_0016192`` and ``Golgi vesicle transport=GO_0048193`` 


# 12.02.18

query for subclasses of [cell part](http://purl.obolibrary.org/obo/GO_0044464) (I had to break up the query into subClassOf{1} and subClassOf{2} to get it to work) I noticed [endoplasmic reticulum membrane](http://purl.obolibrary.org/obo/GO_0005789) was pulling the pcoa quite a lot, so I want to try



[cytoplasmic part](http://purl.obolibrary.org/obo/GO_0044444) and [endoplasmic reticulum part](http://purl.obolibrary.org/obo/GO_0044432)

### Cleaned version
Frame like this starting from the knowledge derived from the biological proceses that golgi vesicle transport subclasses were differentiating the samples I tried subclases of [cytoplasmic part](http://purl.obolibrary.org/obo/GO_0044444) as they include golgi related terms like [Golgi apparatus] and [endoplasmic reticulum-Golgi intermediate compartment]

From this 1st plot, we notice classes like [signal recognition particle receptor complex](http://purl.obolibrary.org/obo/GO_0005785) have a lot of pull. It is a sublcass of [endoplasmic reticulum part](http://purl.obolibrary.org/obo/GO_0044432) so make a second plot from this.

From second plot try 3rd plot of [endoplasmic reticulum membrane](http://purl.obolibrary.org/obo/GO_0005789) NOPE

seeing [ERMES complex](http://purl.obolibrary.org/obo/GO_0032865) try [mitochondrial membrane part](http://purl.obolibrary.org/obo/GO_0044455)

[Really useful post on latex help with figure doing thesis in latex](https://www.sharelatex.com/blog/2013/08/07/thesis-series-pt3.html)

another post on [how to make figures with multiple image parts using subfigure](https://tex.stackexchange.com/questions/338017/how-to-make-figure-bigger-in-subfigures-with-width#338018)
similar post [here](https://tex.stackexchange.com/questions/119984/subfigures-side-by-side-with-captions#119985)


# 13.02.18

[heibrids data science research school](https://heibrids.mdc-berlin.de/intern/content_page_for.php?a=0300000000000000000000000000000000000270100002001420500)

semantic analysis of content in vue, open calais isn't work at all, try getting a Alchaemy API key to search with, bought out by IBM so it's now Watson, try this post about [getting alchemyapi key](https://stackoverflow.com/questions/37438315/where-to-get-the-alchemyapi-api-key) 2016 so hopefully this still works. [this youtube video on using semantic search in vue](https://www.youtube.com/watch?v=iKuBE-J7JuU)


# 14.02.18

potential figure [extended node map of sea ice formation process](https://www.ebi.ac.uk/ols/ontologies/envo/terms/graph?iri=http://purl.obolibrary.org/obo/ENVO_00002200&&ed=http://purl.obolibrary.org/obo/ENVO_00002200&&http://purl.obolibrary.org/obo/ENVO_03000073&&http://purl.obolibrary.org/obo/ENVO_03000062&&http://purl.obolibrary.org/obo/ENVO_03000044&&&&ed=http://purl.obolibrary.org/obo/ENVO_03000073&&http://purl.obolibrary.org/obo/ENVO_03000062&&http://purl.obolibrary.org/obo/ENVO_03000044&&http://purl.obolibrary.org/obo/ENVO_00002200&&)

Dowload cytoscape, it has an app/plugin [RDFscape](https://www.bioinformatics.org/rdfscape/wiki) which can read rdf files. I'll try this with the envo rdf i've exported. 

I managed to make a csv version of envoPolar. 1) in Protege Export the ontology in ttl format. 2) in ``/home/kai/Desktop/grad_school/marmic/master_thesis/kblumberg_masters_thesis/testing/test_sparql_on_owl`` the test_sparql_on_owl.py script parses the ttl datafile, makes it into ntripple, then queryies to get all triples and exports them as a | delimited file, which can be opened and resaved as a real csv file. 

Now that I have an envo polar csv file I can try doing both the cytoscape analysis and the nodes 5 away in VUE (have to do this on my windows partition). 

I modified the query for query_for_classes_linked_by_input_classes_and_input_properties.py script to take all classes and properties in envoPolar, and used that to make a network to feed into cytoscape (and hopefully VUE). 
work done in ``/kblumberg_masters_thesis/testing/test_sparql_on_owl/subclasses_and_subclasses_queried_directly_from_envo_polar_subset``

[great description of the cytoscape network analyzer results](http://med.bioinf.mpi-inf.mpg.de/netanalyzer/help/2.5.2/index.html#splDist)


# 15.02.18

Got transcriptomic data from David Provont/Matt from [sandy sediment](http://purl.obolibrary.org/obo/ENVO_01000118) and [marine sub-littoral zone](http://purl.obolibrary.org/obo/ENVO_01000126). 

According to wikipedia: In marine biology, the neritic zone, also called coastal waters, the coastal ocean or the sublittoral zone. Envo has [marine neritic benthic zone biome](http://purl.obolibrary.org/obo/ENVO_01000025) which I'll use for the annotation. 


# 17.02.18

implemented the go_envo sparql results filtering using the pandas dataframe in python [see this tutorial on pandas](https://pythonprogramming.net/join-merge-data-analysis-python-pandas-tutorial/) and [this video series](https://www.youtube.com/watch?v=F6kmIpWWEdU)

# 22.02.18

pip show pandas | grep Version
to get python module versions. 


# 02.03.18

[remove Figure # from tables/figures](https://gist.github.com/rwst/1366514)