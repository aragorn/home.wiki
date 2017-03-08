Paper - https://research.fb.com/publications/practical-lessons-from-predicting-clicks-on-ads-at-facebook/

## Introduction

* first build a cascade of classifiers. ... focus on the last stage click prediction model of a cascade classifier.
* hybrid model which combines decision trees with logistic regression outperforms.
* the most important thing is to have the right features: those capturing historical information about the user or ad dominate other types of features.

My keywords
* cascade classifier
* decision trees with logistic regression

## Experimental Setup

* Prepared 1) offline training data, 2) partition into training and testing 3) simulate the streaming data for online training and prediction.

### Normalized Entropy(NE) and Calibration

* Normalized Entropy(NE) and calibration as major evaluation metric
* Normalized Cross-Entropy
  * the average log loss per impression divided by what the average log loss per impression would
be if a model predicted the background click through rate (CTR) for every impression
  * the predictive log loss normalized by the entropy of the background CTR. The background CTR is the average empirical CTR of the training data set.
  * Normalized Logarithmic Loss
  * The lower, the better.
    * the closer the background CTR is to either 0 or 1, the easier it is to achieve a better log loss.
  * a component in calculating Relative Information Gain (RIG) 
    * RIG = 1 − NE
* Calibration
  * the ratio of the average estimated CTR and empirical CTR
  * The less the calibration differs from 1, the better the model is.
* Area-Under-ROC (AUC)
  * NE measures the goodness of predictions, AUC measures ranking quality without considering calibration.
  * See \[12\] J. Yi, Y. Chen, J. Li, S. Sett, and T. W. Yan. Predictive model performance: Offline and online evaluations. In KDD, pages 1294–1302, 2013.

My keywords
* average log loss
* Normalized Logarithmic Loss
* relative information gain
* Area-Under-ROC

## Prediction Model Structure

* probabilistic linear classifiers and online learning algorithms
* a hybrid model structure: the concatenation of boosted decision trees and of a probabilistic sparse linear classifier

* Stochastic Gradient Descent (SGD)
  * online learning schemes - Stochastic Gradient Descent (SGD) algorithm applied to sparse linear classifiers.
  * L. Bottou. Online algorithms and stochastic approximations. In D. Saad, editor, Online Learning
and Neural Networks. Cambridge University Press, Cambridge, UK, 1998. revised, oct 2012.

* Bayesian online learning scheme for probit regression (BOPR)
  * compute p(w|y, x) ( _weight vector_ ) and project it back to the closest factorizing Gaussian
approximation of p(w) ( _prior_ ).

* Logistic Regression
  * compare BOPR to an SGD of the likelihood function
  * computing the derivative of the log-likelihood and walk a per-coordinate depending step size in the direction of this gradient

* 

References - \[2\], \[7\]

My keywords
* SGD
* BOPR

### Decision tree feature transforms

* Simple ways
  * For continuous features, a simple trick for learning non-linear transformations is to bin the feature and treat the bin index as a categorical feature.
  * building tuple input features
    * For categorical features, the brute force approach consists in taking the Cartesian product
    * For continuous features, one can do joint binning, using for example a k-d tree

* boosted decision trees
  * follows Gradient Boosting Machine (GBM) \[5\], where the classic L2-TreeBoost algorithm is used.
* boosted decision tree based transformation
  * a supervised feature encoding that converts a real-valued vector into a compact binary-valued vector.
  * a traversal from root node to a leaf node = a rule on certain features
  * Fitting a linear classifier on the binary vector = learning weights for the set of rules
  * Boosted decision trees are trained in a batch manner.
* significant relative improvement of tree feature transformations
  * decrease Normalized Entropy by more more than 3.4% relative to the Normalized Entropy of the model with no tree transforms.
  * the majority of feature engineering experiments only manage to decrease Normalized Entropy by a fraction of a percentage.

**My questions**
  * Could not understand differences between LR+Trees, LR only and Trees only. A typical feature engineering experiment will shave off a couple of tens of a percent of relative NE. Then where the lower NE is the better, why 96.58% NE is so important?
    * A: It sounds like that a feature engineering experiments would decrease NE by around 0.2%.
  * meaning of "bin the feature"
    * A: continuous feature -- transform --> categorical feature

My keywords
* boosted decision trees
* Gradient Boosting Machine

### Data freshness

* the effect of training data freshness on predictive performance
  * train a model on one particular day and test it on consecutive days.
  * NE can be reduced by approximately 1% by going from training weekly to training daily.
    *  worth retraining on a daily basis.

* It may take more than 24 hours to build a boosting model with hundreds of trees from hundreds of millions of instances with a single core cpu.
  * In a practical case, the training can be done within a few hours via sufficient concurrency in a multi-core
machine with large amount of memory for holding the whole training set.

### Online linear classifier

* In order to maximize data freshness.
* several ways of setting learning rates for SGD-based online learning for logistic regression
  * Per-coordinate learning rate : learning rate for feature i at iteration t
    * proposed in \[8\]
  * Per-weight square root learning rate
  * Per-weight learning rate
  * Global learning rate
  * Constant learning rate

* SGD with per-coordinate learning rate achieves the best prediction accuracy
  * with a NE almost 5% lower than when using per weight learning rate, which performs worst.

* BOPR update equation for the mean is most similar to per-coordinate learning rate version of SGD for LR.
  * very similar prediction performance in terms of both NE and also calibration.

* advantages of LR over BOPR
  * model size is half, given that there is only a weight associated to each sparse feature value, rather than a mean and a variance.
  * In terms of computational expense at prediction time, the LR model requires one inner product, while BOPR models needs two inner products.

* One important advantage of BOPR over LR
  * Being a Bayesian formulation, it provides a full predictive distribution over the probability of click.
  * can be used to compute percentiles of the predictive distribution.

My keywords
* 그다지...

## Online Data Joiner

* key component required for the online learning layer, the online joiner
* experimental system that generates real-time training data used to train the linear classifier via online learning.
  * "online joiner"
  * join labels (click/no-click) to training inputs (ad impressions) in an online manner.
  * The online joiner outputs a real-time training data stream to an infrastructure called Scribe \[10\].

* no such thing as a "no click" button the user can press.
  * if the user did not click the ad after a fixed, and sufficiently long period of time after seeing the ad.
  * The length of the waiting time window needs to be tuned carefully.
    * too long
      * delays the real-time training data
      * increases the memory allocated to buffering impressions
    * too short
      * looses some of the clicks
        * "click coverage" = clicks successfully joined to impressions / all clicks



## trade accuracy for memory and compute time


## tradeoff between training data volume and accuracy
