***Platonic Bluesky: a test of the Platonic Representation claim on public social data***

[Back to the portfolio](/)

The paper "Proving and Improving the Platonic Representation Hypothesis with JEPAs"
(Balestriero and LeCun, arXiv:2610.39302) makes a strong claim. Two JEPAs that learn apart,
on different modalities, arrive at embeddings that are equal after one rotation. The condition
is that the positive pairs of each model relate the same states of the world.

The paper separates two kinds of positive pair:

- A **good view** is two different observations of one scene.
- A **bad view** is two corruptions of one observation.

<img src="images/good_bad_views.gif?raw=true" alt="Animation: a good view is two captions of one image. A bad view is two maskings of one caption, and some embedding directions go to the wording."/>

I test and extend this claim with image and alt-text data from the public Bluesky stream.
All work runs on machines at home.

### Why Bluesky

| Bluesky data | Role |
|---|---|
| An image and its alt text | Paired data across two modalities, for the alignment score |
| The alt text and the post text of one post | A candidate good view for a text JEPA: two wordings, one scene |
| Two to four images in one post | A candidate good view for an image JEPA: two photos, one event |

### What is built

- A collector that reads the public stream and stores each post that has an image with alt text.
- A second service that downloads the pictures.
- A curation page to mark pictures and posters.
- A caption job that writes a second description of each picture with a local vision model.
- A training queue that runs text JEPAs with good views and with bad views on one GPU.

### Results so far

These are early results. I report them as they are.

- **No clear advantage of good views yet.** At 9,210 posts, the text JEPA with good views
  did not score above the one with bad views.
- **Model-written captions as the second view:** no clear difference at 6,377 pictures and
  one seed.
- **More data helps the bad-view model.** At 142,316 posts its alignment score with the alt
  text is about twice the score at 9,210 posts.
- **One good-view run collapsed in training.** The model gave the same vector for each text.
  A repeat with a second seed is an open decision.

The scaling experiment (score against the number of training posts) is in progress.
