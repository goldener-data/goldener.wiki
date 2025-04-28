Warning: This page is used to plan next development, it can be outdated and should not be considered as code documentation.

# Main related fields

DatasetStoreID\
DatasetStoreLocalStorage

# Dataset store related fields

DatasetStoreID\
DataStoreLocalStorage\
AnnotationStoreLocalStorage\
EmbeddingStoreLocalStorage


# Data related fields

## Image data

DataId\
DataLocalStorage\
DataShape\
ImageMeanIntensity\
ImageVarianceIntensity

## Model data

ModelId\
ModelName\
ModelWeightsLocalStorage\
Transform\
Config\
RefData\
Training


## Embedding data

DataId\
ModelId\
EmbeddingId\
Vector\
VectorDim\
DataHasLabels\
AnnotationId\
LabelId\
TensorShape\
TensorPos\
DataPos\
Closest


# Annotation related fields

## Annotation type

### Image data

ImageLabel\
BoundingBox\
Polygon\
Mask\
Keypoints

## Annotation criteria

### Image data

SizeWith\
SizeHeight\
Area\
Aspect

## Annotation label fields

### Image data

LabelId\
LabelName\
NaturalLanguageDescription\
NaturalLanguageDescriptionModelId\
HumanDescription\
IsReference\
SizeCriteria\
AspectCriteria


## Annotation object fields

### Image data

AnnotationId\
LabelId\
DataId\
DataShape\
NaturalLanguageDescription\
NaturalLanguageDescriptionModelId\
HumanDescription\
IsIllustration\
BoundingBox\
Area\
ConvexHull\
Centroid\
MeanIntensity\
VarianceIntensity\
ModelId\
RefId\
Score


