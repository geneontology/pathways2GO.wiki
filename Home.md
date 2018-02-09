
# Introduction
The code in this repository can be used to migrate knowledge about biological processes from various sources into the Gene Ontology's Causal Activity Model (GO-CAM) framework.  GO-CAMs attempt to capture the linked network of molecular functions, enabled and controlled by gene products, that combine to carry out a biological process.  They are biological pathway models implemented according to the philosophy of and using the core ontologies of the OBO Foundry - primarily the Gene Ontology and the Relation ontology.  The current collection can be accessed via the [Noctua Web application](http://noctua.berkeleybop.org) (see also the [development server](http://noctua-dev.berkeleybop.org)). 

Formally, a GO-CAM is an OWL ontology composed at the level of OWL Individuals defined with Classes from the OBO collection and Relations from the Relation Ontology (see the [owl-model spec](https://github.com/geneontology/minerva/blob/master/specs/owl-model.md)). One of the motivations of the GO-CAM design and OWL implementation is to take advantage of automatic inferences from description logic reasoning.  A simple example would be to compute that if A has_part B then B part_of A based on axioms that describe the meaning of has_part and part_of.  See [an introduction to reasoning on GO-CAMs](https://docs.google.com/presentation/d/1aSr1kguPM9im_SHWGVVDe-7T0PNyvJUnXhMZk54on6Y/edit#slide=id.g26d2fc658b_0_189) for more information.  

# Translation services
There is already a vast amount of information expressed in biological pathway databases.  The code linked here provides ways to convert that knowledge into GO-CAMs. 

## Biopax2GO-CAM
Convert pathways expressed using the BioPAX standard, such as Reactome, to GO-CAMs (Java). [Biopax2GO](https://github.com/goodb/noctua-exchange/)

## GO2GO-CAM
Convert gene ontology annotations into GO-CAMs (python). [pombase2go](https://github.com/dustine32/go-pombase)

## SynGO
Convert [SynGO](https://cncr.nl/projects/syngo) models to GO-CAMs (scala). [syngo2lego](https://github.com/geneontology/syngo2lego)
