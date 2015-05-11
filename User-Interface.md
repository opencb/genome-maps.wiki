With [[GenomeMaps | http://bioinfo.cipf.es/apps-beta/genome-maps/beta/ ]] users can navigate through the chromosomes and explore their own biological data in the context of genomic features (genes, transcripts, SNPs, etc.).

If you are using Firefox take into account that you can't use this component when using private window mode. Also, if in your Firefox preferences under privacy tab in the history section, you don't have "Remember history selected" the genome browser won't work well. 

GenomeMaps can be divided in different sections:

1. **Tool bar**, containing functions to configure the visialization, navigate through the genome, zoom and activate and inactivate panels.
2. **Region overview**, a distant representation of the region of interest.
3. **Region in detail**, a close visualization of the region of interest and other relevant information.

![results](../wiki/images/user_interface/genome_browser.png)

#### Tool bar

The Tool bar contains the necessary functions to tune the visualization. The available functions are described in the following table:

| Icon          | Name           | Description  |
| :-----------: |----------------| --------------|
| ![karyotype](../wiki/images/genomebrowser/ocb-icon-karyotype.png) | Karyotype | Activate or inactivate Karyotype view |
| ![chromosome](../wiki/images/genomebrowser/ocb-icon-chromosome.png) | Chromosome | Activate or inactivate Chromosome view |
| ![region](../wiki/images/genomebrowser/ocb-icon-region.png) | Region overview | Activate or inactivate Region overview |
| ![zoom](../wiki/images/genomebrowser/ocb-icon-zoom.png) | Zoom | Zoom in or out. Click on the middle bar to set zoom at the desired level. Click **+** or **-** to slowly increase or decrease the level of zoom. Select **100** to set the zoom at the maximum level (sequence view) or **0** to set the zoom a the farthest view |
| ![window size](../wiki/images/genomebrowser/ocb-icon-ws.png) | Window size | Specify how big must be the detailed region window in bp |
| ![position](../wiki/images/genomebrowser/ocb-icon-region-text.png) | Region box | Specify the region or position to examine. Format: `Chr:Start-End` for regions or `Chr:Position` for positions |
| ![move](../wiki/images/genomebrowser/ocb-icon-move.png) | Move | Move across the region. Use **<** or **>** to move slowly upstream or downstream respectively. Use **<<** or **>>** to move faster. Alternatively, users can use the mouse to move the region by clicking and draging |
| ![collapse](../wiki/images/genomebrowser/ocb-icon-collapse.png) | Collapse/Expand | Collapse or expand tracks to fit contents |

#### Region overview

In this track users can see a distant representation of the region they are exploring. Only genes are shown in this panel. The name of every gene is specified together with the corresponding strand, indicated with the sign **<** for reverse or **>** for forward, and its biotype between brackets. Genes are coloured by biotype.

Dragging and dropping in the _Region overview_ will update the _Region in detail_ panel.

![region overview](../wiki/images/genomebrowser/region_overview.png)

#### Region in detail

This panel contains detailed genetic information for the explored region. An orange vertical stripe indicates the centre of the region. When a variant is clicked in the [Table view](Visualization-tools#genome-browser) the vertical stripe indicates the exact position for this variant. This panel is divided into three different sections or tracks:

1. **Sequence track**, when using high levels of zoom, it shows the genomic sequence where every base is coloured differently, otherwise, it will only show the bp corresponding to the first and the last position showed in the region and the one in the middle. 
2. **Gene track**, shows genes and transcripts in detail. Solid rectangles represent genes which are coloured by biotype. transcripts are drawn below the gene as small rectangles (exons) and lines (introns). Coloured exons represent coding regions.
3. **SNP track**, when using high levels of zoom, it indicates the location of known single nucleotide variants (SNPs), otherwise, it shows a histogram summarising the amount of SNPs in this region.

![region in detail](../wiki/images/genomebrowser/region_detail.png)


#### Citing Genome Maps
Medina I., Salavert F., Sanchez R., de Maria A., Alonso R., Escobar P., Bleda M., Dopazo J. **Genome Maps, a new generation genome browser.** _Nucleic Acids Res. 2013 Jul;41(Web Server issue):W41-6. doi: 10.1093/nar/gkt530_ - [NAR](http://nar.oxfordjournals.org/content/41/W1/W41.long) - [PubMed](http://www.ncbi.nlm.nih.gov/pubmed/23748955) - [Google Scholar](https://scholar.google.co.uk/scholar?q=Genome+Maps%2C+a+new+generation+genome+browser&btnG=&hl=en&as_sdt=0%2C5&as_vis=1)