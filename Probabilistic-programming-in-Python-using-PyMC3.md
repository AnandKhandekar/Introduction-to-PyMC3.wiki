
***

# [Chris Fonnsbeck's original article](https://peerj.com/articles/cs-55/)
The following are my notes from this original document.

* Probabilistic programming allows for automatic Bayesian inference on user-defined probabilistic models. Recent advances in Markov chain Monte Carlo (MCMC) sampling allow inference on increasingly complex models. This class of MCMC, known as Hamiltonian Monte Carlo, requires gradient information which is often not readily available. 
*  PyMC3 is a new open-source probabilistic programming framework written in Python that uses Theano to compute gradients via automatic differentiation as well as compile probabilistic programs on-the-fly to C for increased speed. Contrary to other probabilistic programming languages, PyMC3 allows model specification directly in Python code.

## **Introduction**
Probabilistic programming (PP) allows for flexible specification and fitting of Bayesian statistical models. It features next-generation Markov chain Monte Carlo (MCMC) sampling algorithms such as the No-U-Turn Sampler (NUTS) (Hoffman & Gelman, 2014), a self-tuning variant of Hamiltonian Monte Carlo (HMC) (Duane et al., 1987).**This class of samplers works well on high dimensional and complex posterior distributions and allows many complex models to be fit without specialized knowledge about fitting algorithms.** 

HMC and NUTS take advantage of gradient information from the likelihood to achieve much faster convergence than traditional sampling methods, especially for larger models. NUTS also has several self-tuning strategies for adaptively setting the tuneable parameters of Hamiltonian Monte Carlo, which means specialized knowledge about how the algorithms work is not required.

this article is a primer on the use of PyMC3 for solving general Bayesian statistical inference and prediction problems. We will first describe **basic PyMC3 usage**, including installation (see dependencies needed for COALB ), **data creation**, **model definition**, **model fitting**, and **posterior analysis**. We will then employ **two case studies** to illustrate how to define and fit more sophisticated models. Finally, we will show how PyMC3 can be extended and discuss more **advanced features**, such as the **Generalized Linear Models (GLM) subpackage**, **custom distributions**, **custom transformations**, and alternative **storage backends.**

## Installation
PyMC3 can be installed using ‘pip‘:
`!pip install arviz==0.6.1
!pip install pymc3==3.8
!pip install Theano==1.0.4`

Note : In COLAB you may have to RESTART RUNTIME after these are installed.
PyMC3 depends on several third-party Python packages which will be automatically installed when installing via pip. The four required dependencies are: **Theano, NumPy, SciPy, and Matplotlib**. To take full advantage of PyMC3, the optional dependencies Pandas and **Patsy** should also be installed.`pip install patsy pandas`



