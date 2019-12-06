##  Contents
This page describes the use of our application [http://www.ethics-mathematica.com/](http://www.ethics-mathematica.com) in the context of assessing the fairness of an algorithm. We first describe the theoretical grounding of our app in relation to fairness, before diving into a real-life example.

Here is a list of the main sections of this page:

+ How it works in theory
+ How it works in practice
+ Conclusion


##  How it works in theory

###  Confusion matrix

Data scientists, researchers, biostatisticians and other statistically-oriented professionals often use the matrix pictured below, called a confusion matrix, to compare and validate models that predict binary outcomes. An example of such a model is a predictive algorithm to determine whether a patient tested positive for a disease.

<img src="https://user-images.githubusercontent.com/33128007/63946537-4aea4f00-ca43-11e9-9cce-2a3fc722361f.png" width=500/>

###  Application to ethics

Work by Mitchell et al. suggests the use of an augmented confusion matrix beyond model validation: Mitchell et al. recommend using this matrix to assess algorithmic fairness. The way they do so is by comparing model validation metrics across different groups of a population, such as men vs women or old vs young, to uncover potential biases.

<img src="https://user-images.githubusercontent.com/33128007/63946521-44f46e00-ca43-11e9-9879-a102bf823e4d.png" width=500/>

###  Motivating example

The example we will use throughout this page is a fairness audit of the COMPAS algorithm. COMPAS stands for **C**orrectional **O**ffender **M**anagement **P**rofiling for **A**lternative **S**anctions. It is a tool to help judges, probation and parole officers assess a criminal defendant's likelihood to re-offend, in other words, recidivism.

The newspaper ProPublica conducted an analysis of this algorithm in 2016. They gathered 10,000 criminal records in the state of Florida and compared the rates of predicted recidivism to the actual recidivism rates of defendants. Their groundbreaking analysis showed that COMPAS disproportionately flagged black defendants incorrectly compared to white defendants.

Their analysis compared model validation rates between white and black defendants, and found that rates did not match: 

+ False Negative Rates (FNR) did not match, indicating that some white defendants get chronically misclassified as lower risk
+ False Positive Rates (FPR) did not match, indicating that some black defendants get chronically misclassified as higher risk

In response to this scrutiny, the company behind COMPAS issued a statement claiming that some of the rates between those two groups matched, which meant that their algorithm was fair after all:

+ Positive Predicted Value (PPV) matched across groups, meaning that the relevant individuals in both groups would get accurately classified as higher risk
+ Negative Predicted Value (NPV) matched across groups, meaning that the relevant individuals in both groups would get accurately classified as lower risk


We will conduct our own audit of COMPAS using our application, and compare our findings to ProPublica's and the COMPAS originators.

## How it works in practice

### How certain are we that an algorithm is unfair?

Current applications of the confusion matrix approach to assessing fairness ignore uncertainty of estimates. This has wide ranging implications; for instance, ProPublica may have found that FNR did not match, but if the uncertainty interval of the difference straddles zero, the difference may not be significant. This problem is especially acute in cases that have:

+ Small sample sizes: rates for small sample sizes are inherently more uncertain than for larger sample sizes
+ Low prevalence: it can be especially tricky to assess performance of an algorithm that predicts events with a low prevalence

To remedy this problem, we propose a framework for assessing algorithmic fairness with uncertainty. We capture this framework in a free, automated tool that handles data from any algorithm predicting binary outcomes. The app is built on AWS, and is powered by a Bayesian-flavored Monte Carlo model. We describe the architecture and underlying model in more details in the [Methods and architecture](https://github.com/mathematica-mpr/sampler/wiki/Methods-and-architecture) section of this Wiki.

Below is a summary of the numbers we used with our app. Each column corresponds to the different subgroup we tested, and the rows "sample" and "population" illustrate the values that come from the sample ProPublica used and the ones from the broader U.S. incarcerated population, respectively.

<img src="https://user-images.githubusercontent.com/33128007/63946545-4b82e580-ca43-11e9-90dc-575f89acc94d.png" width=500/>

When we plug these numbers into our application, we get the resulting distributions.
In the graphs below, we circled the metrics of most interest to us, based on the rates that ProPublica and COMPAS reported in their respective claims.

+ [http://www.ethics-mathematica.com/](http://www.ethics-mathematica.com/)

###  Black defendants

<img src="https://user-images.githubusercontent.com/33128007/63946518-44f46e00-ca43-11e9-9110-b96c4c161a8e.png" width=500/>

###  White defendants

<img src="https://user-images.githubusercontent.com/33128007/63946534-4a51b880-ca43-11e9-8469-c1deae1ef417.png" width=500/>


Based on those distributions, we can make statements about the validity of the claims from both parties:

+ FNR
	+ ProPublica suggests white defendants who were actually rearrested were nearly twice as likely to be misclassified as low risk
	+ Our app agrees with this bias (W: 0.371 ; B:0.220), but suggests a less drastic difference than ProPublica claims
+ FPR
	+ ProPublica suggests black defendants who were not actually rearrested were nearly twice as likely to be misclassified as higher risk
	+ Our app agrees with this bias ( W: 0.735 ; B: 0.99), but suggests a less drastic trend
+ PPV & NPV
	+ COMPAS argues that their algorithm satisfied calibration, which is similar to equal PPV and equal NPV
	+ Our app confirms the similarities between the two groups on this metric
		+ PPV (W: 0.690 ; B: 0.616)
		+ NPV (W: 0.384 ; B: 0.336)

##  Conclusion

Our app offers a free, open-source tool to assess fairness in algorithms predicting binary outcomes. Its novel Bayesian flavor enables us to quantify the uncertainty of each estimate.

We welcome feedback and suggestions! If you have any, feel free to use the following channels:

+ [cdelannoy@mathematica-mpr.com](mailto:cdelannoy@mathematica-mpr.com)
+ [mdulieu@mathematica-mpr.com](mailto:mdulieu@mathematica-mpr.com)
+ Github
	+ [Mathematica- mpr /sampler](https://github.com/mathematica-mpr/sampler)
	+ [Mathematica- mpr /sampler-spa](https://github.com/mathematica-mpr/sampler-spa)
	+ [Mathematica- mpr /sampler- api](https://github.com/mathematica-mpr/sampler-api)

##  References	 

+ Fairness in AI
  + [Mitchell et al.](https://arxiv.org/pdf/1811.07867v2.pdf)
  +  [Reflections on Quantitative Fairness](https://shiraamitchell.github.io/fairness)
+ COMPAS study
	+ [ProPublica's main article](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing)
	+ [ProPublica's detailed article](https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm)
	+ [ProPublica's Github](https://github.com/propublica/compas-analysis)
