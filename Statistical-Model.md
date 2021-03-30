<!--
This is for explaining:
- what is a Bayesian model
- why we are using it
- how it can help us (get speedup of course)
-->
_We're using a so-called **maximum a posteriori (MAP)** estimation which is based on **Bayesian Statistical Model** for further improving the algorithm. This page is to discuss what MAP is and how we implement it into this project._

***
## What is Bayes' Theorem?

Bayes' theorem, named after an English statistician Thomas Bayes, is to describe the probability of an event based on some existing experience, knowledge or conditions. For instance, if someone has a suspected symptom of COVID-19 then combined with local infection rate and the number of people suffering the same symptom we can figure out the probability of him/her getting COVID-19. The following equation describes Bayes' Theorem mathematically.

<p align="center">
<img width="250" alt="portfolio_view" src="https://latex.codecogs.com/gif.latex?\\g^{(2)}(\tau)=\frac{P(B|A)P(A)}{P(B)}">  

=\frac{P(B|A)\cdotP(A)}{P(B)}