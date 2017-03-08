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
  * 

My keywords
* average log loss

## probabilistic linear classifiers and online learning algorithms


## key component required for the online learning layer, the online joiner


## trade accuracy for memory and compute time


## tradeoff between training data volume and accuracy
