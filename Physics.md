<!--
This is for explaining the physics of my project:
- a single photon sources
- HBT experiments
- the g2 function
-->

_Background knowledge and physics behind this project_

***


## What is a single photon source?
Distinct from a thermal light source or a coherent laser, a single photon source can emit light with single particles or photons which could be detected.[1] In general, a single photon source is considered as a quantum light source with anti-bunching behaviours, which means there always exists a time interval between two consecutive photons. Therefore, such a special light light is governed by a sub-Poisson distribution, which means the distribution variance is smaller than the mean. 

## Why do we care about a single photon source?
Due to its anti-bunching behaviours, single photon sources have been implemented in a variety of quantum systems.[2-5] For example, with better statistics than a normal laser which comes with a shot noise, it provides lower noise for better optical measurements in Quantum Metrology.[3] And a true single photon source compared to a attenuated laser, contains only one photon in a pulse which can effectively secure the information transfer process in Quantum Key Distribution.[4] Moreover, it also shows promising potential for generating photon pair source in Quantum Computing.[5]


## How can we measure a single photon source?
Based on its anti-bunching nature, the Hanbury Brown and Twiss (HBT) experiment is introduced to learn intensity correlation from the source.[6] The particle-wave duality of an incoming beam results in such correlation effects in intensity which can be detected by correlating several detectors. The experiment setup is shown below:  

<p align="center">
<img width="500" alt="portfolio_view" src="https://github.com/ubsuny/g2-coral/blob/figures/figures/HBT.png">  
<p align="center">Figure 1. HBT experiment setup. The crimson circle represents incident photons passing through a 50:50 beam splitter, abbreviated as BS, which equally splits the incoming beam into two paths. Each path will travel into a photon detector (D1 and D2) and both detectors are time-correlated.

Fig.1 describes how the incident beam gets splitted and measured by a pair of correlated detectors. Those detectors have a high count rate in MHz so that they're are able to record a huge number of photon events in a short time period. By varying the time difference ![](https://latex.codecogs.com/gif.latex?\\-\tau) between those events one can get a second-order correlation function (i.e. ![](https://latex.codecogs.com/gif.latex?\\-g^{(2)}(\tau)) function):

<p align="center">
<img width="250" alt="portfolio_view" src="https://latex.codecogs.com/gif.latex?\\g^{(2)}(\tau)=\frac{<I(t)*I(t+\tau)>}{{<I(t)>}^2}">  

where the intensity ![](https://latex.codecogs.com/gif.latex?\\-I) is proportionate to the number of photons detected. Hence a normalized  ![](https://latex.codecogs.com/gif.latex?\\-g^{(2)}(\tau)) function indicates the probability of a two-photon correlation. In Fig.2 we can see the ![](https://latex.codecogs.com/gif.latex?\\-g^{(2)}) is saturating to one at long time delay for both two sources, which means for the same light source, the time-averaged intensity (for a long time period) remains the same. However, at zero time delay, those two sources have different behaviours: ![](https://latex.codecogs.com/gif.latex?\\-g^{(2)}(0)) goes to zero for a single photon source which represents a zero probability for detecting more than one photon at the same time, that is to say, one pulse can only contain one photon. Additionally, a given source with ![](https://latex.codecogs.com/gif.latex?\\-g^{(2)}(\tau)>g^{(2)}(0)) is considered as an anti-bunching source. By contrast, a coherent laser typically has a constant ![](https://latex.codecogs.com/gif.latex?\\-g^{(2)}(\tau)) equaling to one at all time difference ![](https://latex.codecogs.com/gif.latex?\\-\tau) due to its coherece nature.

<p align="center">
<img width="500" alt="portfolio_view" src="https://github.com/ubsuny/g2-coral/blob/figures/figures/g2simple.png">  
<p align="center">Figure 2. A simple g(2) plot for a coherent laser (blue) and a single photon source (red). The time difference is normalized by its coherence length τ_c.

***
## References
[1] Weisbuch, C. & Winter, B. Quantum Semiconductor Structures(Academic, 1991)  
  
[2] Michler, P. et al. A quantum dot single-photon turnstile device. Science 290,2282-2285 (2000), https://science.sciencemag.org/content/290/5500/2282  
  
[3] Giovannetti, V., Lloyd, S. & Maccone, L. Advances in quantum metrology. Nature Photon 5, 222–229 (2011). https://doi.org/10.1038/nphoton.2011.35  
  
[4] Azuma, K., Tamaki, K. & Munro, W. All-photonic intercity quantum key distribution. Nat Commun 6, 10171 (2015). https://doi.org/10.1038/ncomms10171
  
[5] Langford, N., Ramelow, S., Prevedel, R. et al. Efficient quantum computing using coherent photon conversion. Nature 478, 360–363 (2011). https://doi.org/10.1038/nature10463  
  
[6] R. H. Brown and R. Twiss, Proc. Roy. Soc. London A 243, 291 (1958)
