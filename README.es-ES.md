

# Distorsionar vídeos

[![Ejemplo de vídeo distorsionado](https://i.ibb.co/cXzQMHm/github-thumbnail.jpg)](https://www.youtube.com/watch?v=jM7Vzzkz8z0)

Aplica un algoritmo de [Seam Carving](https://en.wikipedia.org/wiki/Seam_carving) (también conocido como reescalado líquido) a cada cuadro de un vídeo, y un efecto de vibrato al audio para distorsionarlo.

*Inspirado en [@DistordBot](https://www.twitter.com/DistortBot) en Twitter por [SergioSV96](https://github.com/SergioSV96)*

## Requisitos previos:
* Python 3:
  * [opencv-python](https://pypi.org/project/opencv-python/) (vídeo)
  * [ffmpeg-python](https://pypi.org/project/ffmpeg-python/) (audio)
  * tkinter (cuadro de diálogo de archivos)
  
  (Usa `pip install -r requirements.txt`)

* [ImageMagick](https://imagemagick.org/script/index.php) (algoritmo de distorsión)

## Uso:
Ejecuta `main.py` y selecciona un vídeo; al final encontrarás tu vídeo distorsionado en `/result/result_[name].mp4`
