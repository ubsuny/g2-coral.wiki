<!--
This is for explaining:
- what is a Bayesian model
- why we are using it
- how it can help us (get speedup of course)
-->
_We're using a so-called **maximum a posteriori (MAP)** estimation which is based on **Bayesian Statistical Model** for further improving the algorithm. This page is to discuss what MAP is and how we implement it into this project._

***
## What is Bayes' Theorem?

Bayes' theorem, named after an English statistician Thomas Bayes, is to describe the probability of an event based on some existing experience, knowledge or conditions.[1] For instance, if someone has a suspected symptom of COVID-19 then combining with local infection rate and the number of people suffering the same symptom we can figure out the probability of him/her getting COVID-19. The following equation describes Bayes' Theorem mathematically.

<p align="center">
<img width="200" alt="portfolio_view" src="https://latex.codecogs.com/gif.latex?\\P(A|B)=\frac{P(B|A)P(A)}{P(B)}">  (1)

P(A|B) here represents the probability of event A giving event B as an evidence. While P(B|A) is a likelihood function describing the probability of evidence B if event A is true. P(A) is the prior knowledge that is one's belief about A without taking the evidence into account and P(B) is called a marginal likelihood and can be considered as a normalization factor.

## What is the MAP?
Maximum a posteriori (MAP) estimation _(from Latin so it's not a typo)_ is the mode of the posterior distribution.[2] It can be utilized to estimate data points which are not directly measurable or difficult to acquire in an experiment.[3] In our case, for example, due to low intensity of an incident source, it usually takes a long time to acquire enough photons and has a rather low signal to noise ratio and thus the Bayesian MAP method can help us to "find" more data based on few actual data from measurements.[4] 

## How can we apply it?
In a ![](https://latex.codecogs.com/gif.latex?\\-g^{(2)}) experiment, our goal is to determine the signal ![](https://latex.codecogs.com/gif.latex?\\-y(y_i)) for reconsttruction of ![](https://latex.codecogs.com/gif.latex?\\-g^{(2)}) after getting insufficient number of ![](https://latex.codecogs.com/gif.latex?\\-n(n_i)) which is the number of photons for a time slot i. Following the Bayesian MAP, the posterior probability P(y|n) is defined by:

<p align="center">
<img width="250" alt="portfolio_view" src="https://latex.codecogs.com/gif.latex?\\P(y|n)=\frac{P(n|y)P(y)}{P(n)}">   (2)

To maximaze P(y|n) for finding the mode of the posterior distribution, a possible way is to tune ![](https://latex.codecogs.com/gif.latex?\\-y(y_i)) as parameters which will become time-consuming for large data sets. Hence we create a new set ![](https://latex.codecogs.com/gif.latex?\\-\theta(\theta_i)) and let ![](https://latex.codecogs.com/gif.latex?\\-y_i=y_i(\theta)) to reduce tunable parameters and improve the estimation speed.

Then for P(n|y), complying Poisson distribution:

<p align="center">
<img width="250" alt="portfolio_view" src="https://latex.codecogs.com/gif.latex?\\P(n|y)=\prod_i\frac{y_{i}^{n_i}e^{-y_i}}{n_i!}">  (3)

and for ![](https://latex.codecogs.com/gif.latex?\\-p(y_i(\theta))) which follows a Laplace distribution:

<p align="center">
<img width="250" alt="portfolio_view" src="https://latex.codecogs.com/gif.latex?\\P(y_i(\theta))=\prod_j\frac{e^{-\frac{|\theta_j|}{\sigma_j}}}{2\sigma_j}">  (4)

where ![](https://latex.codecogs.com/gif.latex?\\-\theta_j) is a subset of {![](https://latex.codecogs.com/gif.latex?\\-\theta)}

Once plugging eq (3) and (4) into eq (2) we will find the optimazation objective is:

<p align="center">
<img width="250" alt="portfolio_view" src="https://latex.codecogs.com/gif.latex?\\\sum_i(n_ilog[y_i(\theta)]-y_i(\theta))-\sum_j\lambda_j|\theta_j|">  (5)

where ![](https://latex.codecogs.com/gif.latex?\\-\lambda_j) is a hyperparameter depending on the standard deviation of each parameter ![](https://latex.codecogs.com/gif.latex?\\-\theta_j):![](https://latex.codecogs.com/gif.latex?\\-\sigma_j=\lambda_j^{-1}). Then for a given incident light source, {![](https://latex.codecogs.com/gif.latex?\\-\theta)} needs to be derived and used as parameters to maximaze the posterior distribution eq (5) then the signal data ![](https://latex.codecogs.com/gif.latex?\\-y_i(\theta)) can be acquired.[3]


***
## References
[1] "Bayes' theorem", Wikipedia, https://en.wikipedia.org/wiki/Bayes%27_theorem  
  
[2] S. M. Kay, Fundamentals of statistical signal processing (Prentice Hall PTR, 1993), http://users.isr.ist.utl.pt/~pjcro/temp/Fundamentals%20Of%20Statistical%20Signal%20Processing--Estimation%20Theory-Kay.pdf  
  
[3] Cortes CL, Adhikari S, Ma X, Gray SK (2020) Accelerating quantum optics experiments with statistical learning, https://aip.scitation.org/doi/10.1063/1.5143786  
  
[4] B. Girish, D. Pandey, and H. Ramachandran, EPJ Plus 132, 348 (2017), https://link.springer.com/article/10.1140/epjp/i2017-11610-x