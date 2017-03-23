## Introduction

A brief tutorial on how to use `mtag.py` is provided below using a modified set of summary statistics from [Okbay et. al. (2016)](http://www.nature.com/nature/journal/v533/n7604/full/nature17671.html). This tutorial is meant to give some practical in using the `mtag` from the command line, but it is not intended to be comprehensive. Please also take a look at the `mtag`'s available options by entering:

    python mtag.py -h
on the command line. 

## Getting Started

You should have already download the `mtag` repo. For simplicity, all comamnds are executed from the directory including both the `mtag.py` and input summary statistics, but this is not at all necessary. You can clone the repo by:

	git clone https://github.com/omeed-maghzian/mtag.git


### Sample GWAS results and Data Format

Performing MTAG requires the use of summary statistics from more than GWAS. To cut down on runtime, we run `mtag.py` on only pruned depressive symptoms and neuroticism GWAS results from [Okbay et. al. (2016)](http://www.nature.com/ng/journal/vaop/ncurrent/full/ng.3552.html). The data files provided below come directly from the data that is publicly available on the SSGAC website. As a result, the sample sizes are not entirely accurate because they are backed out of the standard errors of one significant error, but for illustrative purposes they still work well.

You can download the pruned GWAS results for depressive symptons [here](http://ssgac.org/documents/OA16_pruned_DEP.csv.gz) and for neuroticism [here](http://ssgac.org/documents/OA16_pruned_NEUR.csv.gz).

These files are already formatted in the default ouput accepted by MTAG. That is, they are whitespace-delimited `.csv` files with the following column names (the specific order is not necessary):

	snpid    chr    bpos    a1    a2    freq    z    pval    n

The following columns are necessary for MTAG to run:

* `snpid` The unique snp identifier, typically an rs number. The multiple summary statistics files are matched together using this column. This is the also the SNP identifier that is passed to `ldsc` when munging the summary statistics and estimating the residual covariance matrix ($$\Sigma_{LD}$$). Other column names may be passed via the `--snp_name` option. 
* `a1`/`a2`: Alleles observed at the particular locus. `a1` is considered to be the effect allele, which should also be reflected in the signs of the Z-scores. These columns are also passed to the `ldsc` routines.  In future updates of `mtag` will automatically check that `a1` and `a2` alleles are aligned across input files. Other column names may be passed via the `--a1_name` and `--a2_name` options, respectively. 
* `freq`: The effect allele frequency (that is, the frequency of `a1`), used to filter rare variants and weight convert MTAG results to understandardized effect sizes. Other column names may be passed via the `--eaf_name` option.
* `z`: The Z-scores associatd with the SNP effect sizes for the GWAS. Along with the sample size column, they are used in virtually every main step in the `mtag` program. Other column names may be passed with `--z_name` option.
* `n`: The sample size for the associated. Like `z`, they form an essential component of the analysis. 

The other columns are not directly used by `mtag.py` but are part of the munging procedure implemented via `ldsc`. Therefore, at minimum, they should be in a format recognized by the `ldsc` (see) [here](https://github.com/bulik/ldsc/wiki/Heritability-and-Genetic-Correlation) for details. The chromsome number `chr` and base pair position `bpos` of SNPs are also used as reference columns printed in the results files. Other names can be passed with the `--chr_name` and `--bpos_name` options, respectively. 

## Running MTAG with the defaults

After the `gunzip`ping the files, we can perform MTAG by simply calling the `mtag.py` script via Python, with minimal options:

	python mtag/mtag.py  --sumstats OA16_pruned_DEP.csv,OA16_pruned_NEUR.csv --outdir . --out "tutorial_results_1" --n_min 0

Apart from which `--n_min` option (which we set here sicne our input files are alrady small), `--outdir`, `--out`, and `--sumstats` form the necessary options when calling `mtag.py`. Even though `--sumstats` is technically the only option that is required, it is highly recommended to specify all three of the options below to avoid clutter and folder overwrite.

* `--sumstats` Provides the comma-separated list of GWAS summary statistics. The order of the files do not affect the analysis, but do correspond to the index used for the output files. 
* `--outdir` specifies the output directory to which the results are written. The current directory (`"."`) is also the default of the model.
* `--out` specifies the prefix attached to all MTAG analysis files. The default is `

The total runtime should take around 2-2.5 minutes.


## Reading the log file

Letting `[TAG]`=`tutorial_results_1` denote the argument passed `--out`, MTAG produces five files in your current directory:

* `[TAG].log` timestamps the different steps taken by `mtag.py`.
* `[TAG]_sigma_hat.csv` stores the estimated residual covariance matrix.
* `[TAG]_omega_hat.csv` stores the estimated genetic covariance matrix.
* `[TAG]_phenotype_1.csv` and `[TAG]_phenotype_2.csv` are results files corresponding to the MTAG-adjusted effect sizes and standard errors corresponding to the depressive symptoms and neuroticism summary statistics, respectively. Note that the files are numbered in the order they were presented in the list provided to the command line tool.

Opening up `tutorial_results_log.`, we see that the header lists all the arguments passsed to `mtag.py`. Many will notice that the masthead is based off of those displayed when calling [ldsc](https://github.com/bulik/ldsc)).

	<><><<>><><><><><><><><><><><><><><><><><><><><><><><><><><><>
	<>
	<> MTAG: Multitrait Analysis of GWAS 
	<> Version: 1.0.0
	<> (C) 2017 Omeed Maghzian, Raymond Walters, and Patrick Turley
	<> Harvard Univeristy Department of Economics / Broad Institute of MIT and Harvard
	<> GNU General Public License v3
	<><><<>><><><><><><><><><><><><><><><><><><><><><><><><><><><>
	Calling ./mtag.py \
	--n-min 0 \
	--outdir ./ \
	--ld-ref-panel /var/genetics/MTAG/MTAG_code/mtag/ld_ref_panel/eur_w_ld_chr/ \
	--sumstats OA16_pruned_DEP.csv,OA16_pruned_NEUR.csv \
	--out tutorial_results_1 

Most of the generic  filters based on sample size, EAF, etc. are implemented through calling `ldsc`'s `munge_sumstats.py` in the version of `ldsc` contained with the `mtag` respository; users should consult `ldsc` documentation to understand what is going on under the hood.

Apart from providing time stamps for the estimating the different matrices needed for MTAG, the log file also displays the calculated values of Omega and Sigma along with a summary output of the results:
	
	Summary of MTAG results:
	------------------------
    Phenotype        n (max)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1   OA16_pruned_DEP.csv  111111.111111      79270.0         1.103070         1.116372      125451.386038
	2  OA16_pruned_NEUR.csv  111111.111111      79270.0         1.172817         1.126772       81507.320971
	Estimated Omega:
	[[  2.4854e-06   1.4786e-06]
	 [  1.4786e-06   3.1164e-06]]
	 Estimated Sigma:
	[[ 1.0089  0.4095]
	 [ 0.4095  1.0487]]

** interepreting results XXX **

`tutorial_results_1_phenotype_1.csv` provides the MTAG-adjusted effect sizes corresponding to the depresive symptoms trait: 


	snpid           chr     bpos            a1      a2      z       n       freq    mtag_beta       mtag_se mtag_z  mtag_pval
	rs1548461       7       117567576       T       C       -4.25   62500.0 0.5019  -0.0245512750001        0.00526639787422        -4.66187241954  3.13345423386e-06
	rs430569        1       166506335       A       G       -4.4    40000.0 0.2743  -0.0306602124506        0.00749352484767        -4.09156079066  4.28479590064e-05
	rs2570301       9       8852226 A       G       -4.0    62500.0 0.4963  -0.0206062823106        0.00526650404955        -3.91270606018  9.12676011953e-05
	rs9814423       3       146837929       T       C       5.0     111111.111111   0.472   0.0214957057761 0.0041873696669 5.13346264746   2.84459506172e-07
	rs1888182       1       54967890        T       C       4.5     62500.0 0.416   0.0230784981143 0.0053422898416 4.31996368571   1.56054878866e-05
	rs4278818       18      50692978        T       C       -4.66666666667  111111.111111   0.5168  -0.0198806274689        0.00425992426098        -4.66689693313  3.05782616561e-06
	rs17027874      4       152743678       T       C       4.22222222222   12345.6790123   0.03731 0.146727845481  0.0334089783418 4.39186867613   1.12380574566e-05
	rs76805664      1       9577217 A       G       4.16666666667   6944.44444444   0.02052 0.257006571441  0.0599488415809 4.28709821013   1.81022274339e-05
	rs7254595       19      51872417        A       G       4.125   15625.0 0.08582 0.0732720963387 0.0194686384404 3.76359633792   0.000167487161564

The first seven columns are copied from the corresponding input file. `mtag_beta` and `mtag_se` provide the unstandardized weights and standard errors, respectively, calculated by `mtag`, yielding the corresponding z-scores `mtag_z` and p-values `mtag_pval`. For standardized results, simply include the `--std_betas`  flag.

## Using the closed-form solution to $$Omega$$

If MTAG is run on a large list of sumstats files, then the numerical method used to estimate Omega may take an unreasonably long amount of time. In the condition in all SNPs for a particular trait have a constant sample size, then we can opt to use the closed form solution by including the `--analytic_omega` flag.

	python /var/genetics/MTAG/MTAG_code/mtag/mtag.py  --sumstats OA16_pruned_DEP.csv,OA16_pruned_NEUR.csv --outdir . --out "tutorial_results_2" --n_min 0 --analytic_omega

The estimationg of Omega for `tutorial_results_1` took around 90 seconds. The closed-form solution, on the other hand, takes a fraction of a second calculate (with 6.1 million SNPs, it takes around 2 seconds). However, note how our results are somewhat different for our 

           Phenotype        n (max)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1  OA16_pruned_DEP.csv  111111.111111      79270.0         1.103070         1.098834      106544.784353
	2  OA16_pruned_NEUR.csv  111111.111111      79270.0         1.172817         1.120723       77617.887901
	Estimated Omega:
	[[  2.3023e-05   1.1065e-05]
	 [  1.1065e-05   2.6822e-05]]
	Estimated Sigma:
	[[ 1.0089  0.4095]
	 [ 0.4095  1.0487]]

We can see that the analytic and numerical estimates of Omega differ greatly. The analytic solution to maximum-likelihood Omega is only valid for when the sample is constant across all SNPs; the `--analytic_omega` uses the mean of the sample size in this computation. Therefore, only when is the sample size (nearly) constant across can we be confident that the `--analytic_omega` yields a (nearly) likelihood-maximizing estimate of omega. 

There are two options that allow you filter the sample size based on proximity value:
* `--homogNs_frac [F]` restricts the SNPs to those with sample sizes $N \in [(1-F)N_0, (1+F)N_0]$, where $N_0$ is the modal sample size. 
* `--homogNS_frac [D]` restricts the SNPs to those within the $D$ distance from the modal sample size, i.e. $N \in [N_0 = D, N_0 + D]

Take a strict filtering threshold, we see that the numerical and analytic calculations of Omega coincide

	python /var/genetics/MTAG/MTAG_code/mtag/mtag.py  --sumstats OA16_pruned_DEP.csv,OA16_pruned_NEUR.csv --outdir . --out "tutorial_results_3" --n_min 0 --homogNs_dist 1000

** RESULTS HERE XXX **

	python /var/genetics/MTAG/MTAG_code/mtag/mtag.py  --sumstats OA16_pruned_DEP.csv,OA16_pruned_NEUR.csv --outdir . --out "tutorial_results_4" --n_min 0 --analytic_omega --homogNs_dist 1000
** RESULTS HERE XXX **


*A word of caution against MTAG with low SNP levels*: Generally, using `mtag` with small final list of SNPs does not guarantee sensible estimates for covariance matrices and may even lead to errors in `mtag`. The small set of SNPs used here are purely for runtime purposes; as one can see from some of the output, the impact MTAG has on the results are less than satisfactory.


## Performing a generic meta-analysis 

** XXX still need to get files from Robbee ** 

