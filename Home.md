***
* [Main Features](#main-features)
* [Who is using Genome Maps](#who-is-using-genome-maps)
* [About](#about)
* [How to cite Genome Maps](#how-to-cite-genome-maps)

***

## Welcome to the **Genome Maps** wiki!

[Genome Maps](http://www.genomemaps.org/) is an open source and high-performance HTML5 web-based genome browser. **Genome Maps** allows to browse several genomes and annotations by fetching data from [CellBase](http://wiki.opencb.org/projects/cloud/doku.php?id=cellbase:overview) high-performance REST web services. Custom data (BAMs, VCFs, ...) can also be loaded from remote servers and local disk by using [OpenCGA](https://github.com/opencb/opencga/wiki) server.

Genome Maps has been implemented to be very fast and designed in a modular way. All the web components and visualization technology developed for Genome Maps, and other related projects such as [CellMaps](https://github.com/opencb/cell-maps/wiki), are being developed in [JSorolla](https://github.com/opencb/jsorolla/wiki) JavaScript library. This project implements a JavaScript library for genomic and biological network data visualization and constitute the foundation of Genome Maps.

Genome Maps is written in JavaScript and makes an exhaustive use of the open standards HTML5 and CSS3; also, other open source libraries and technologies are used so Genome Maps runs in all modern web browsers without the installation of any web private technology. To take a quick look visit [Genome Maps](http://www.genomemaps.org/). You can find and cite the paper at Nuc. Acids Res. at http://nar.oxfordjournals.org/content/41/W1/W41.

### Main features
Genome Maps allows a **real-time navigation** through big genomic regions:

![Big genomic region](wiki/images/genome_maps_3.1_init.png)

And also zoom in to feature or nucleotide level detail:

![SNPs and Cosmic mutations](wiki/images/genome_maps_3.1.png)

You can also easily choose among some built-in species and add more tacks with genome annotation from CellBase or even DAS servers, although these are usually to slow.

When OpenCGA is installed custom data files such as BAMs or VCFs can also be loaded from remote or local disk. Data files are first indexed to provide a quick navigation and filtering.

Genome Maps has been designed in a modular way and different components and APIs are provided. This makes very easy to reuse and customize some components. Source code is free and open source.

### Who is using Genome Maps
Genome Maps visualization technology is developed in an external project called [JSorolla](https://github.com/opencb/jsorolla/wiki) to easily be included in other projects. Today there are several projects using Genome Maps technology by importing JSorolla, here at EBI Variation is used in EVA, but also in other projects outside EBI:
* The Genome Browser of ICGC project (https://dcc.icgc.org/search/g)
* Lens PatSeq Explorer (http://www.lens.org/lens/bio/patseqexplorer)
* _Chaetomium thermophilum_ genome at EMBL (http://ct.bork.embl.de/ctbrowser)
* .. may more coming! If you are using please contact me!

### About
Genome Maps project is led by **Ignacio Medina** (imedina@ebi.ac.uk) and begun in the _Bioinformatics and Genomics Department_ led by **Joaquin Dopazo** (jdopazo@cipf.es) at [CIPF](http://www.cipf.es/) (Valencia, Spain). Currently Ignacio Medina is working at [EBI Variation] (http://www.ebi.ac.uk/about/people/justin-paschall) led by **Justin Paschall**.

During these 3 years two people deserve a special mention for their great job done: **Franscisco Salavert** which is the current main developer and **Alejandro de Maria** which was the first developer.

### Citing Genome Maps
Medina I., Salavert F., Sanchez R., de Maria A., Alonso R., Escobar P., Bleda M., Dopazo J. **Genome Maps, a new generation genome browser.** _Nucleic Acids Res. 2013 Jul;41(Web Server issue):W41-6. doi: 10.1093/nar/gkt530_ 

[NAR](http://nar.oxfordjournals.org/content/41/W1/W41.long) - [PubMed](http://www.ncbi.nlm.nih.gov/pubmed/23748955) - [Google Scholar](https://scholar.google.co.uk/scholar?q=Genome+Maps%2C+a+new+generation+genome+browser&btnG=&hl=en&as_sdt=0