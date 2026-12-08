# Visual-Odometry

Estimating camera motion from images, built step-by-step in Python and OpenCV. 

## Step 1: Feature detection and matching

Two photos of the same cafe, taken from slightly different positions.

- Detected 1,000 ORB key points per image.
- Matched them with a brute-force Hamming matcher and cross_check: 380 mutual matches

**Best 50 matches**, mostly on the sign's high-contrast lettering:

<img src="matches_50.png" width="600" alt="Best 50 matches">

**Best 150 matches.** Some lines run diagonally. These are wrong matches (outliers), which is caused by repeated textures like the chair weave and by the change in viewpoint:

<img src="matches_150.png" width="600" alt="Best 150 matches">

## Step 2: Removing outliers with RANSAC

RANSAC repeatedly samples a few matches, fits a homography and keeps the model that the most matches agree with. Matches that disagree are rejected as outliers.

- 95 of the 380 matches were kept as inliers (5-pixel tolerance)
- The diagonal wrong matches are gone. Some correct matches on the chairs and pavement were also rejected, because a homography assumes a flat scene and they sit at a different depth from the shop front.

<img src="matches_ransac.png" width="600" alt="RANSAC inliers">

## Next

- Estimate the camera's rotation and translation with the essential matrix
- Camera calibration

## Notes

- Code: `feature_matching.ipynb`
- A reflection in the first image was blurred before publishing.
