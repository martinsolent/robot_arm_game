# Robot arm pick and place

A 3D robot arm you drive with on-screen buttons or the keyboard. Pick up the red, blue and yellow blocks and put each one on the ring of the same colour. It runs in the browser.

## Start

Open `index.html`. It needs an internet connection the first time, because it loads the three.js 3D library from cdnjs.

`about.html` has a short narrated walkthrough.

## Move a block

1. Stay on **Move claw**.
2. Hold **Turn**, **Height** and **Reach** to bring the claw over a block.
3. Lower the claw until the ring under it turns green.
4. Press **Close claw**.
5. Lift, turn to the matching ring and lower the block.
6. Press **Open claw**.

**Reset** puts the arm and blocks back where they started.

## Move joints

**Move joints** drives the base, shoulder, elbow, wrist and claw twist one at a time.

## Looking around

Drag the picture to rotate the view, or press **Front**, **Side** or **Top**. The ring under the claw shows where it is above the floor, and **Top** is useful for lining up.

## Keyboard

Hold a key to keep moving.

| Key | Move claw | Move joints |
| --- | --- | --- |
| A / D | Turn left / right | Base left / right |
| W / S | Push out / pull in | Shoulder forward / back |
| R / F | Up / down | Elbow straighten / bend |
| T / G | | Wrist tilt down / up |
| Q / E | Twist claw | Twist claw |
| Space | Close or open claw | Close or open claw |

## Files

| File | What it is |
| --- | --- |
| `index.html` | The robot arm |
| `about.html` | About page with the video |
| `walkthrough.mp4` | Narrated walkthrough |
| `walkthrough.vtt` | Captions |
| `poster.jpg` | Video cover image |

## Put it on GitHub Pages

Upload all the files to the top level of a repository. In **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
