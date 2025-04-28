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

To fix these imperfection, model specialized in zero-shot segmentation can be used to obtain accurate mask annotations.

With this feature, Goldener aims to provide a way to refine/augment the prediction of a foundational model by applying a zero-shot segmentation model on top of it. It allows user to achieve more accurate pixel level annotations.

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

6. Run the segmentation model from the foundational model output for the to_annotate data by using the settings obtained from ref

7. Modify the corresponding fields in the to_annotate data


##  Segment from anomaly detection output

### Specification

Here we restrict ourselves to anomaly detection at the pixel level (image level classifiers or vision language models with poor activation maps are excluded).

Anomaly detectors are powerful to identify in images the zones coming from outside the training set distribution. These zones are really interesting because they are highlighting potential blind spots in the current annotated data. However, most of the time the segmentation predictions (pixel level) are quite poor. To fix these imperfection, model specialized in zero-shot segmentation can be used to obtain accurate mask annotations. In addition, an anomaly detection pipeline is not allowing to access the class information. Leveraging reference is then required to provide a full annotation of the data.

With this feature, Goldener aims to provide a way to make annotation proposal based on anomaly detection and zero-shot segmentation model.

### Algorithm design prevision

* Input: 
  * ref: the reference data (access images and the associated annotations for the corresponding class)
  * to_annotate: the not annotated data (access images and the associated annotations for the corresponding class)

* Output:
  * Fill out the to_annotate data with the respective fields indicating the new annotations


1. Train the anomaly detection pipeline from the ref data having no annotation

2. Run anomaly detection pipeline on the annotated data in the ref set

3. Define the thresholds allowing to detect all the annotations in the ref set

4. Run the segmentation model from anomalous patches spotted by the anomaly detector

5. Select the segmentation output maximizing the overlap with the ref annotation

6. Run anomaly detection pipeline on the to_annotated data

7. Run the segmentation model from anomalous patches spotted by the anomaly detector with the settings identified with the ref data

8. Find the closest patch among all annotated ones in the ref set and assign it the class

8. Modify the corresponding fields in the to_annotate data

