Warning: This page is used to plan next development, it can be outdated and should not be considered as code documentation.

# Context

Efficient machine learning pipelines are always design by leveraging representative enough training and test data, representative often coming with size.

When no data is available yet in the sense of not being already annotated, the data sampling for annotation is a sensitive process. Random selection is 1 option but it could end up with under representation of some concepts.

When a lot of data is annotated, making sure annotation variability are well split between the train and the test ensure to deploy more robust model are release in production, without relying on trial/error based on multiple seeds.

In this page we define some Goldener features allowing to select data for annotation or to split annotation data between train and test. We make the assumption that a batch of reference data per class is already available.

# Image (gold) data

## Split train and test set

The train and test can be split either by applying a ratio from the full population or by specifying the population required to train the model. During the split, the goal is always to keep the same representativity between both sets. Indeed, training with the same distribution as the test set is like optimizing the performance for the test set (even though you try more to generalize than to overfit).

With this feature, Goldener aims to provide a way to split the training and test set in order to make them share the same distribution for all classes of annotation.

## Algorithm design prevision

* Input:
  * ref: the reference data (access images and the associated annotations for the corresponding class)
  * split: either the ratio or the count of element per class 

* Output:
  * train: A new datastore with only the training data
  * test: A new datastore with only the test data

1. Run a foundational model on the ref data

2. Run a coreset subsampling algorithm to find the most different patches. Remove all the patches of the same image when it is selected.

3. Create the train store from the selected data

4. Create the test store from the remaining data



