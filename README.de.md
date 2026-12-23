# Gesichtserkennung im Bild mit OpenCV

[English](README.md) · **Deutsch**

Ein minimales Beispiel: 10 Zeilen Python finden Gesichter auf einem Foto und zeichnen einen Rahmen darum. Es nutzt die klassische Haar-Kaskade aus OpenCV, kein neuronales Netz.

## Starten

1. OpenCV installieren: `pip install opencv-python`
2. Ein Foto mit dem Namen `test.jpg` neben das Skript legen.
3. Die Datei [`haarcascade_frontalface_default.xml`](https://github.com/opencv/opencv/tree/4.x/data/haarcascades) in denselben Ordner legen.
4. Starten: `python Facedetection.py`

Das Verfahren ist schnell, aber einfach. Es findet vor allem Gesichter, die direkt in die Kamera blicken.
