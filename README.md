# Visual-Odometry

Estimating camera motion from images, built step-by-step in Python and OpenCV. 

## Step 1: Feature detection and matching

Two photos of the same cafe, taken from slightly different positions.

- Detected 1,000 ORB key points per image.
- Matched them with a brute-force Hamming matcher and cross_check: 380 mutual matches

**Best 50 matches**, mostly on the sign's high-contrast lettering:

![Best 50 matches](matches_50.png)

**Best 150 matches.** Some lines run diagonally. These are wrong matches (outliers), which is caused by repeated textures like the chair weave and by the change in viewpoint:

![Best 150 matches](matches_150.png)

## Next

- RANSAC to remove outliers
- Estimate the camera's translation and rotation between the two frames.

## Notes

- Code: `feature_matching.ipynb`
- A reflection in the first image was blurred before publishing.
