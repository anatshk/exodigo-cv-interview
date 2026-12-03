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

## User

So the best triangulation approach is to predict the position of the cover in the next frame, and of it found, use the same calculation to reduce uncertainty?

## Assistant

Almost. Two corrections: prediction is for matching, not for computing the location, and "the same calculation" should mean combining all views in one weighted solve, not averaging repeated single-view estimates.

### The loop (along one drive)

1. **Start:** first view of a cover, single-view estimate (bearing + distance from the angle below the horizon), with its uncertainty.
2. **Predict:** project the current estimate into the next panorama: expected bearing and angle below the horizon, with an uncertainty range.
3. **Match:** accept a detection only inside that range. If several fall inside, take the nearest (covers are sparse).
4. **Update:** add the new view to the estimate. The uncertainty shrinks, so the next prediction is tighter. This step is Kalman-like, and that's fine: for a static cover it is the same as solving all views so far together.
5. **Not found:** keep predicting for one or two more panoramas (occlusion, missed detection, cover under the car), optionally with a second look at a lower threshold. Then close the track.
6. **Final solve:** when the track is closed, solve once more over all its views, with a robust loss to drop any view that was matched wrongly. This is the reported location.

### What "combine" means

Each view gives two measurements with different errors:

- **Bearing:** error across the line of sight, small and fairly constant.
- **Distance from the angle below the horizon:** error along the line of sight, which grows fast with distance (camera height and flat ground errors).

So each view's uncertainty is a long, thin ellipse pointing at the camera. The solve weights every measurement by its own error. Near views dominate the distance, and views from different angles fix each other's long axis. Plain averaging of single-view positions would let the far, unreliable views pull the result.

### Limits to state

- **Shared error doesn't average out.** Errors common to the whole drive (GPS offset, heading bias, camera height) stay. More views reduce random error only, so there's a floor on accuracy.
- **Covers along the driving line** get little help from bearings. Their position along the road comes mostly from the nearest view's distance.
- **Covers seen once** keep the single-view estimate, with lower confidence.
- **Across drives or years,** don't chain predictions. Match finished per-drive covers in world coordinates (the KD-tree in module 4), then merge them.

## User

Show me the math of the loop

## Assistant

All math is in a local flat frame in meters, which is accurate enough over the ~100 m a track spans. Angles are in radians.

### 0. Frame and notation

```
Local frame (east, north) around a reference point (lat0, lng0):
    E = R_earth * cos(lat0) * (lng - lng0)
    N = R_earth * (lat - lat0)                 R_earth ≈ 6 371 000 m

x   = (E, N)         cover position (the unknown)
c_i = (E_i, N_i)     camera position of panorama i (from its metadata)
psi_i                heading of panorama i, clockwise from north
h                    camera height above the road (≈ 2.5 m, assumption)
```

### 1. Pixel to measurement

For an image W x H that covers 360° horizontally and 90° vertically (the samples):

```
alpha = 2*pi * (u - u0) / W            horizontal angle from the heading column u0
theta = psi_i + alpha                  bearing, clockwise from north
beta  = (pi/2) * (v - H/2) / H         angle below the horizon (positive = down)

z_i = [theta, beta]                    measurement of view i
R_i = diag(s_theta^2, s_beta^2)        its noise (detector pixel error + heading/tilt error)
```

`u0` is the open question from 1.3 (does `heading` map to the center or the left edge). A wrong `u0` is a constant bias on every theta in the drive, so it doesn't average out.

### 2. Measurement model

What camera i should see if the cover is at x:

```
d = x - c_i = (dE, dN),   r = |d|

theta_i(x) = atan2(dE, dN)             bearing
beta_i(x)  = atan(h / r)               angle below the horizon
```

Jacobian (needed for prediction and update):

```
d theta / d x = [  dN, -dE ] / r^2
d beta  / d x = -h / (r^2 + h^2) * [ dE, dN ] / r

H_i = [ d theta/d x ;
        d beta /d x ]                  2 x 2 matrix
```

### 3. Start: single-view estimate

Invert the model for the first view:

```
r0 = h / tan(beta)
x0 = c_1 + r0 * [ sin(theta), cos(theta) ]
```

