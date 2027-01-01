# A Gaussian Experiment for Noninteractive Local Privacy

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/gaussian-experiment-local-privacy.html) | [DOI](https://doi.org/10.5281/zenodo.25775765)

Users with independent observations from the same unknown distribution send simultaneous locally private messages. What information is available to the analyst, independently of the statistical task? We prove a finite-sample comparison with a single Gaussian observation of a linear image of the distribution. At any fixed positive total variation tolerance, the squared radius budget of the image and the sum of squared pure privacy budgets are interchangeable up to constants when individual budgets are at most one. The design may use public randomness in both experiments. The comparison holds for arbitrary heterogeneous budgets and transfers the joint law of all reports, hence any subsequent decisions. In one direction, a randomized Fourier representation simulates private channels exactly with bounded expected Gaussian cost. In the other, public Gaussian projections and one private bit per user reproduce a high-dimensional Gaussian shift with dimension-independent error. An inverse gamma multiplier gives logarithmic dependence on inverse error at high precision. For identifying an unknown member of a finite list, we derive a convex program that characterizes the budget at every confidence level up to constants.

Research question: What can a noninteractive local differential privacy (LDP) protocol reveal about the population? Comparing statistical experiments gives a guarantee that applies to every downstream decision based on the reports.

Keywords: local differential privacy, Gaussian experiment, statistical simulation, one-bit communication, heterogeneous privacy
