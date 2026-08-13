# Motion Lab — Tai Chi for Health

A first sketch of camera-based tai chi movement feedback. The page uses your
webcam and [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker)
pose estimation to track a 3D skeleton, then reflects four qualities of the
movement back to you in real time:

- **Posture** — how close the spine stays to vertical
- **Flow** — smoothness of movement (low jerk)
- **Continuity** — moving without pauses, like drawing silk
- **Balance** — keeping the center of mass over the base of support

Press **Record a 30-second form** for a spoken, plain-language summary of a
short practice.

**Privacy:** all processing happens in your browser, on your device. No video
is ever uploaded or stored.

## Try it

Open the published page, allow camera access, and step back until your whole
body is in frame. A laptop at roughly hip height, with you 2–3 meters away,
works well.

## Run locally

Browsers only allow camera access on `https://` or `localhost`, so serve the
file rather than opening it directly:

```sh
python3 -m http.server 8763
# then open http://localhost:8763
```