Its uncertainty is the measurement noise pushed through that inversion:

```
G  = [ d x0/d theta , d x0/d beta ]
   = [ r0*[cos theta, -sin theta]^T ,  -(r0^2 + h^2)/h * [sin theta, cos theta]^T ]

P0 = G R_1 G^T + Sigma_c               Sigma_c = camera position (GPS) covariance
```

This is the long, thin ellipse. With h = 2.5 m and 0.5° of error on each angle:

| r | along the line of sight, (r² + h²)/h · σβ | across, r · σθ |
| --- | --- | --- |
| 10 m | 0.37 m | 0.09 m |
| 20 m | 1.42 m | 0.17 m |
| 30 m | 3.16 m (exact: 3.53 m) | 0.26 m |

The along error grows like r², and the across error like r. Far away the linear model underestimates the error, and the error is one-sided (too far, never too close). That's one more reason to give far views low weight.

### 4. Predict into the next panorama j

The cover is static, so the state does not change: no motion step (F = I, Q = 0, or a small Q to absorb pose error). Only the measurement is predicted:

```
z_hat = [ theta_j(x_hat), beta_j(x_hat) ]
H     = H_j evaluated at x_hat
S     = H P H^T + R_j                  predicted range of the measurement
```

### 5. Match (gate + assign)

For every detection k in panorama j:

```
y_k  = z_k - z_hat                     innovation (wrap the theta part to [-pi, pi))
d2_k = y_k^T S^-1 y_k                  Mahalanobis distance squared

accept if d2_k < 9.21                  chi-square, 2 degrees of freedom, 99 %
```

With several open tracks and several detections, build a cost matrix of d2 (gated pairs only) and solve it with the Hungarian algorithm (`scipy.optimize.linear_sum_assignment`). A detection that matches no track starts a new track at step 3.

### 6. Update

The standard Kalman (EKF) update:

```
K     = P H^T S^-1
x_hat = x_hat + K y
P     = (I - K H) P
```

For a static cover this is one Gauss-Newton step of least squares over all views so far. In information form it shows what each view adds:

```
P^-1  =  P0^-1  +  sum_i  H_i^T R_i^-1 H_i
```

- Bearing information is about 1 / (r² σθ²), pointing across the line of sight.
- Distance information is about h² / (r⁴ σβ²), pointing along it.

So distance information falls off like 1/r⁴. A view at 5 m is worth about 16 times a view at 10 m for distance. That's the math behind "near views dominate".

**Driving-line case:** if all cameras are on a straight line through x, every bearing gradient [dN, -dE]/r² is perpendicular to that line. The bearings then add no information along the line, and only the beta terms do.

### 7. Not found

```
if no detection passes the gate in panorama j:
    misses += 1
    optional: run the detector again on the predicted area with a lower threshold
    if misses > 2: close the track
```

P is unchanged on a miss: no information came in.

### 8. Final solve

Once the track is closed, solve over all n views together with a robust loss:

```
x* = argmin_x  sum_i  rho( y_i(x)^T R_i^-1 y_i(x) )        y_i(x) = z_i - h_i(x)
```

`rho` is Huber, so a wrongly matched view has limited pull. Solve with iteratively reweighted Gauss-Newton, starting from the loop's x_hat:

```
x <- x + ( sum_i w_i H_i^T R_i^-1 H_i )^-1  sum_i w_i H_i^T R_i^-1 y_i
```

In practice: `scipy.optimize.least_squares(..., loss="huber")`. The reported uncertainty is:

```
P* = ( sum_i H_i^T R_i^-1 H_i )^-1     (+ the drive-shared error, see below)
```

Convert x* back to lat/lng with the inverse of step 0.

### 9. The accuracy floor

The sum above assumes the views have independent errors. Errors shared by the whole drive (GPS offset, heading bias, wrong `u0`, wrong h) are the same in every view, so they don't shrink with n. Add them once at the end:

```
P_reported = P* + J_b Sigma_b J_b^T
```

Here `b` is the shared bias vector (camera offset, heading bias, height error), `Sigma_b` is its covariance, and `J_b` is how x* moves when b changes. P_reported feeds the cover's confidence score.
