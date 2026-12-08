# Home 360 scan

A walkable 3D Gaussian-splat scan of a house, inside and out, computed from one 6-minute DJI Osmo 360 walk-through video. It opens in any current browser, including on Android and iPhone.

Phones load a lighter copy of the scan (fewer splats); computers load the full one. Add `?q=lite` or `?q=full` to the address to choose.

**Controls on a phone:** drag to look around, tap a spot to move there, use the joystick to walk, pinch to step forward or back. **▶ Tour** plays the recorded walk-through; ◀ ▶ step through it.

**Controls on a computer:** drag to look, W A S D or the arrow keys to walk, Q / E down / up, click a spot to move there, P plays the tour.

How it was made: both fisheye lenses were extracted from the camera's raw `.OSV` file at 3 frames per second. People were masked out with YOLOE. COLMAP 4.2 solved the camera path, with the two lenses as a rig, a fisheye lens model and loop detection. Each frame was cut into five 90° perspective views. Brush 0.3 trained the splats. Spark 2 renders the page; the scan is stored as `.spz`.
