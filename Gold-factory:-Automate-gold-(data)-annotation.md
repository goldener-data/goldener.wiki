Warning: This page is used to plan next development, it can be outdated and should not be considered as code documentation.

# Context

Annotations are keys is the deployment (training) and benchmarking (test) of AI pipelines. The annotation process is always costly and is often a bottleneck in the release of impactful pipelines. These annotation processes are often split in 2 steps: Make the annotation and then review the annotation. Generally, making the 1st annotation is more time consuming than reviewing. In addition, keeping a human in the loop in review is always something advise to not waste compute and time on really badly annotated data.

In this page we define some Goldener features providing new annotations to given samples. We make the assumption that a batch of reference data per class is already available.

# Image (gold) data

##  Annotate from foundation model output

### Specification

Foundation models are powerful but might not be adapted to the constraint of most use case (computing resources or inference time). However, when only focusing on the detection performances, they can demonstrate quite high performances (potentially higher than the final model).

With this feature, Goldener aims to provide a way to sort not annotated data regarding their similarity with the most look alike annotation among the annotations of a class among a batch of reference data.

### Algorithm design prevision

* Input: 
  * ref: the reference data (access images and the associated annotations for the corresponding class)
  * to_annotate: the not annotated data (access images and the associated annotations for the corresponding class)

* Output:
  * Fill out the to_annotate data with the respective fields indicating the new annotations

1. Run the foundational model on the ref data and make sure it detects the existing annotations enough



