## Contents

* Problem statement
* Modeling
* App
* Conclusion

## Problem statement

It is notoriously difficult to assess model performance when predicting rare events. Because algorithms attempting to model rare binary outcomes may be better off predicting no event at all, statisticians and data scientists need to make trade-offs between typical performance metrics. For example, many will opt for low precision in favor of high NPV and specificity (see confusion matrix below for visual).

<img src="https://user-images.githubusercontent.com/33128007/63946537-4aea4f00-ca43-11e9-9cce-2a3fc722361f.png" width=500/>

We encountered this problem when designing an algorithm to predict an adverse condition that patients occasionally contract in hospitals as a result of an unsanitary environment. This indicator of patient safety is called Postoperative Pulmonary Embolism or Deep Vein Thrombosis (PSI 12). Luckily for all of us, this is a rare event, with a national prevalence of 3.72 per thousand. However, while this is good news for general health, it is not as good for our modeling purposes. 

To help us design the algorithm, we wanted to get a sense of the robustness of our performance metrics. Ideally, we wanted to know the likelihood of the performance metrics we were reporting, such as sensitivity, specificity, Positive Predicted Value (PPV) and NPV. 

Therefore, we designed an app that provided us with uncertainty intervals for each cell in the confusion matrix, based on a set of simple input values.

## Modeling

The model underpinning this app consists of a Bayesian-flavored Monte Carlo simulation.

It contains the following components.

* A Beta distribution that provides the probability of true positives, true negatives, false negatives and false positives in our population.
    * This Beta distribution takes two parameters, alpha and beta, which signify the number of "successes" and "failures", respectively.
    * This distribution is centered around values of alpha and beta for each pane of the confusion matrix.
    * For example, the distribution of true positives will be centered around the fraction of true positives to false negatives.

    <img src="https://user-images.githubusercontent.com/33128007/63946539-4aea4f00-ca43-11e9-9679-9b0dd338ded7.png" width=250/>


* Each parameter of the Beta distribution has a Poisson prior.
* The Poisson distribution is centered around a mean provided by the input values of alpha and beta.

   <img src="https://user-images.githubusercontent.com/33128007/63946540-4aea4f00-ca43-11e9-8b9a-9d4da4d46475.png" width=250/>

Now that our Beta distribution defined, and pinned by our two Poisson priors, we can start sampling! Our method takes a sample from our two Poisson distributions, feeds them in the Beta distribution, and takes a sample from this distribution. We repeat this process in its entirety for each sample from the Beta distribution, so that the Beta distribution gets re-defined entirely with every draw. We then build a distribution with each of our Beta samples.

    <img src="https://user-images.githubusercontent.com/33128007/63946538-4aea4f00-ca43-11e9-9bd3-2780531b3c5b.png" width=250/>


## Application

As we were designing our algorithm, we found an article with a meta-analysis describing various rates of Positive Predicted Value (PPV) for PSI12 using a different population than the one we were using for our study.

<img src="https://user-images.githubusercontent.com/33128007/64438752-a85f4b00-d096-11e9-97df-9d0547e4590a.PNG" alt = "source: Winters et al, 2016" width=500/>

We plugged national rates and the rates we found from the literature into the app and extrapolated how likely the author was to have found his values.

* Population inputs:
    * PSI 12 has a population size of 65,936 patients.
    * The prevalence for this event is 3.72 per thousand, or a rate of 0.00372.

* Sample inputs from our literature review:
    * True Positives: 62
    * False Positives: 39
    * True Negatives: 41
    * False Negatives: 1400

<img src="https://user-images.githubusercontent.com/33128007/64439007-1572e080-d097-11e9-8acd-fede25d6d7e3.PNG" width=500/>

According to our app, the most likely rates of PPV will be between 0.610 and 0.620. Some of the PPV rates reported by the article are above 0.70 and some below 0.60, which seem unlikely. The most probable rate the article reports is 0.6346, although given our model, there is still a 99% chance that the real PPV is below this rate.

## Conclusion

It seems that none of the rates reported in the paper are likely according to our model. This finding supports the volatile nature of rates for models predicting rare events. The application we designed provides a useful tool to gauge a 95% credible interval in which our rate should be.

As we keep working on our modeling for predicting this event, we will be using this application to assess the robustness of the estimates our model predicts. 

## References

* [Winters et al, 2016](https://www.ncbi.nlm.nih.gov/pubmed/27116111)
