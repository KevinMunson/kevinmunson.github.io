***ODIN: from a pole photo to a component inventory***

[Back to the portfolio](/)

ODIN reads a field photo of a utility pole and makes an inventory of its components. The
inventory gives an independent "as-built" record, to compare with the materials list.
I built it at work, for an electric utility contractor.

<img src="images/odin_pipeline.gif?raw=true" alt="Animation: segmentation masks appear in layers over a field photo of a utility pole, and a list of detected components grows beside it."/>

### Pipeline

1. A field photo comes in.
2. A DEIMv2-L detector (DINOv3 ViT-S backbone) finds the components: 61 classes.
3. SAM2.1 makes a polygon mask for each confirmed box.
4. The system writes an inventory as JSON.
5. A language model with retrieval matches the inventory to a construction unit.

### What I found

- **Localization is the limit, not classification.** The detector finds about 55% of the
  objects. When it finds one, the label is correct about 80% of the time.
- **One global confidence threshold is wrong.** A threshold for each class works better.
- **Thin objects fail because of box shape.** A ground wire has a median height-to-width
  ratio of 14.5. A lower threshold moved F1 from 0.15 to 0.50 for that class. A compact,
  consistent marker is the better fix.
- **SAM2 "segment everything" is not useful as a first proposer.** It stays a post-processor
  on confirmed boxes.

### Growth with little manual annotation

- **Pseudo-labels gated by the bill of materials.** The bill of materials gives the count for
  each class. The system accepts the top N boxes for each class, where N is that count.
- **A presence classifier.** It has 61 yes/no outputs with calibrated probabilities, trained
  from the bill of materials. It needs no boxes, and it can gate the detector.
