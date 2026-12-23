# Face Detection with OpenCV

**English** · [Deutsch](README.de.md)

A minimal example: 10 lines of Python find faces in a photo and draw a box around each one. It uses the classic Haar cascade from OpenCV, not a neural network.

## Run it

1. Install OpenCV: `pip install opencv-python`
2. Put a photo called `test.jpg` next to the script.
3. Put the file [`haarcascade_frontalface_default.xml`](https://github.com/opencv/opencv/tree/4.x/data/haarcascades) in the same folder.
4. Start it: `python Facedetection.py`

The method is fast but simple. It mostly finds faces that look straight at the camera.
