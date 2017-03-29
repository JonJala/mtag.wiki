
# Special options for MTAG

The `mtag` command line tool allows users to take advantage of several "special cases" of MTAG described in the Online Methods of the corresponding paper. Here, we walk through these options and describe their underpinning assumptions. While all of the options described below tend to speed up the runtime of `mtag`, they will lead to non-optimal, and even misleading, results if they are aggressively misspecified. Please take care that your data approximately fulfills the corresponding assumptions (constant sample size, no sample overlap, etc.) before using any of the flags!

### Sample GWAS results

All application of MTAG discussed below will use two summary statistics that have been specifically formatted for the command line tool (see the *Sample GWAS results and data format* section in [XX introductory tutorial XXX](XXX set link)). To best accommodate the varying conditions of each --flag, we use the main results of a GWAS on educational attainment by [Okbay et al. (2016)](http://www.nature.com/nature/journal/v533/n7604/full/nature17671.html) (EA2) along with a GWAS on educational attainment of individuals in the UK Biobank (UKB). These EA2 and UKB summary statistics can be found [here](XXX EA2 link) and [here](XXX ubk link).

## `--analytic_omega`: Using a closed-form solution to Omega

**Assumes: sample size is constant across SNPs within each summary statistics input file.**

MTAG is typically bottlenecked by the numerical estimation of the genetic covariance matrix Omega. However, as derived in the Online Methods of the MTAG paper, a closed form solution exists for when the sample size is constant within each GWAS. Note that the sample size does not need to be constant *across* GWA studies. In this case, the estimate of Omega has a closed-form solution that can be applied with the`--analytic_omega` flag. 


	python mtag/mtag.py  --sumstats EducAtt_ea2.csv,EducAtt_ukb.csv \
	                     --out ./tutorial_results_2.1 \
	                     --analytic_omega 

Recall that the estimation of Omega for `tutorial_results_1` took around 12 minutes using M=30,000 SNPs. In comparison, the analysis here takes a fraction of a second calculate here for M=790,848 (with 6.1 million SNPs, it takes around 2 seconds). A summary of the results is shown below:
	
	Summary of MTAG results:
	------------------------
	         Phenotype   n (max)       n (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1  EducAtt_ea2.csv  250000.0  134825.458804     790848.0         1.849609         2.505944      443128.511710
	2  EducAtt_ukb.csv   52863.0   52863.000000     790848.0         1.238101         2.504077      333934.182895

	Estimated Omega:
	[[  6.0747e-06   5.0516e-06]
	 [  5.0516e-06   3.9709e-06]]
	Estimated Sigma:
	[[ 1.0662 -0.4085]
	 [-0.4085  1.0282]]

The large difference between the mean and maximum sample size for the EA2 summary statistics signals that the variance in sample size of the SNPs used in MTAG may be too high for this flag to be viable. However, in cases where numerous traits are jointly analyzed with MTAG, the numerical estimation routine of Omega may take a prohibitively long time to terminate, especially with large M. If that is the case, it may make more sense to restrict MTAG to SNPs with approximately equal sample sizes N. The closed-form calculated Omega will also lie closer to the likelihood-maximizing value for the given set of SNPs within this narrowly-defined window.

There are three ways to filter SNPs by imposing a sample size window:
* `--homogNs_frac [F]` restricts the SNPs to those with sample sizes N between (1-F)N_0 and (1+F)N_0, where N_0 is the modal sample size. 
* `--homogNS_frac [D]` restricts the SNPs to those within the D samples from the modal sample size, i.e. N between N_0 - D and N_0 + D.
* For greater flexibility `--n_min` and `--n_max` may jointly used to provide a lower and upper bound of sample sizes for each summary statistics files.

Using a narrow sample size window around the mode, we see that the numerical and analytic calculations of Omega coincide more closely:

	python mtag/mtag.py  --sumstats EducAtt_ea2.csv,EducAtt_ukb.csv \
	                     --out ./tutorial_results_2.1.1 \
	                     --analytic_omega \
	                     --homogNs_dist 1000 

	Summary of MTAG results:
	------------------------
         Phenotype        n (max)       n (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1  EducAtt_ea2.csv  111111.111111  111111.111111     655816.0         1.588058         2.433276      270811.564666
	2  EducAtt_ukb.csv   52863.000000   52863.000000     655816.0         1.229918         2.407114      323524.541315

	Estimated Omega:
	[[  5.6694e-06   5.4028e-06]
	 [  5.4028e-06   3.8065e-06]]
	Estimated Sigma:
	[[ 0.9581 -0.393 ]
	 [-0.393   1.0287]]

	python mtag/mtag.py  --sumstats EducAtt_ea2.csv,EducAtt_ukb.csv \
	                     --out ./tutorial_results_2.1.2 \
	                     --homogNs_dist 1000

	Summary of MTAG results:
------------------------
         Phenotype        n (max)       n (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1  EducAtt_ea2.csv  111111.111111  111111.111111     655816.0         1.588058         2.440428      272162.957453
	2  EducAtt_ukb.csv   52863.000000   52863.000000     655816.0         1.229918         2.440428      331184.215090

	Estimated Omega:
	[[  5.8400e-06   5.0797e-06]
	 [  5.0797e-06   4.4184e-06]]
	Estimated Sigma:
	[[ 0.9581 -0.393 ]
	 [-0.393   1.0287]]

## `--no_overlap` MTAG in the absence of sample overlap

**Assumes: no overlap between any of the cohorts in any pair of GWAS studies fed into `mtag`.**

When there is no sample overlap between any pair of GWAS summary statistics used in `mtag`, we can use the `--no_overlap` flag to automatically set the residual covariance terms(i.e., the off-diagonal terms of Sigma) to 0. As a result, for T summary statistics files, LD score will only run T rather than T(T+1)/2 times. This flag may only lead to relatively significant reductions in time only when T is large and Omega is not estimated numerically. However, this specification of MTAG does not account for correlation in estimation error across traits that is due to bias, which means that the resulting MTAG standard errors should be inflated by the square root of the estimated LD score intercept (Sigma's diagonal terms).   

	python mtag/mtag.py  --sumstats EducAtt_ea2.csv,EducAtt_ukb.csv \
	                     --out ./tutorial_results_2.2 \
	                     --no_overlap \
	                     --homogNs_dist 1000

	------------------------
         Phenotype        n (max)       n (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1  EducAtt_ea2.csv  111111.111111  111111.111111     655816.0         1.588058         1.658284      124380.053655
	2  EducAtt_ukb.csv   52863.000000   52863.000000     655816.0         1.229918         1.200372       46069.597160

	Estimated Omega:
	[[  5.6694e-06   2.7530e-07]
	 [  2.7530e-07   3.8065e-06]]
	Estimated Sigma:
	[[ 0.9581  0.    ]
	 [ 0.      1.0287]]


## `--perfect_gencov`: Different measures of the same trait

**Assumes: the genetic effects produced from the T summary statistics used in MTAG are perfectly correlated with one another, i.e. each GWAS is on different measures of the same "trait".**

When multiple GWA studies are assumed to be on different measures of the same trait, with (possibly) different degrees of measurement error ( XXX example here XXX), the `--perfect_gencov` flag can be used to pin the covariance terms of Omega so that the separate GWAS results are perfectly correlated with one another. There is a decrease in runtime from having to estimate T rather than T(T+1)/2 elements in Omega.

Our set of sample summary statistics appears to fulfill this condition as the individual "traits" we are analyzing both measure the years of education. From the estimates Omega listed above, we can see that the two traits are highly correlated with another, so it is no surprise that our results only marginally change when we pin the genetic effects to be perfectly correlated:

	python mtag/mtag.py  --sumstats EducAtt_ea2.csv,EducAtt_ukb.csv \
	                     --out ./tutorial_results_2.3 \
	                     --homogNs_dist 1000 \
	                     --perfect_gencov

	Summary of MTAG results:
	------------------------
         Phenotype        n (max)       n (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1  EducAtt_ea2.csv  111111.111111  111111.111111     655816.0         1.588058         2.440428      272162.957453
	2  EducAtt_ukb.csv   52863.000000   52863.000000     655816.0         1.229918         2.440428      331184.215090

	Estimated Omega:
	[[  5.8400e-06   5.0797e-06]
	 [  5.0797e-06   4.4184e-06]]
	Estimated Sigma:
	[[ 0.9581 -0.393 ]
	 [-0.393   1.0287]]

## `-equal_h2`: Performing meta-analysis with `mtag`

**Requires: `--perfect_gencov`**
**Assumes: Variation between "traits" is only due to non-genetic factors. All summary statistics files have in MTAG have the same heritability as they considered to be results on the same measure of a single trait.**

If we also specify `--equal_h2` (equal heritability of traits) in addition to `--perfect_gencov` then we are assuming that the multiple input files are GWA studies of the same measure of a single trait. In this case, we can use `mtag` to implement a type of inverse-variance meta-analysis that can handle sample overlap in the GWAS results. As described in the Online Methods section of the accompanying paper, the MTAG effect size estimate becomes:
$$
\hat{ \beta}_{\text{MTAG},j,t} = \mathbf{ \frac{1' Sigma_j^{-1}}{1' \Sigma_j^{-1} 1} \hat{\beta}_j } ,
$$
meaning that it is no longer necessary to estimate Omega.

	python mtag/mtag.py  --sumstats EducAtt_ea2.csv,EducAtt_ukb.csv \
	                     --out ./tutorial_results_2.4 \
	                     --homogNs_dist 1000 \
	                     --perfect_gencov \
	                     --equal_h2 


	Summary of MTAG results:
	------------------------
         Phenotype        n (max)       n (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equivalent N
	1  EducAtt_ea2.csv  111111.111111  111111.111111     655816.0         1.588058          2.43778      271662.530117
	2  EducAtt_ukb.csv   52863.000000   52863.000000     655816.0         1.229918          2.43778      330575.265084
	Omega hat not computed because --equal_h2 was used.

	Estimated Sigma:
	[[ 0.9581 -0.393 ]
	 [-0.393   1.0287]]
	2017/03/28 09:42:51 PM MTAG complete. Time elapsed: 3.0m:36.454144001s

