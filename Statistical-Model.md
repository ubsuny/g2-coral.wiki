<!--
This is for explaining:
- what is a Bayesian model
- why we are using it
- how it can help us (get speedup of course)
-->
_We're using a so-called **maximum a posteriori (MAP)** estimation which is based on **Bayesian Statistical Model** for further improving the algorithm. This page is to discuss what MAP is and how we implement it into this project._

***
## What is Bayes' Theorem?

Bayes' theorem, named after an English statistician Thomas Bayes, is to describe the probability of an event based on some existing experience, knowledge or conditions. For instance, if someone has a suspected symptom of COVID-19 then combining with local infection rate and the number of people suffering the same symptom we can figure out the probability of him/her getting COVID-19. The following equation describes Bayes' Theorem mathematically.

<p align="center">
<img width="200" alt="portfolio_view" src="https://latex.codecogs.com/gif.latex?\\P(A|B)=\frac{P(B|A)P(A)}{P(B)}">  

P(A|B) here represents the probability of event A giving event B as an evidence. While P(B|A) is a likelihood function describing the probability of evidence B if event A is true. P(A) is the prior knowledge that is one's belief about A without taking the evidence into account and P(B) is called a marginal likelihood and can be considered as a normalization factor.

## What is the MAP?
Maximum a posteriori (MAP) estimation _(from Latin so it's not a typo)_ is the mode of the posterior distribution. It can be utilized to estimate data points which are not directly measurable or difficult to acquire in an experiment. 

In our case, for example, due to low intensity of an incident source, it usually takes a long time to acquire enough photons and has a rather low signal to noise ratio.