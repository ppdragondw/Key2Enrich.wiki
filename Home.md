## Key2Enrich: An all-in-one R/Bioconductor package for gene list enrichment analysis and pathway visualization

Enrichment analysis is a popular method for analyzing gene sets generated from transcriptomes and proteomics. Here, we developed Key2Enrich, a novel all-in-one R package for gene set enrichment analysis. It combines the whole pipeline of enrichment analysis in one package, provides enrichment function and visualization methods, while it also maps and renders input sample data on relevant pathway graphs. Key2Enrich automatically downloads the pathway graph data, parses the data file, maps and integrates the genes of input data onto the pathway and renders pathway graphs. Currently, Key2Enrich supports three species, including human, mice and rat. Both enrichment analysis and pathway mapping functions can be integrated with other functional annotation tools for large-scale and fully automated analysis pipelines.

![Signicantly enriched KEGG pathways](https://github.com/ppdragondw/dongFile/blob/master/KEGG_barplot.png)

![Map differential expressed genes on KEGG pathway](https://github.com/ppdragondw/dongFile/blob/master/KEGG_mapping1.png)
![Map differential expressed genes on KEGG pathway](https://github.com/ppdragondw/dongFile/blob/master/KEGG_mapping2.png)

![Signicantly enriched Reactome pathways](https://github.com/ppdragondw/dongFile/blob/master/reactome_barplot.png)