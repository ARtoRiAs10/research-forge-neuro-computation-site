# scikit-bayes: Generative and Hybrid Semi-Naive Bayesian Classifiers in Python

- Paper: [2612.35475](https://arxiv.org/abs/2612.35475v1)
- Authors: Pablo Torrijos, Óscar Alcarria, José A. Gámez, José M. Puerta
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.3740
- Topics: EEG/fMRI Analysis

## Abstract

scikit-bayes provides a range of semi-naive Bayesian network classifiers in Python that conform to the scikit-learn API. They rely on reducing the estimation of all conditionals given attribute parents to Naive Bayes on suitably relabelled data, so that continuous attributes can keep Gaussian conditionals whatever the order. On this basis, scikit-bayes implements the Averaged n-Dependence Estimators (AnDE) of all orders, the Averaged n-Join Estimators (AnJE) that replace their arithmetic mean with a geometric one, the Tree-Augmented Naive Bayes (TAN) and the k-Dependence Bayesian classifier (KDB), each with hybrid versions whose discriminative weights are estimated at up to four levels of specificity. Also included are a Naive Bayes for attributes of mixed types and the discretisation algorithm of Fayyad and Irani. scikit-bayes complies with the scikit-learn test suite for all estimators, is distributed under a BSD-3 licence and is tested on Linux, macOS and Windows. For Naive Bayes, TAN and the AnDE family, the predicted class over 104 datasets agrees with ten other implementations (Java, R, C++ and Python) for over 97% of test instances in the median dataset. As a median, it trains 4 to 51 times faster than seven of these implementations and more than 100 times faster than bayesclass, pyAgrum and pgmpy, and its peak memory stays below 300 MB in 85% of the runs.

## Summary (pipeline, original wording)

- **Problem:** scikit-bayes provides a range of semi-naive Bayesian network classifiers in Python that conform to the scikit-learn API.
- **Method:** They rely on reducing the estimation of all conditionals given attribute parents to Naive Bayes on suitably relabelled data, so that continuous attributes can keep Gaussian conditionals whatever the order.
- **Key result:** scikit-bayes complies with the scikit-learn test suite for all estimators, is distributed under a BSD-3 licence and is tested on Linux, macOS and Windows.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35475v1
- **Key numbers:**
  - 104 reported value — For Naive Bayes, TAN and the AnDE family, the predicted class over 104 datasets agrees with ten other implementations (Java, R, C++ and Python) for over 97% of test instances in the median dataset. (source: https://arxiv.org/abs/2612.35475v1)
  - 97 reported value (%) — For Naive Bayes, TAN and the AnDE family, the predicted class over 104 datasets agrees with ten other implementations (Java, R, C++ and Python) for over 97% of test instances in the median dataset. (source: https://arxiv.org/abs/2612.35475v1)
  - 51 reported value — As a median, it trains 4 to 51 times faster than seven of these implementations and more than 100 times faster than bayesclass, pyAgrum and pgmpy, and its peak memory stays below 300 MB in 85% of the  (source: https://arxiv.org/abs/2612.35475v1)
  - 100 reported value — As a median, it trains 4 to 51 times faster than seven of these implementations and more than 100 times faster than bayesclass, pyAgrum and pgmpy, and its peak memory stays below 300 MB in 85% of the  (source: https://arxiv.org/abs/2612.35475v1)
  - 300 reported value — As a median, it trains 4 to 51 times faster than seven of these implementations and more than 100 times faster than bayesclass, pyAgrum and pgmpy, and its peak memory stays below 300 MB in 85% of the  (source: https://arxiv.org/abs/2612.35475v1)
  - 85 reported value (%) — As a median, it trains 4 to 51 times faster than seven of these implementations and more than 100 times faster than bayesclass, pyAgrum and pgmpy, and its peak memory stays below 300 MB in 85% of the  (source: https://arxiv.org/abs/2612.35475v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: scikit-bayes provides a range of semi-naive Bayesian network classifiers in Python that conform to the scikit-learn API.; They rely on reducing the estimation of all conditionals given attribute parents to Naive Bayes on suitably relabelled data, so that continuous attributes can keep Gaussian conditionals whatever the order.; On this basis, scikit-bayes implements the Averaged n-Dependence Estimators (AnDE) of all orders, the Averaged n-Join Estimators (AnJE) that replace their arithmetic mean with a geometric one, the Tree-Augmented Naive Ba
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
