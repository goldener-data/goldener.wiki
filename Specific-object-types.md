# Annotation type

Depending on the type of data and the task the type of annotation can be quite different, a bounding box for object detection in images and or a start and end timestamp for pattern detection in acoustic data. To serialize and deserialize them with the internal database it is thus requiring to know the format of annotation.

## Image data

ImageLabel\
BoundingBox\
Polygon\
Mask\
Keypoints

# Annotation related field

## Image data

AnnotationId\
ImageId\
ImageSize\
BoundingBox\
Area\
ConvexHull\
Centroid\
MeanIntensity\
VarianceIntensity

# Data related fields

## Image data

LocalStorage\
Size\
MeanIntensity\
VarianceIntensity

## Embedding data

EmbeddingId\
Vector\
VectorDim\
Label\
AnnotationId\
DataId\
DataLabels\
MapPos\
ImagePos\
Closests\
Model\
DatastoreID


