# Welcome to the 2023bootcamp wiki!

## _Information and materials will be organized here._

## Basics:
[Install nano](https://github.com/capprogram/2023bootcamp/blob/master/install-nano.md)     
[Git prep](https://github.com/capprogram/2023bootcamp/blob/master/git-prep.md)

## Linux (optional):
[Linux tutorial](https://github.com/capprogram/2023bootcamp/blob/master/linuxtutorial/linux.md)    
Parts I and II of the Linux tutorial are for in-person participants only. Part III applies to anyone. After completing the Linux tutorial, you can make a directory in /afs/cas.unc.edu/users/y/o/yourname/public to hold any boot camp work you complete on a department Linux machine. If your initial disk space allocation runs out, we can arrange additional space, but it's likely to be sufficient. You can work directly on any Linux machine in Hell's Kitchen (the astro computing lab). It's also fine to just work on your laptop, albeit it may be less powerful.
[Linux bonus tracks](https://github.com/capprogram/2017bootcamp-general/blob/master/morelinux.md)

## Plain-Text Editing: 
[vi tutorial](https://github.com/capprogram/2023bootcamp/blob/master/vi.md)     
Even if you prefer nano or emacs or another programming editor, you should learn the basics of vi, because you may sometimes find yourself inadvertently dumped into vi when using git or linux. Note that vi is installed by default for Linux/Mac and comes with Git Bash for Windows (see "Git prep" above under Basics).   
[optional: emacs installation](https://www.gnu.org/software/emacs/download.html)     
Emacs is comparable to nano as just a code editor, but it may be more useful to you down the line -- it has many powerful features after decades of development from the Gnu community. Optionally install emacs for Windows (go into the directory with the latest version and download the appropriate installer) or Mac and run the built-in tutorial in the emacs help menu. (FWIW, your instructor uses emacs.)

## Version Control:
[Git and GitHub tutorial](https://github.com/capprogram/2023bootcamp/blob/master/git-tutorial/00-contents.md) -- NOTE: this tutorial is best done with a partner.

## Python:
* Visit this [Python Basic Data Analysis Tutorial](https://github.com/capprogram/2023bootcamp/blob/master/basic_data_analysis_tutorial/python-data-analysis.md) for instructions on installing Anaconda Python 3 [REQUIRED] and getting started on Python data analysis [as appropriate to your level]
* As appropriate to your level, work on (parts of) this [Python Programming Tutorial](https://github.com/capprogram/2023bootcamp/blob/master/programmingtutorial/README.md).
* As appropriate to your level, complete this [Jupyter Notebook Tutorial](https://github.com/capprogram/2023bootcamp/tree/master/explorejupyternotebooks/README.md) to get a simple introduction to Jupyter notebooks, which we will be using in several Boot Camp tutorials
* Follow along with [these notes on vector math, broadcasting, and vectorizing your code](https://github.com/capprogram/2023bootcamp/tree/master/vectormath/README.md)
* Complete this [Best Practices Tutorial](https://github.com/capprogram/2023bootcamp/tree/master/bestpractices/README.md) to learn how to debug, speed up, and otherwise optimize code -- NOTE: this tutorial is best done in consultation with other Boot Campers and Boot Camp instructors.
* Optionally complete this [Tutorial on Pandas](https://github.com/capprogram/2023bootcamp/tree/master/pandastutorial/README.md), a powerful data analysis and manipulation package

## Basic Statistics:

### Laws of Probability, Probability Distributions, Random Sampling, Uncertainties, and Confidence Intervals
* For background, look at these [slides on basic statistics](https://github.com/capprogram/2023bootcamp/blob/master/BasicStatsI.pdf)     
* Complete this [Monte Carlo Methods tutorial](https://github.com/capprogram/2023bootcamp/blob/master/montecarlomethods/README.md), including examples involving confidence intervals, determining areas, and inverse transform sampling   

### Hypothesis Tests
* Complete this [Tutorial on Hypothesis Tests for Correlations and Distributions](https://github.com/capprogram/2023bootcamp/blob/master/hypothesistests/README.md) including an introduction to Kernel Density Estimation (KDE) as an alternative to histograms

### Fitting Models    
This is a complicated topic (!) and we'll take it one step at a time.
* Study these [slides](https://github.com/capprogram/2023bootcamp/blob/master/BasicStatsIII.pdf) for a broad overview of the three topics in the tutorials.
* For a deeper understanding, first complete this [Tutorial on Interpreting Chi-Squared](https://github.com/capprogram/2023bootcamp/blob/master/interpchi2/README.md), in which you will generate and fit fake data using the parameter-free function y=1/x
* Next complete this [Tutorial on Frequentist Parameter Estimation (a.k.a., Parameter Estimation by Maximum Likelihood Model Fitting)](https://github.com/capprogram/2023bootcamp/blob/master/fitting-basic/README.md), in which you will generate and fit fake data using the function y = slope*x + intercept
* Next complete this [Tutorial on Bayesian Parameter Estimation](https://github.com/capprogram/2023bootcamp/blob/master/fitting-bayesian/README.md), which serves as a counterpoint to the frequentist tutorial above
* Finally, complete this [Frequentist & Bayesian Model Selection Tutorial](https://github.com/capprogram/2023bootcamp/blob/master/modelselection/README.md) to go through an example of how to decide between two different models (in this case, first and second order polynomials) in the frequentist and Bayesian paradigms

* If you just want to do quick and dirty line fitting using frequentist methods, okay, but please be aware of these issues for [Realistic Line Fitting in the Frequentist Paradigm](https://github.com/capprogram/2023bootcamp/blob/master/realistic-frequentist-fitting/README.md)

### Bootstrapping    
* Complete this [Tutorial on Bootstrapping](https://github.com/capprogram/2023bootcamp/blob/master/bootstrapping/README.md)
* Repeated bootstrapping can get computationally demanding -- optionally take a look at this [Un-Tutorial on Multiprocessing](https://github.com/capprogram/2017bootcamp-general/blob/master/multiprocessing.md), which explores how to speed up such an embarrassingly parallel computing task [Warning: not updated from 2017, may contain Python 2.7 code.]  

## Advanced Topics:
### Machine Learning
* If you are interested, check out this tutorial on [Convolutional Neural Networks (CNNs)](https://github.com/capprogram/2023bootcamp/tree/master/CNN).
* Check out [this tutorial](https://github.com/capprogram/2023bootcamp/tree/master/randomforest) on a powerful classification algorithm called random forest. 

### Samplers
* Here is [a tutorial](https://github.com/capprogram/2023bootcamp/tree/master/samplers) on different types of samplers (including MCMC samplers) that you can use in Python. 

### Visualization
* While this bootcamp mainly used matplotlib to create plots, check out [this link](https://towardsdatascience.com/top-6-python-libraries-for-visualization-which-one-to-use-fe43381cd658) that compares the Pros and Cons of various plotting packages that can be used to make plots in Python.