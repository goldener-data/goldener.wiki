# Context

Annotations are keys is the deployment (training) and benchmarking (test) of AI pipelines.
The annotation quality impacts the performance of the pipeline but as well strategic decision.
Thus, making sure that these annotations are consistent among samples is crucial in the success of new release.

During most of high scale projects, the annotation of data is handled by annotation teams composed of people with different skills and experiences. Making sure all these people follow the same rules is really challenging. Applying strict processes involving iterations with periodic reviews is required to achieve high quality results.

At the end, the annotation process is always costly and is often a bottleneck in the release of impactful pipelines.
Optimizing the quality meaning reducing the time to impact, having the right tools to onboard and guide annotation team is key.

In this page we define some Goldener features providing annotation teams to better appreciate the different class to annotate. We make the assumption that a batch of reference data per class is already available.

# Image (gold) data

## Illustrate the class from samples

To make annotation, people needs to understand what the presence of a class means in terms aspect/pattern in the image. Depending on the target task, the simple presence of the pattern is not enough to trigger an annotation. In that case, people needs to apply some criteria to make sure the annotation is to be made.

With this feature, Goldener aims to provide some illustration of the class leveraging the batch of reference data.

* Input: 
  * Ref: the reference data
  * X: the number of images per class

* Output:
  * Ref samples: X images per class



