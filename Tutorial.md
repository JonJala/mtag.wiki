## Introduction

A brief tutorial on how to use `mtag.py` is provided below using a modified set of summary statistics from [Okbay et. al. (2016)](http://www.nature.com/nature/journal/v533/n7604/full/nature17671.html). This tutorial is meant to give some practical in using the `mtag` from the command line, but it is not intended to be comprehensive. Please also take a look at the `mtag`'s available options by entering:

    python mtag.py -h
on the command line. 

### Sample GWAS results

Performing MTAG requires the use of summary statistics from more than GWAS. To cut down on runtime, we run `mtag.py` for only the Depressive symptoms and neuroticism results from [Okbay et. al. (2016)](http://www.nature.com/ng/journal/vaop/ncurrent/full/ng.3552.html). 

