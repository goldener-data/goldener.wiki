Warning: This page is used to plan next development, it can be outdated and should not be considered as code documentation.

# Context

Annotations are keys is the deployment (training) and benchmarking (test) of AI pipelines. The annotation process is always costly and is often a bottleneck in the release of impactful pipelines. These annotation processes are often split in 2 steps: Make the annotation and then review the annotation. Generally, making the 1st annotation is more time consuming than reviewing. In addition, keeping a human in the loop in review is always something advise to not waste compute and time on really badly annotated data.

In this page we define some Goldener features providing new annotations to given samples. We make the assumption that a batch of reference data per class is already available.

# Image (gold) data

##  Annotate from foundation model output

### Specification

Foundational models are powerful but might not be adapted to the constraint of most use case (computing resources or inference time). However, when only focusing on the detection performances, they can demonstrate quite high performances (potentially higher than the final model). These can be enough to generate new annotations just based on the class name.

With this feature, Goldener aims to provide a way to directly leverage foundational models to automate the annotation making step.

### Algorithm design prevision

* Input: 
  * ref: the reference data (access images and the associated annotations for the corresponding class)
  * to_annotate: the not annotated data (access images and the associated annotations for the corresponding class)

* Output:
  * Fill out the to_annotate data with the respective fields indicating the new annotations


1. Run the foundational model on the ref data

2. Define the thresholds allowing to detect the annotations in the ref set

3. Run the foundational model on to_annotate data

4. Modify the corresponding fields in the to_annotate data


##  Segment from foundation model output

### Specification

Here we restrict ourselves to foundational model making prediction at the pixel level (image classifiers or vision language models with poor activation maps are excluded).

Foundational models are powerful but sometimes their predictions, even though quite correct, can lack a bit of precision when looking at
the pixel details: 
- they are only providing bounding box annotations 
- or their segmentation skills are not fully adapted to the situation

To fix these imperfection, model specialized in zero-shot segmentation can be use to obtain accurate mask annotations.

With this feature, Goldener aims to provide a way to refine the prediction of a foundational model by applying a zero-shot segmentation model on top of it.

### Algorithm design prevision

* Input: 
  * ref: the reference data (access images and the associated annotations for the corresponding class)
  * to_annotate: the not annotated data (access images and the associated annotations for the corresponding class)

* Output:
  * Fill out the to_annotate data with the respective fields indicating the new annotations


1. Run the foundational model on the ref data

2. Define the thresholds allowing to detect the annotations in the ref set

3. Run the segmentation model from the foundational model output for the ref

4. Select the segmentation output maximizing the overlap with the ref annotations

5. Run the foundational model on the to_annotate data

6. Run the segmentation model from the foundational model output for the to_annotate by using the settings obtained from ref

7. Modify the corresponding fields in the to_annotate data


