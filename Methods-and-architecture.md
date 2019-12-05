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

This Beta distribution takes two parameters, alpha and beta, which signify the number of "successes" and "failures", respectively. Each of these numbers is centered around values of alpha and beta corresponding to each pane of the confusion matrix. For example, the distribution of true positives will be centered around the fraction of true positives to false negatives.

<img src="https://user-images.githubusercontent.com/33128007/63946539-4aea4f00-ca43-11e9-9679-9b0dd338ded7.png" width=250/>


Further more, each parameter of the Beta distribution has a Poisson prior. The Poisson distribution from which we sample the prior is centered around a mean provided by the input values of alpha or beta.

<img src="https://user-images.githubusercontent.com/33128007/63946540-4aea4f00-ca43-11e9-8b9a-9d4da4d46475.png" width=250/>

Now that our Beta distribution defined, and pinned by our two Poisson priors, we can start sampling! Our method takes a sample from our two Poisson distributions, feeds them in the Beta distribution, and takes a sample from this distribution. We repeat this process in its entirety for each sample from the Beta distribution, so that the Beta distribution gets re-defined entirely with every draw. We then build a distribution with each of our Beta samples.

<img src="https://user-images.githubusercontent.com/33128007/63946538-4aea4f00-ca43-11e9-9bd3-2780531b3c5b.png" width=250/>


##  How it works in practice

###  User input

Users need to input six values:
+ **Population**: this refers to the general population, which is different from the sample population. More details on what this mean in the COMPAS case below.
+ **Prevalence**: this is the prevalence of the condition in the general population, which may be different than the prevalence in the sample you used in your study.
+ The values in the **confusion matrix (true positive, false positive, false negative and true negative)**: these come from the study sample.

<img src="https://user-images.githubusercontent.com/33128007/63946536-4aea4f00-ca43-11e9-91b3-a02c2760f507.png" width=500/>


###  Output

Our app will output:

+ Distributions around the initial values provided
+ Distributions around the values of the augmented confusion matrix
+ Descriptions of each metric's meaning triggered by mouse hover

<img src="https://user-images.githubusercontent.com/33128007/63946542-4aea4f00-ca43-11e9-9678-54939aa09a8f.png" width=500/>

