# Finding Apples and Oranges with Classical Computer Vision

Find and label every apple and orange in one photo, **without YOLO or any pretrained detector**.
The code uses only OpenCV and NumPy and runs on a CPU.

## The problem

A new product appears on a factory line. There is no labelled data and no time to train a detector,
but every instance still has to be found. Here, the system is shown **one example** of each item
and finds the rest.

## Input

![Input image](test%20image.jpg)

10 fruits (5 apples and 5 oranges) on a white table. Some overlap each other.

## Result

![Result](result.jpg)

All 10 fruits are found and labelled: **5 apples and 5 oranges**.
The number next to each label is a match score (1.00 for the example itself). It is not a probability.

## How it works

### 1. Search: where are the objects?
- Convert the image to HSV and keep strongly coloured pixels. The table, wall and shadows are dull.
- Clean the mask with morphological opening and closing.
- Look for round outlines with the Hough Circle Transform.
- Rank circles by how much of their outline lies on real image edges.
- Drop circles that are mostly covered by better ones.
- Where circles overlap, the nearer (lower) fruit keeps the pixels.

### 2. Describe: what does each region look like?

| Feature | What it captures |
|---|---|
| Hue and saturation histogram | Colour |
| Median Laplacian value | Surface texture |
| Aspect ratio and solidity | Shape |

### 3. Match: what counts as the same item?
Each region is compared with the example apple and the example orange.

`distance = 0.7 × colour + 0.1 × texture + 0.2 × shape`

The closest example gives the label. If the distance is above 0.45, the object is marked `unknown`.

## How to use

1. Open the notebook in Google Colab.
2. Run the setup cell.
3. Upload a photo and check the numbered objects.
4. Set `REFS` to the number of one apple and one orange.
5. Run the last cell to label everything.

Requirements: `opencv-python`, `numpy`, `matplotlib`

## Why this approach suits edge devices
- No model weights to store or load
- No GPU needed
- A new item can be added by choosing one example, with no training
- Each decision can be traced to colour, texture or shape

## Limitations
- Tested on one image only
- Works for round objects. Bottles and cartons need a different shape search
- Needs colourful objects on a dull background
- Circle size and thresholds are tuned to this kind of photo
- Heavily hidden objects may be missed
- A person still has to pick the example objects

## Future work
- Choose the size range and thresholds automatically
- Support non-round objects using contours or feature matching
- Test with real factory images, different lighting and cluttered backgrounds
