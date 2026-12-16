# Drawtica

[Open Drawtica](https://drawtica.apoorvdarshan.com) and allow camera access to sketch in the air. Your index finger draws, an open hand lifts the pen, and a fist erases. The mirrored webcam view shows where you're pointing while a second panel shows just your drawing.

## Try drawing a lowercase “i”

Hold one hand upright in view of the camera. Watch for the glowing dot on your fingertip.

| Gesture | What to do |
| --- | --- |
| Point with your index finger, curling your middle, ring and little fingers | Move down to draw the stem. |
| Open your hand | Move back above the stem without leaving a line. |
| Point again | Trace a tiny circle for the dot. |
| Make a fist | Move the glowing square over any stray marks to erase them. |

Select **Save** to download `drawtica_output.png`, a **640 × 480 PNG** with white strokes on black. The camera image and hand tracking guides stay out of the file. Save before refreshing the page to keep your work.

## Demo

https://github.com/user-attachments/assets/b7c532dc-8b20-460d-856b-5023a7a0e80a

## Run locally

With Git and Python 3 installed, serve the static site on your computer:

```sh
git clone https://github.com/apoorvdarshan/drawtica.git
cd drawtica
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000 and allow camera access. There's no build step. Keep an internet connection available for MediaPipe scripts and model files, fonts and icons.

## How it works

[JavaScript](script.js) runs Google MediaPipe Hands in the browser to track one hand. It compares each fingertip's height with its middle joint to recognize gestures. If pointing doesn't register, turn your hand upright so the index fingertip sits above its joint.

A separate HTML canvas stores the strokes. Drawtica overlays them in blue on the camera feed and renders them in white for the preview. The [responsive CSS](style.css) arranges the two panels over an animated background.

Made by [Apoorv Darshan](https://github.com/apoorvdarshan) · [MIT license](LICENSE) · [Star Drawtica on GitHub](https://github.com/apoorvdarshan/drawtica)
