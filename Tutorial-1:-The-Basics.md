
# Special options for MTAG

The `mtag` command line tool allows users to take advantage of several "special cases" of MTAG described in the Online Methods of the paper. Here, we walk through these options and describe their underlying assumptions. While all of the options described below tend to speed up the runtime of `mtag`, they will lead to non-optimal -- and possibly even misleading -- results if the underlying assumptions do not hold. Please take care that your data approximately satisfies the assumptions (constant sample size, no sample overlap, etc.) before using any of the flags!


All application of MTAG discussed below will use two summary statistics that have been specifically formatted for the command line tool (see the **Sample GWAS results and Data Format** section in [in the first tutorial]( https://github.com/omeed-maghzian/mtag/wiki/Tutorial-1:-The-Basics)). We use the main results of a GWAS on educational attainment by [Okbay et al. (2016)](http://www.nature.com/nature/journal/v533/n7604/full/nature17671.html) (EA2) along with a GWAS on educational attainment of individuals in the UK Biobank (UKB). These EA2 and UKB summary statistics can be found [here](http://ssgac.org/documents/EducAtt_ea2.txt.gz) and [here](http://ssgac.org/documents/EducAtt_ukb.txt.gz).



## `--analytic_omega`: Using a closed-form solution to Omega

**Assumes: sample size is constant across SNPs within each summary statistics input file.**

MTAG is typically bottlenecked by the numerical estimation of the genetic covariance matrix Omega. However, as derived in the Online Methods of the MTAG paper, a closed-form solution exists when the SNP sample size is constant within each GWAS. Note that the SNP sample size does not need to be constant *across* GWA studies. In this case, the estimate of Omega has a closed-form solution that can be applied with the`--analytic_omega` flag. 

	python mtag/mtag.py  \
		--sumstats EducAtt_ea2.txt,EducAtt_ukb.txt \
		--out ./tutorial_results_2.1 \
		--analytic_omega &

Recall that the estimation of Omega for `tutorial_results_1` took around 12 minutes with M=30,000 SNPs. In comparison, the analysis here takes a fraction of a second here with M=790,848 SNPs (it takes around 2 seconds with M=6.1 million SNPs). A summary of the results is shown below:
		
	Summary of MTAG results:
	------------------------
	  Trait             N (max)  N (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equiv. (max) N
	1  EducAtt_ea2.txt  250000   134825    790847       1.735            1.76             258652           
	2  EducAtt_ukb.txt   52863    52863    790847       1.204            1.76             196906           

	Estimated Omega:
	[[  6.075e-06   4.720e-06]
	 [  4.720e-06   3.971e-06]]

	Estimated Sigma:
	[[ 1.066  0.408]
	 [ 0.408  1.028]]

	MTAG complete. Time elapsed: 4.0m:27.1997339725s

The large difference between the mean and maximum sample size for the EA2 summary statistics signals that we don't have constant sample size in the first trait, so the Omega that we obtained does not necessarily maximize the likelihood function. When we compare these results to those produced from numerically computing Omega, we see that the power only slightly improves but that the closed-form estimate of Omega deviates to some extent from the maximum likelihood estimate, especially along the diagonal.

	# Omega estimated numerically

	Summary of MTAG results:
	------------------------
	  Trait             N (max)  N (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equiv. (max) N
	1  EducAtt_ea2.txt  250000   134825    790847       1.735            1.762            259133           
	2  EducAtt_ukb.txt   52863    52863    790847       1.204            1.761            197091           

	Estimated Omega:
	[[  5.886e-06   4.772e-06]
	 [  4.772e-06   4.066e-06]]

	Estimated Sigma:
	[[ 1.066  0.408]
	 [ 0.408  1.028]]

	MTAG complete. Time elapsed: 14.0m:38.0695798397s

When the SNP sample sizes are highly dispersed, we would not have a good sense of how close our closed-form approximation is to the true optimizing value of Omega unless we also estimate the covariance matrix numerically. However, in the presence of large M or a large number of traits T, the numerical estimation routine of Omega may take a prohibitively long time to terminate. If that is the case, it may make more sense to restrict MTAG to SNPs with approximately equal sample sizes. 

There are three ways to filter SNPs by imposing a sample size window:
* `--homogNs_frac [F]` restricts the SNPs to those with sample sizes N between (1-F)N<sub>0</sub> and (1+F)N<sub>0</sub>, where N<sub>0</sub> is the modal sample size. 
* `--homogNS_frac [D]` restricts the SNPs to those within a window of size D from the modal sample size, i.e., N between N<sub>0</sub> - D and N<sub>0</sub> + D.
* For greater flexibility, `--n_min` and `--n_max` can each accept a list of values so that the sample size window [n<sub>min</sub>, n<sub>max</sub>] can vary across traits.

Although the substantive gains in precision are small for our example data, we see that using a narrow sample size window around the mode causes the numerical and analytic calculations of Omega to be identical:

	Summary of MTAG results:
	------------------------
	  Trait             N (max)  N (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equiv. (max) N
	1  EducAtt_ea2.txt  111111   111111    655815       1.657            1.670            113260           
	2  EducAtt_ukb.txt   52863    52863    655815       1.196            1.666            180072           

	Estimated Omega:
	[[  5.669e-06   4.444e-06]
	 [  4.444e-06   3.807e-06]]

	Estimated Sigma:
	[[ 0.958  0.393]
	 [ 0.393  1.029]]

	MTAG complete. Time elapsed: 4.0m:9.3216958046s

Solving Omega numerically:

	python mtag/mtag.py  \
		--sumstats EducAtt_ea2.txt,EducAtt_ukb.txt \
		--out ./tutorial_results_2.1.2 \
		--homogNs_dist 1000 &

	Summary of MTAG results:
	------------------------
	  Trait             N (max)  N (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equiv. (max) N
	1  EducAtt_ea2.txt  111111   111111    655815       1.657            1.670            113260           
	2  EducAtt_ukb.txt   52863    52863    655815       1.196            1.666            180072           

	Estimated Omega:
	[[  5.669e-06   4.444e-06]
	 [  4.444e-06   3.807e-06]]

	Estimated Sigma:
	[[ 0.958  0.393]
	 [ 0.393  1.029]]

	MTAG complete. Time elapsed: 10.0m:26.7511889935s

## `--no_overlap` MTAG in the absence of sample overlap

**Assumes: no overlap between any of the cohorts in any pair of GWAS studies fed into `mtag`.**

When there is no sample overlap between any pair of GWAS summary statistics used in `mtag`, we can use the `--no_overlap` flag to automatically set the residual covariance terms (i.e., the off-diagonal terms of Sigma) to 0. As a result, for T summary statistics files, LD score regression will only need to be run T rather than T(T+1)/2 times. This flag may only lead to significant reductions in time when T is large and Omega is not estimated numerically. This specification of MTAG does not account for correlation in estimation error across traits that is due to bias, which means that the resulting MTAG standard errors should be inflated by the square root of the estimated LD score intercept (Sigma's diagonal terms).   

	python mtag/mtag.py  \
		--sumstats EducAtt_ea2.txt,EducAtt_ukb.txt \
		--out ./tutorial_results_2.2 \
		--no_overlap \
		--homogNs_dist 1000 &

	Summary of MTAG results:
	------------------------
	  Trait             N (max)  N (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equiv. (max) N
	1  EducAtt_ea2.txt  111111   111111    655815       1.657            2.201            202911             
	2  EducAtt_ukb.txt   52863    52863    655815       1.196            2.201            324475             

	Estimated Omega:
	[[  6.721e-06   7.423e-06]
	 [  7.423e-06   8.197e-06]]

	Estimated Sigma:
	[[ 0.958  0.   ]
	 [ 0.     1.029]]



## `--perfect_gencov`: Different measures of the same trait

**Assumes: the T summary statistics used in MTAG are GWAS estimates for traits that are perfectly correlated with one another, i.e., each GWAS is on a different measure of the same "trait".**

When multiple GWA studies are assumed to be on different measures of the same trait, with (possibly) different degrees of measurement error, the `--perfect_gencov` flag can be used to pin down the covariance terms of Omega so that genetic correlations across the separate GWAS traits are assumed to be unity. There is a decrease in runtime from having to estimate T rather than T(T+1)/2 elements in Omega.

Our set of sample summary statistics appears to fulfill this condition as the individual "traits" we are analyzing both measure the years of education. From the estimates of Omega listed above, we can see that the two traits are almost genetically perfectly correlated with another anyway, so it is no surprise that our results only marginally change when we restrict the genetic effects correlation to be 1:

python mtag/mtag.py  \
	--sumstats EducAtt_ea2.txt,EducAtt_ukb.txt \
	--out ./tutorial_results_2.3 \
	--homogNs_dist 1000 \
	--perfect_gencov &

	Summary of MTAG results:
	------------------------
	  Trait             N (max)  N (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equiv. (max) N
	1  EducAtt_ea2.txt  111111   111111    655815       1.657            1.67             113265             
	2  EducAtt_ukb.txt   52863    52863    655815       1.196            1.67             181122             

	Estimated Omega:
	[[  5.666e-06   4.474e-06]
	 [  4.474e-06   3.533e-06]]

	Estimated Sigma:
	[[ 0.958  0.393]
	 [ 0.393  1.029]]

## `-equal_h2`: Performing meta-analysis with `mtag`

**Requires: `--perfect_gencov`**
**Assumes: Variation between "traits" is only due to non-genetic factors. All summary statistics files have in MTAG have the same heritability as they considered to be results on the same measure of a single trait.**

If we also specify `--equal_h2` (equal heritability of traits) in addition to `--perfect_gencov` then we are assuming that the multiple input files are GWA studies of the same measure of a single trait. In this case, we can use `mtag` to implement a type of inverse-variance meta-analysis that can handle sample overlap in the GWAS results. As described in the Online Methods section of the accompanying paper, the MTAG effect size estimator simplifies such that it no longer requires estimating Omega.

	python mtag/mtag.py  \
		--sumstats EducAtt_ea2.txt,EducAtt_ukb.txt \
		--out ./tutorial_results_2.4 \
		--homogNs_dist 1000 \
		--perfect_gencov \
		--equal_h2 &

	Summary of MTAG results:
	------------------------
	  Trait             N (max)  N (mean)  # SNPs used  GWAS mean chi^2  MTAG mean chi^2  GWAS equiv. (max) N
	1  EducAtt_ea2.txt  111111   111111    655815       1.657            1.657            110955           
	2  EducAtt_ukb.txt   52863    52863    655815       1.196            1.657            177428           
	Omega hat not computed because --equal_h2 was used.

	Estimated Sigma:
	[[ 0.958  0.393]
	 [ 0.393  1.029]]

	2017/04/02 12:34:01 AM MTAG complete. Time elapsed: 4.0m:13.9249329567s



