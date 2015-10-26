### URL parameters
Genome Maps accepts the following URL parameters:
 * _species_: change the species from human (default) to the given, _species_ accept the following format: hsapiens, mmusculus, drerio, ...
 * _region_: set the region to be opened, the zoom is automatically calculated, the accepted format is _chr:start-end_, ie. 11:101464999-101471853
 * _gene_: fit the given gene name or Ensembl ID in the screen
 * _snp_: move to the SNP position, dbSNP IDs are accepted

##### Some Examples
You can find some links here, keep in mind that parameters above can be combined as shown in some of the examples:

1. Default species is set to human, to open a different organism you can add _species_ parameter:

    http://www.genomemaps.org/?species=mmusculus

2. To move to a specific region in mouse:

    http://www.genomemaps.org/?species=mmusculus&region=11:101464999-101471853

3. This URLs will fit _human_ genes (default species) in the screen, remember you can combine them with _species_:

    http://www.genomemaps.org/?gene=BRCA2

    http://www.genomemaps.org/?gene=ENSG00000236383

4. While this one will open _mouse_ BRAC2 gene:

    http://www.genomemaps.org/?species=mmusculus&gene=BRCA2

5. You can also look for a specific SNP:

    http://www.genomemaps.org/?snp=rs666