## Introduction

We present a brief tutorial on how to use `mtag.py`. This tutorial is meant to give some practice in using the `mtag` from the command line, but it is not intended to be comprehensive. It would be helpful take a look at the `mtag`'s available options by navigating to its directory and entering:

    python mtag.py -h

in the command line before beginning reading further.

## Getting Started

You should have already downloaded the `mtag` repository. For simplicity, all commands are executed from the directory including both the `mtag` folder and the input summary statistics, but this is not at all necessary. You can clone the repository with the command:

	git clone https://github.com/omeed-maghzian/mtag.git


### Sample GWAS results and Data Format

Performing MTAG is useful when applied to the summary statistics of multiple GWA studies. The GWAS summary statistics must also be formatted in a way that `mtag` can read. This preprocessing has been done in the sample data used below; all that you need to do is unzip the files in the folder containing the `mtag` directory and you will be able to execute the `mtag` commands below directly.

The sampled summary statistics comes from the GWA studies on (i) Body Mass Index (BMI) by [Locke et. al.](https://www.ncbi.nlm.nih.gov/pubmed/25673413) and (ii) Class 1 Obesity by [Berndt et. al.](https://www.ncbi.nlm.nih.gov/pubmed/23563607) that have both been restricted to SNPs found on chromosome 22. The resulting subset of results can be found [XXX here for BMI](XXX) and [XXX here for obesity](XXX). Note the results from the MTAG analyses are only for illustrative purposes only as the restriction to SNPs on chromosome 22 is only meant to decrease the overall runtime and is otherwise arbitrary.

These sample files are already formatted in the default output accepted by the command line tool. That is, they are whitespace-delimited `.csv` files with the following column names (the specific order is not necessary):

	snpid    chr    bpos    a1    a2    freq    z    pval    n

The following columns are necessary for MTAG to run:

* `snpid` The unique snp identifier, typically an rs number. The multiple summary statistics files are matched together using this column. This is the also the SNP identifier that is passed to `ldsc` when munging the summary statistics and estimating the residual covariance matrix ($\Sigma_{LD}$). Other column names may be passed via the `--snp_name` option. 
* `a1`/`a2`: Alleles observed at the particular locus. `a1` is considered to be the effect allele, which should also be reflected in the signs of the Z-scores. These columns are also passed to the `ldsc` routines. `mtag` also checks and flips the `a1` and `a2` alleles so that they are identical across input files. Other column names may be passed via the `--a1_name` and `--a2_name` options respectively. 
* `freq`: The effect allele frequency (that is, the frequency of `a1`), used to filter rare variants and weight convert MTAG results to unstandardized effect sizes. Other column names may be passed via the `--eaf_name` option.
* `z`: The Z-scores associated with the SNP effect sizes for the GWAS. Along with the sample size column, they are used in virtually every essential step in the `mtag` program. Other column names may be passed with `--z_name` option.
* `n`: The sample size for the associated. Like `z`, they form an essential component of the analysis. Other column names may be passed with the `--n_name` option.

The other columns are not directly used by `mtag.py` but are part of the munging procedure implemented via `ldsc`. Therefore, at minimum, they should be in a format recognized by the `ldsc` [see here](https://github.com/bulik/ldsc/wiki/Heritability-and-Genetic-Correlation) for details. The chromosome number `chr` and base pair position `bpos` of SNPs are also used as reference columns printed in the results files. Other names can be passed with the `--chr_name` and `--bpos_name` options, respectively. 

## Running MTAG with the defaults

Using the MTAGs with the default options implements the following steps:
	1. Read in the input GWAS summary statistics and filter the SNPs by minor allele frequency (MAF) >= 0.01 and sample size $ N >= \frac{2}{3}$ * 90th percentile
	2. Merge the filtered GWAS summary statistics results together, taking the intersection of available SNPs.
	3. Estimate the residual covariance matrices $\Sigma_j$ using the intercept of LD Score regression.
	4. Numerically estimate the genetic covariance matrix $\Omega$.
	5. Perform MTAG using $\hat{ \Omega}$ and $\hat{\Sigma_j}$ and output results. 

 We apply MTAG by simply calling the `mtag.py` script via python, with minimal options:

	python mtag/mtag.py --sumstats GIANT_chr22_BMI.csv,GIANT_chr22_OB.csv \
	                    --out ./tutorial_results_1 

`--out` and `--sumstats` form the necessary options when calling `mtag.py`. Even though `--sumstats` is technically the only option that is required, its use is always recommended for the sake of output clarify and to avoid overwriting your results.

* `--sumstats` should be given a comma-separated list of GWAS summary statistics. The order of the files do not affect the analysis, but do correspond to the index used for the output files. 
* `--out` should be given a string in the form of `[DIR]/[TAG]`, where `[DIR]` is the output directory and `[TAG]` is the prefix attached to all files written by `mtag`. The default is `./mtag_results`

The total runtime should take around 12 minutes. You can download the log file [XXX here XX](XXX path to results from tutorial).

### Reading the log file

Letting `[TAG]` and `[DIR]` be denote the components of the `--out` option above, `mtag` should have produced five files in your current directory:

* `[TAG].log` timestamps the different steps taken by `mtag.py`.
* `[TAG]_sigma_hat.csv` stores the estimated residual covariance matrix.
* `[TAG]_omega_hat.csv` stores the estimated genetic covariance matrix.
* `[TAG]_phenotype_1.csv` and `[TAG]_phenotype_2.csv` are results files corresponding to the MTAG-adjusted effect sizes and standard errors corresponding to the BMI and Class 1 obesity summary statistics, respectively. Note that the files are numbered in the order they were presented in the list provided to the `--sumstats` flag.

Opening up `tutorial_results_1_log.`, we see that the header lists all the arguments passed to `mtag.py`. Many will notice that the masthead is based off of those displayed when calling [ldsc](https://github.com/bulik/ldsc).

	<<><><<>><><><><><><><><><><><><><><><><><><><><><><><><><><><>
	<>
	<> MTAG: Multitrait Analysis of GWAS 
	<> Version: 1.0.0
	<> (C) 2017 Omeed Maghzian, Raymond Walters, and Patrick Turley
	<> Harvard University Department of Economics / Broad Institute of MIT and Harvard
	<> GNU General Public License v3
	<><><<>><><><><><><><><><><><><><><><><><><><><><><><><><><><>

	Calling ./mtag.py \
	--ld-ref-panel /var/genetics/MTAG/MTAG_code/mtag/ld_ref_panel/eur_w_ld_chr/ \
	--sumstats GIANT_chr22_BMI.csv,GIANT_chr22_OB.csv \
	--out ./tutorial_results_1 

Most of the generic filters based on sample size, EAF, etc. are implemented through calling `ldsc`'s `munge_sumstats.py` in the local version of `ldsc` contained with the `mtag` repository; users should consult the `ldsc` documentation to understand what is going on under the hood.

Apart from providing time stamps for the estimating the different matrices needed for MTAG, the log file also displays the calculated values of Omega and Sigma along with a summary output of the results:
	
	Summary of MTAG results:
	------------------------
             Phenotype   n (max)       n (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1  GIANT_chr22_BMI.csv  321699.0  228025.583506      30132.0         1.042400         2.734214       1.315779e+07
	2   GIANT_chr22_OB.csv   97386.0   88609.275793      30132.0         1.007236         2.734214       2.333842e+07

	Estimated Omega:
	[[  2.7026e-06   4.1085e-06]
	 [  4.1085e-06   6.2456e-06]]
	Estimated Sigma:
	[[ 0.6119 -0.0127]
	 [-0.0127  0.804 ]]


### Results files


`tutorial_results_1_phenotype_1.csv` provides the MTAG-adjusted effect sizes corresponding to BMI: 

	
	snpid   chr     bpos    a1      a2      z       n       freq    mtag_beta       mtag_se mtag_z  mtag_pval
	rs1000112       22      28273339        G       C       0.676470588235  221365.0        0.9083  0.00486999314239        0.00309418755087        1.5739165976    0.115506732237
	rs1000427       22      36890105        G       A       -0.786885245902 234053.0        0.8917  -0.00235422707989       0.00279670264627        -0.841786695853 0.399907360175
	rs1000470       22      24026845        A       C       -0.809523809524 233638.0        0.1167  -0.00329033184791       0.00271206372422        -1.21322069925  0.225045452258
	rs1000539       22      20202729        A       G       -0.891304347826 210781.0        0.2417  -0.00359974288358       0.00211226745472        -1.70420790016  0.0883422538106
	rs1000815       22      26831077        G       A       2.35135135135   233697.0        0.5     0.00561747360667        0.00172347410478        3.25938961955   0.00111652217976
	rs10009 22      22051709        A       G       1.26315789474   233912.0        0.6167  0.00389140037017        0.00177286832389        2.19497427854   0.0281654428723
	rs1001021       22      26403599        G       A       -0.736842105263 230665.0        0.925   -0.00472475575568       0.00352524671748        -1.34026243674  0.180160039092
	rs1001213       22      34131736        G       A       -0.1875 233538.0        0.925   -0.000825177014571      0.00343759205996        -0.240045066482 0.810295319759
	rs1001223       22      33763247        T       C       1.2     212878.0        0.9667  0.00780237041928        0.00530140635082        1.47175483314   0.141087094502

The first seven columns are copied from the corresponding input file. `mtag_beta` and `mtag_se` provide the unstandardized weights and standard errors, respectively, calculated by `mtag`, yielding the corresponding z-scores `mtag_z` and p-values `mtag_pval`. For standardized results, simply include the `--std_betas`  flag (the p-values are unaffected).

*A word of caution against MTAG with low SNP levels*: Generally, applications of `mtag` with a small final list of SNPs do not guarantee sensible estimates of the requisite covariance matrices and may even lead to runtime errors in `mtag`. The small set of SNPs used here are purely to cut down on computation time; as one can see from some of the output, the impact MTAG has on the results is highly exaggerated .


### Specifying matrix paths 

To avoid repeating lengthy the runtimes of `mtag` when repeating analyses, estimates of $\Omega$ can be passed directly to `mtag` through the `--gencov_path` flag. Likewise, estimates of $\Sigma$ may be directly passed with `--residcov_path`. In both cases, the typical estimation routine is skipped. It is best to manually pass these matrices only when you are confident that they are the likelihood-optimal (or very close to optimal) values for the given set of SNPs used in MTAG. As a result, it is highly recommended to only pass file paths to `--gencov_path` and `--residcov_path` that have been produced from an earlier application of `mtag`.

When rerunning `mtag` with $$ \Omega $$ and $\Sigma$ are user-specified, we find that `mtag`'s runtime is mainly limited by its reading/writing of files (which is unusually small for our example set of summary statistics).

	python mtag/mtag.py  --sumstats GIANT_chr22_BMI.csv,GIANT_chr22_OB.csv \
						 --out ./tutorial_results_1.1 \
						  --n_min 0 \
						  --gencov_path tutorial_results_1_omega_hat.csv \
						  --residcov_path tutorial_results_1_sigma_hat.csv

	Summary of MTAG results:
	------------------------
             Phenotype   n (max)       n (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1  GIANT_chr22_BMI.csv  321699.0  228025.583506      30132.0         1.042400         2.734214       1.315779e+07
	2   GIANT_chr22_OB.csv   97386.0   88609.275793      30132.0         1.007236         2.734214       2.333842e+07

	2017/03/28 09:50:18 PM MTAG complete. Time elapsed: 2.26262497902s
