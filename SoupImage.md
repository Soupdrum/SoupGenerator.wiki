Generates a completely random png file and saves it to the path specified. The filename for this image must also be in the path.

To create an hd image in a temp directory:
```
import SoupGenerator as sg

sg.SoupImage(1080, 720, 'temp/image.png')
```