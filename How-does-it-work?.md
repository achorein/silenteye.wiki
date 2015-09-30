# How does SilentEye embed data in BMP format ?

SEFormatBMP plug-in use LSB (Least Significant Bit) process in order to hide data into RGB representation of a pixel. Has Bitmap is not a compressed format there is no need to worry about losing information.

Diagram :

![](http://www.silenteye.org/images/embedding/seformatbmp-embedding.png)

See also :
BMP Format
RGB color model
Least Significant Bit (LSB)

# What does "distribution" means for SilentEye ?

Distibution mode
![](http://www.silenteye.org/images/embedding/seformatbmp-distribution.png)

# What does "header" means for SilentEye ?

In order to determine how many bits have to be read from image, the embedded data size is compute and writen into media (32 bits are reserved for header). Header also contains data format (text, charset / file, filename).


Header position
![](http://www.silenteye.org/images/embedding/seformatbmp-header.png)