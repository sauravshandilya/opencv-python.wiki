## Reading an image:

Function name: cv2.imread()

Description: Read an image. 

Note: The image should be in the working directory or a full path of image should be given.

function has 2nd argument

Second argument is a flag which specifies the way image should be read.
- cv2.IMREAD_COLOR : Loads a color image.  Any transparency of image will be neglected.  It is the default
flag.
- cv2.IMREAD_GRAYSCALE : Loads image in grayscale mode
- cv2.IMREAD_UNCHANGED : Loads image as such including alpha channel