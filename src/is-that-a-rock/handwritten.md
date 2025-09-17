# Handwritten

A Convolutional Neural Network trained on handwritten digits that slides across a height map and optionally a color map to produce a "probability" map of rocks and craters. DBSCAN is then used to find the peaks in this probability map which should be the center of those rocks and craters.

Specifically, the CNN is trained on handwritten digits of zeros, c's, and other closed or almost closed loop like shapes. These are intentionally picked as there are many high quality datasets for these pertaining to OCR. However, the CNN is only trained to output rock or not rock, which simplifies the architecture. The CNN can then be slid across an image of arbitrary size as if the CNN itself was a single convolution matrix. This yields a "probability" map across the whole map, which can be passed to DBSCAN to find peaks which implies rock and crater centers.

## Pros

1. Small model for infinite problem size. The model itself is a fixed size but the model can be applied to an image of any size.
2. Trivial sensor fusion. The probability map can be merged with other probability maps to further refine where the rocks may be. For example, the edge maps from the height map and color map can be fed to the CNN to produce two separate probability maps. These probabilities can be weighted accordingly and then meaned before using DBSCAN. This would allow rocks to be identified based on height and color simulatenously.

## Cons

I'm sure some will come up