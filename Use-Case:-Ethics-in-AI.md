##  Contents
This page describes the use of our application [http://www.ethics-mathematica.com/](http://www.ethics-mathematica.com) in the context of assessing the fairness of an algorithm. We first describe a real case we will use as motivating example, then describe the theoretical grounding of our approach, before diving into how it relates to our application.

Here is a list of the main sections of this page:

+ Background
+ How it works in theory
+ How it works in practice
+ Concluding remarks & next steps


##  Background

###  Confusion matrix

Data scientists, researchers, biostatisticians and other statistically-oriented professionals often use the matrix pictured below, called a confusion matrix. They typically use this matrix to compare and validate models that predict binary outcomes, such as whether a patient tested positive for a disease.

<img src="https://user-images.githubusercontent.com/33128007/63946537-4aea4f00-ca43-11e9-9cce-2a3fc722361f.png" width=500/>

###  Application to ethics

However, work by Mitchell et al. suggests the use of an augmented confusion matrix beyond model validation. Mitchell et al. recommend using this matrix to assess algorithmic fairness. The way they do so is by comparing model validation metrics across different groups of a population, such as men vs women or old vs young, to uncover potential biases.

<img src="https://user-images.githubusercontent.com/33128007/63946521-44f46e00-ca43-11e9-9879-a102bf823e4d.png" width=500/>

###  Motivating example

The example we will use throughout this page is a fairness audit of the COMPAS algorithm. COMPAS stands for **C**orrectional **O**ffender **M**anagement **P**rofiling for **A**lternative **S**anctions. It is a tool to help judges, probation and parole officers assess a criminal defendant's likelihood to re-offend, also called recidivism.

The newspaper ProPublica conducted an analysis of this algorithm in 2016. They gathered 10,000 criminal records in the state of Florida and compared the rates of predicted recidivism to the actual recidivism rates of defendants. Their groundbreaking analysis showed that COMPAS disproportionately incorrectly flagged black defendants compared to white defendants.

Their analysis compared model validation rates between white and black defendants, and found that rates did not match: 

+ False Negative Rates (FNR) did not match, which indicates that some white defendants get chronically misclassified as lower risk
+ False Positive Rates (FPR) did not match, which indicates that some black defendants get chronically misclassified as higher risk

In response to this scrutiny, the company behind COMPAS issued a statement claiming that some of the rates between those two groups matched, which meant that their algorithm was fair after all:

+ Positive Predicted Value (PPV) matched across groups, which meant that the relevant individuals in both groups would get accurately classified as higher risk
+ Negative Predicted Value (NPV) matched across groups, which meant that the relevant individuals in both groups would get accurately classified as lower risk


We will conduct our own audit of COMPAS using our application, and compare our findings to ProPublica's and the COMPAS originators.

## How it works in theory

### How certain are we that an algorithm is unfair?

Current applications of the confusion matrix approach to assessing fairness ignore uncertainty of estimates. This has wide ranging implications; for instance, ProPublica may have found that FNR did not match, but the uncertainty interval of this rate may straddle zero, meaning that we cannot be certain that the actual rate is different. This problem is especially acute in cases that have:
	+ Small sample sizes: rates for small sample sizes are inherently more uncertain than for larger sample sizes
	+ Low prevalence: it can be especially tricky to assess performance of an algorithm that predicts events with a low prevalence

To remedy this problem, we propose a framework for assessing algorithmic fairness with uncertainty. We capture this framework in a free, automated tool that handles data from any algorithm predicting binary outcomes. The app is built on AWS, and is powered by a Bayesian-flavored Monte Carlo model. We describe the architecture and underlying model in more details below.

###  Overview

Our app allows users to input parameters of the typical confusion matrix (true and false positives, and true and false negatives) and receive an augmented distribution matrix with credible intervals for each metric (including the four original rates). 

<img src="https://user-images.githubusercontent.com/33128007/63946544-4b82e580-ca43-11e9-94fe-ae53cc6c9bd0.png" width=500/>

In addition, users are able to add rates for a different subgroup and compare the resulting distributions between subgroups (this feature is still in development).

<p>
</p>

### Architecture

Below is a technical summary of our architecture.

<img src="https://user-images.githubusercontent.com/33128007/63946519-44f46e00-ca43-11e9-99d6-00877e6bcddd.png" width=500/>

<p>
</p>

####  Model(s)

The distributions that we provide come from a Beta distribution that shows the probability of true positives, true negatives, false negatives and false positives in our population.

    * This Beta distribution takes two parameters, alpha and beta, which signify the number of "successes" and "failures", respectively.
    * This distribution is centered around values of alpha and beta for each pane of the confusion matrix.
    * For example, the distribution of true positives will be centered around the fraction of true positives to false negatives.

    <img src="https://user-images.githubusercontent.com/33128007/63946539-4aea4f00-ca43-11e9-9679-9b0dd338ded7.png" width=250/>


* Each parameter of the Beta distribution has a Poisson prior.
* The Poisson distribution is centered around a mean provided by the input values of alpha and beta.

   <img src="https://user-images.githubusercontent.com/33128007/63946540-4aea4f00-ca43-11e9-8b9a-9d4da4d46475.png" width=250/>

Now that our Beta distribution defined, and pinned by our two Poisson priors, we can start sampling! Our method takes a sample from our two Poisson distributions, feeds them in the Beta distribution, and takes a sample from this distribution. We repeat this process in its entirety for each sample from the Beta distribution, so that the Beta distribution gets re-defined entirely with every draw. We then build a distribution with each of our Beta samples.

<img src="https://user-images.githubusercontent.com/33128007/63946538-4aea4f00-ca43-11e9-9bd3-2780531b3c5b.png" width=250/>


##  How it works in practice

###  User input

+ **Population** refers to the general population.
	+ This is not necesarily a sample.
+ **Prevalence** is the prevalence of the condition in the general population.
	+ Similarly to the population, this number can be different than the prevalence in the sample you used in your study.
+ The values in the **confusion matrix (true positive, false positive, false negative and true negative)**
	+ This should come from the sample you used in your study.

<img src="https://user-images.githubusercontent.com/33128007/63946536-4aea4f00-ca43-11e9-91b3-a02c2760f507.png" width=500/>


###  Output

+ Distribution around the initial values provided
+ Description of metric triggered by mouse hover
+ Performance metrics produced by app

<img src="https://user-images.githubusercontent.com/33128007/63946542-4aea4f00-ca43-11e9-9678-54939aa09a8f.png" width=500/>


## Example

###  COMPAS

<img src="https://user-images.githubusercontent.com/33128007/63946545-4b82e580-ca43-11e9-90dc-575f89acc94d.png" width=500/>

###  Try to plug these numbers in the app!

+ [http://www.ethics-mathematica.com/](http://www.ethics-mathematica.com/)

###  Black defendants

<img src="https://user-images.githubusercontent.com/33128007/63946518-44f46e00-ca43-11e9-9110-b96c4c161a8e.png" width=500/>

###  White defendants

<img src="https://user-images.githubusercontent.com/33128007/63946534-4a51b880-ca43-11e9-8469-c1deae1ef417.png" width=500/>

###  Summary

+ FNR
	+ ProPublica suggests white defendants who did get rearrested were nearly twice as likely to be misclassified as low risk
	+ Face validity: app shows bias (W: 0.371 ; B:0.220) but shows a less drastic difference
+ FPR
	+ ProPublica suggests black defendants who did not get rearrested were nearly twice as likely to be misclassified as higher risk
	+ Face validity: app shows bias ( W: 0.735 ; B: 0.99) but shows a less drastic difference
+ PPV
	+ COMPAS argues that their algorithm satisfied calibration, which is similar to equal PPV and equal NPV
	+ Face validity: app confirms the similarities between the two groups on this metric
		+ PPV (W: 0.690 ; B: 0.616)
		+ NPV (W: 0.384 ; B: 0.336)

##  Next steps & conclusion

###  Next steps

+ Application to other topics
+ Storyboard
+ Relaxing distributional assumptions
+ Testing edge cases

###  Conclusion

+ Free, open-source tool for AI ethics
+ Bayesian flavor provides uncertainty estimates
+ Feedback welcome!
	+ [abohl@mathematica-mpr.com](mailto:abohl@mathematica-mpr.com)
	+ Github
		+ [Mathematica- mpr /sampler](https://github.com/mathematica-mpr/sampler)
		+ [Mathematica- mpr /sampler-spa](https://github.com/mathematica-mpr/sampler-spa)
		+ [Mathematica- mpr /sampler- api](https://github.com/mathematica-mpr/sampler-api)
[api](https://github.com/mathematica-mpr/sampler-api)

##  Additional info

###  References	 

+ Fairness in AI
  + [Mitchell et al.](https://arxiv.org/pdf/1811.07867v2.pdf)
  +  [Reflections on Quantitative Fairness](https://shiraamitchell.github.io/fairness)
+ COMPAS study
	+ [ProPublica's main article](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing)
	+ [ProPublica's detailed article](https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm)
	+ [ProPublica's Github](https://github.com/propublica/compas-analysis)
