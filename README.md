# Pedestrian tracking at different frame rates

How often does a tracker need to see a pedestrian to keep the same ID? I tested four trackers on the same 17.5-second clip from MOT17, reducing the sampling rate from 30 to 2 frames per second.

[Read the report](multi_object_tracking_project_report.pdf) · [Open the notebook](multi_object_tracking.ipynb)

## Main findings

With Hungarian assignment, adding a Kalman filter raised IDF1 from 50.04% to 61.45% at 30 FPS. Sampling every sixth frame kept 88 of the original 525 frames and gave an IDF1 of 59.20%. The largest drop came between 5 and 3 FPS.


| Experiment                                  | Result on MOT17-09-FRCNN                                                                                                           |
| :------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------- |
| Single pedestrian with added Gaussian noise | Centre-coordinate RMSE fell from 5.04 to 3.29 pixels.                                                                              |
| Greedy vs. Hungarian assignment             | Neither method consistently gave a higher IDF1.                                                                                    |
| Randomly removing 50% of detections         | With Hungarian assignment, filtering reduced mean identity switches from 42.2 to 23.0 across five runs.                            |
| Noise settings                              | Lower process noise gave the highest IDF1 at 30 FPS. Higher process noise and lower measurement noise tied for best IDF1 at 5 FPS. |



These results cover one video sequence. The filter predicts boxes for matching and corrects them before evaluation, so the scores reflect both steps.

## How it works

The tracker uses the Faster R-CNN detections supplied with MOT17. No detector training or GPU is required.

1. Estimate each pedestrian's next bounding box using either the last observed box or a constant-velocity Kalman filter.
2. Compute intersection over union (IoU) for every track and detection. Reject pairs below 0.3 IoU.
3. Match the remaining pairs using greedy or Hungarian assignment.
4. Update matched tracks, create IDs for new detections and keep unmatched tracks for up to one second.
   Only tracks with a current detection count towards the scores. The notebook evaluates pedestrian annotations on sampled frames at 0.5 IoU using motmetrics. This simplified evaluation omits the official benchmark's distractor handling.

This project was done as part of course work for Multimodal Sensor Fusion and Navigation at Pazmany Peter Catholic University (Budapest, Hungary).

## Dataset and Attribution

This project uses the MOT17-09-FRCNN sequence from the
[MOT17 benchmark](https://motchallenge.net/data/MOT17/),
provided by MOTChallenge.

The original dataset is licensed under the
[Creative Commons Attribution-NonCommercial-ShareAlike
3.0 License](https://creativecommons.org/licenses/by-nc-sa/3.0/).

The demonstration videos have been modified to include
bounding boxes, tracking identities and tracking
performance comparisons.

These annotated videos are distributed under the same
CC BY-NC-SA 3.0 license.

This project was developed for academic and
non-commercial purposes.
