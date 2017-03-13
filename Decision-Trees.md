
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
  * Choosing a good attribute
* Entropy and information gain
  * Measuring uncertainty
    * Good split if we are more certain about classification after split
      * Deterministic good (all true or all false)
      * Uniform distribution bad
  * Entropy
    * _More uncertainty, more entropy!_
  * Andrew Moore’s Entropy in a nutshell
  * Information Gain
    * Advantage of attribute – decrease in uncertainty
      * Entropy of Y before you split
      * Entropy after split
        * Weight by probability of following each branch, i.e., normalized number of records 
    * Information gain is difference
      * IG(X) = H(Y) - H(Y|X)
* Decision trees with IG
  * Learning decision trees
    * Start from empty decision tree
    * Split on __next best attribute (feature)__
  * Information Gain Example
    * Look at all the information gains...
  * A Decision Stump
  * Base Case One - Don't split a node if all matching records have the same output value
  * Base Case Two - Don't split a node if none of the attributes can create multiple non-empty children
    * No attributes can distinguish
  * Base Cases: An idea

