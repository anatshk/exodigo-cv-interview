## User

Let's discuss triangulation (writeup.md, 1.3) of detected manholes. Will a kalman filter be useful in tracking same detection in consecutive panoramic images?

## Assistant

I've read section 1.3 of WRITEUP.md and the pipeline table. Here's my view, then I'll log the turn.

## Short answer

No, not as the core tool. The useful part of a Kalman filter is its predict-then-gate step, and that's worth borrowing for matching detections. The filter itself doesn't suit this data.

## Why a Kalman filter doesn't fit here

A Kalman filter is built for a long, ordered stream of measurements taken close together, of something that moves according to a motion model. Video tracking at 30 fps is the classic case. Your data is the opposite on every point:

| Kalman filter assumes | Our data |
| --- | --- |
| The object moves, so a motion model is needed | The cover is static, so its state is just a fixed (x, y) |
| Many measurements, close together | 2 to 5 views, 10 to 20 m apart |
| Results needed online, in real time | Offline batch: all views are available at once |
| A clear time order | Panoramas from different drives and years, with no real time order |

- **With a static object, the filter adds nothing.** Zero process noise means the filter reduces to recursive weighted least squares. The answer is the same as solving all the views together in one batch, and the batch version is easier and better.
- **Batch solving gives more.** You can use a robust loss (Huber) or RANSAC to drop a bad bearing from a wrong match. A filter that has already absorbed a bad measurement can't easily undo it.
- **The measurement is nonlinear.** A bearing is an angle, so you'd need an EKF or UKF. Those depend on a good first guess and behave badly with only 2 or 3 measurements. A batch Gauss-Newton solve started from the single-view estimate is more stable.

## What to borrow from the filter: predict, then gate

The hard part here isn't the averaging. It's matching: which detection in panorama B is the same cover as detection 3 in panorama A? The filter's predict step answers that in video, and we can do the same with geometry instead of motion:

1. From panorama A's single-view estimate (distance from flat ground, plus its uncertainty), project the cover into panorama B. That gives a predicted bearing and a predicted angle below the horizon.
2. Gate: only accept detections in B that fall inside the uncertainty ellipse (Mahalanobis distance).
3. Assign: covers are sparse, so the Hungarian algorithm (or even nearest neighbor) inside the gate is enough.

That's the reason 1.3 already keeps the single-view estimate for matching views. Saying in the interview "I borrow the Kalman filter's gating idea, not the filter itself" is a strong, defensible answer.

Appearance-based trackers (SORT, DeepSORT) help less here. Over 10 to 20 m and across years, a cover's appearance changes a lot, while its position is a very reliable cue.

## A weak spot in 1.3 worth fixing

1.3 says triangulation "needs neither the camera height nor flat ground." That is only true when the angle between the views is large. Most covers sit in the road, ahead of or behind the car, close to the driving line. From consecutive panoramas on that line, the bearings are almost parallel. Triangulation then pins down the cover's position across the road well, but is badly conditioned along the road, which is exactly where the error is largest.

Fix: in the same batch solve, combine the azimuth (bearing) with the elevation angle (angle below the horizon, which uses camera height and flat ground). Weight each one by its uncertainty. The bearings fix the position across the road. The elevation angle from the nearest view, where it is most accurate, fixes it along the road. You also get a covariance for each cover, and that can feed the confidence score.

## Where a Kalman filter could actually help (minor)

Smoothing the camera path, not the covers. Running an RTS smoother along one drive on the GPS position and `heading` could reduce jitter between neighbor panoramas. But Google has very likely already processed the poses, and we only see one lat/lng/heading per panorama. I'd mention it at most as an open question.

## Suggested wording for 1.3

> Triangulation: a batch weighted least squares over all views of a cover, using both bearing and elevation angle, with a robust loss. A Kalman filter is not used: the cover is static and all views are available offline, so the filter would give the same result as the batch solve, with less ability to reject outliers. We borrow its predict-and-gate idea for matching: the single-view estimate predicts where the cover should appear in the next panorama.

Want me to add this to WRITEUP.md (1.3 and the module 4 row) and add the along-the-road weakness to section 5?

## User

No, don't update. You say the objects are static, but let's consider a single drive at a single time - the same cover appears in consecutive images, it is static but the camera moves. Does this change your answer or does the background change interfere?

## Assistant

It doesn't change the conclusion, but it sharpens where the filter idea fits. Background change matters only if you match by appearance, and we don't need to.

### Camera moving, cover static

What counts as "static" depends on the frame you pick:

- **World frame (lat/lng or local meters):** the cover is fixed. Camera motion goes into the measurement model: each panorama has its own known pose (lat/lng, heading). The state never changes, so the Kalman filter is again just recursive least squares. Within one drive, it gives the same answer as solving all views at once.
- **Camera frame:** now the cover does move, but by exactly the car's motion between panoramas, and we know that from the poses. In Kalman terms, the ego-motion is a known control input, not uncertainty. Predicting with it is the same geometric projection I described for gating.

So within one drive, a Kalman filter is fine but adds nothing over the batch solve. The predict step with ego-motion is the useful part, and we already use it. The noise that matters is the pose error (GPS, heading), not cover motion.

### Where a single drive does help

- **Known order.** If the drive's panorama order is known (same date, chained by distance), matching becomes sequential: A to B, B to C. Each step uses a short baseline and a tight prediction. That is the real tracking setting, and it fits the predict-and-gate idea well.
- **Missed detections.** A prediction says where the cover should be in the next panorama. If the detector misses it there, you can look again in that small area with a lower threshold. This is how trackers bridge gaps.
- **Online processing.** If you want to stream a long drive without holding it all in memory, a recursive filter per cover is a valid way to do it, with the same result as batch. That's an engineering choice, not an accuracy gain.
- **Correlated pose error.** Consecutive panoramas in one drive share most of their GPS error, so their relative positions are more accurate than their absolute ones. Triangulating within one drive benefits from that. Smoothing the camera path along the drive is the one place a Kalman (RTS) smoother really fits, and it filters the camera, not the cover.

### Why a video-style tracker still fails

SORT-like trackers predict in pixel space with a constant-velocity model. That works at 30 fps, where objects move a few pixels per frame. With 10 to 20 m between panoramas, a cover jumps across the image: from a thin ellipse near the horizon, to almost under the car, to behind it. A pixel-space motion model breaks down. A ground-plane geometric prediction does not.

### Does background change interfere?

Only for appearance-based matching:

- **Viewpoint:** the same cover is a thin ellipse at 20 m and nearly round at 5 m. Raw image features won't match well.
- **Under the car:** directly below the camera, the cover may be hidden by the car or blurred.
- **Occlusion:** passing or parked cars can hide a cover in one panorama and not the next.
- **Background:** road texture and markings around the cover change shape with perspective in the raw panorama.

Geometry-based matching ignores all of this. It only uses where the detection is, not what it looks like. If you want an appearance check as a tie-breaker, do it in the IPM (top-down) view: there, the cover and the road patch around it look about the same from consecutive panoramas, because perspective is removed. Within one drive, lighting and season are also the same, so this check is far more reliable than across years.

### Bottom line

A moving camera doesn't make the Kalman filter more useful for the cover. Ego-motion is known, and handling it is just the prediction step. A single drive does make sequential predict-and-gate matching the natural design, with an optional appearance check in the IPM view. If you want a Kalman filter anywhere, put it on the camera path within a drive.
