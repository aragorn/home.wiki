
* https://en.wikipedia.org/wiki/Decision_tree_learning
* http://www.cs.cmu.edu/~guestrin/Class/10701-S06/Slides/decisiontrees-boosting.pdf

## Decision Trees Boosting

Machine Learning, Carlos Guestrin, Carnegie Mellon University

### Introduction

* Linear Separability, Not linearly separable data
* Addressing non-linearly separable data
  * Option 1, non-linear features
  * Option 2, non-linear classifier
    * decision trees, neural networks, nearest neighbor, ...
      * BTW. Later this semester, we’ll see that these options are not
that different.
* A small dataset: Miles Per Gallon
  * A Decision Stump
    * A decision stump is a machine learning model consisting of a one-level decision tree. That is, it is a decision tree with one internal node (the root) which is immediately connected to the terminal nodes (its leaves).
  * Recursion Step
  * Second level of tree
  * The final tree
  * Classification of a new example
* Characteristics of decision trees
  * Are all decision trees equal?
    * Many represent the same concept, but not all trees will have the same __size__.
  * Learning decision trees is hard!!!
    * NP-complete problem [Hyafil & Rivest ’76]
    * Resort to a greedy heuristic:
      * Start from empty decision tree
      * Split on __next best attribute (feature)__
      * Recurse


