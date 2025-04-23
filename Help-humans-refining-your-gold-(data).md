Warning: This page is used to plan next development, it can be outdated and should not be considered as code documentation.

# Context

Annotations are keys is the deployment (training) and benchmarking (test) of AI pipelines.
The annotation quality impacts the performance of the pipeline but as well strategic decision.
Thus, making sure that these annotations are consistent among samples is crucial in the success of new release.

During most of high scale projects, the annotation of data is handled by annotation teams composed of people with different skills and experiences. Making sure all these people follow the same rules is really challenging. Applying strict processes involving iterations with periodic reviews is required to achieve high quality results.

At the end, the annotation process is always costly and is often a bottleneck in the release of impactful pipelines.
Optimizing the quality meaning reducing the time to impact, having the right tools to onboard and guide annotation team is key.

In this page we define some Goldener features providing annotation teams to better appreciate the different class to annotate. We make the assumption that a batch of reference data per class is already available.

# Image (gold) data

## Illustrate a class

### Specification

To make annotation, people needs to understand what the presence of a class means in terms aspect/pattern in the image. Depending on the target task, the simple presence of the pattern is not enough to trigger an annotation. In that case, people needs to apply some criteria to make sure the annotation is to be made.

With this feature, Goldener aims to provide some illustration of the class by leveraging a batch of reference data.

### Algorithm design prevision

* Input: 
  * ref: the reference data (access images and the associated annotations for the corresponding class)  
  * roi: mask defining the region of interest of annotations
  * n_smallest_size: int defining the number of images to sample starting from the smallest to biggest annotations
  * n_biggest_size: int defining the number of images to sample starting from the biggest to smallest annotations
  * n_average_size: int defining the number of images to sample starting from the median size among annotations and selecting to the difference then
  * n_closest: int defining the number of images to sample starting from the closest to farthest from the average embedding vector
  * n_farthest: int defining the number of images to sample starting from the farthest to closest from the average embedding vector

* Output:
  * Fill out the ref data with the respective fields indicating annotation selection

1. if annotation at the image level, go directly to 4

2. Filter out annotations outside of the roi location

3. Sample from annotation size:\
  2.1. n_smallest_size > 0: get the indices of the smallest annotations\
  2.2. n_biggest_size > 0: get the indices of the biggest annotations\
  2.3. n_average_size > 0: get the indices of the annotations around the median size

4. Define embedding types depending on ref set annotations:\
   * Image level only: image embedding vector\
   * Pixel level: patch embedding vectors

5. Compute embedding for ref set and update the corresponding fields in the ref set

6. Compute the average embedding vector from all embedding vectors from annotations

7. Sample from distance to average embedding vector:\
  7.1. n_closest > 0: get the image wise indices of the closest embedding vectors\
  7.2. n_biggest_size > 0: get the image indices of the biggest embedding vectors

8. Remove duplicate

9. Modify the corresponding fields in the ref data

## Describe a class

### Specification

Most of annotation campaign starts from providing a specification document about the annotation to be made. This document is illustrated with some example of annotations (see [above](https://github.com/goldener-data/goldener/wiki/Help-humans-refining-your-gold-%28data%29/_edit#illustrate-the-class-from-samples)) and a description of the criteria (aspect, size, location). 

With this feature, Goldener aims to provide a natural language description of a class by leveraging some samples and their annotations.

### Algorithm design prevision


* Input: 
  * ref: the reference data (access images and the associated annotations for the corresponding class)

* Output:
  * Fill out the ref data with the respective fields indicating natural language description

1. If annotation at the image level, go directly to 3

2. If there is a dimensional criteria, generate information about the min or max size to annotate and use a VLM to define where to start and stop measuring

3. For all annotations, if there is an aspect criteria, extract the corresponding zone in the image

4. For all annotations, if there is an aspect criteria, run a vision language model (VLM) to generate a visual description of the annotation

8. For all annotations, if there is an aspect criteria, modify the corresponding fields in the ref data

5. if there is an aspect criteria, run a language model to make a summary from all natural language descriptions

6. Merge the dimensional and aspect criteria descriptions

8. Modify the corresponding fields in the ref data


## Spot annotation mistake

### Specification

During an annotation campaign it is quite easy to select the wrong annotation class while annotating hundreds of images a day. Those mistake will penalize either the training efficiency or the test results analysis.

With this feature, Goldener aims to provide a way to sort newly annotated data regarding their difference with the most look alike annotation among the annotations of the same class among a batch of reference data.

### Algorithm design prevision

* Input: 
  * ref: the reference data (access images and the associated annotations for the corresponding class)
  * to_review: the newly annotated data (access images and the associated annotations for the corresponding class)

* Output:
  * Fill out the to_review data with the respective fields indicating the closest embeddings in the ref

1. Define embedding types depending on ref set annotations:\
   * Image level only: image embedding vector\
   * Pixel level: patch embedding vectors

2. Compute embedding for ref set and update the corresponding fields in the ref set

3. Compute embedding for to_review set and update the corresponding fields in the to_review set

4. Compute similarity search from ref set on every sample of to_review set

5. Modify the corresponding fields in the to_review data

6. Allow to sort images of a given class from the farthest to the closest of reference sample of the same class 


## Propose samples for a label

### Specification

During an annotation campaign, it can both accelerate the process and ensure a better annotation quality if the same people are focusing on the same class annotations. When the dataset are too much imbalance it can as well be a good thing to push for the annotations of new sample of some class.

With this feature, Goldener aims to provide a way to sort not annotated data regarding their similarity with the most look alike annotation among the annotations of a class among a batch of reference data.

### Algorithm design prevision

* Input: 
  * ref: the reference data (access images and the associated annotations for the corresponding class)
  * to_sort: the not annotated data (access images and the associated annotations for the corresponding class)

* Output:
  * Fill out the to_sort data with the respective fields indicating the closest embeddings in the ref

1. Define embedding types depending on ref set annotations:\
   * Image level only: image embedding vector\
   * Pixel level: patch embedding vectors

2. Compute embedding for ref set and update the corresponding fields in the ref set

3. Compute embedding for to_sort set and update the corresponding fields in the to_sort set

4. Compute similarity search from ref set on every sample of to_sort set

5. Modify the corresponding fields in the to_sort data

6. Allow to sort images of a given class from the closest to the farthest of reference sample of the class 






