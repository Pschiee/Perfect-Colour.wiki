This page aims to summarise the mathematics of paint. If you want to create your own paint mixing machine, this is the logic you want to follow.

When a user chooses a colour in the PC Application, you can obtain the RGB (Red, Green, Blue) values of this colour. The red, green and blue use 8 bits each, which have integer values from 0 to 255. This makes 256*256*256=16777216 possible colours. However, in order to create colours suing acrylics, the paint proportions must be done in CMYK (Cyan, Magenta, Yellow, Key) and white. These five base colours, mixed to different proportions, should be able to mix into any colour you would like.

Therefore, we must transform RGB values into CMYK. This is a simple conversion, as CMY are the complimentary colour of RGB respectively. Therefore, if both RGB and CMYK values are int he range of [0:255] then:

c = 255 - R;

m = 255 - G;

y = 255 - B;


In order to find the amount of Key (black):

K = minimum (c,m,y);

Now, in order to find the final values of Cyan, Magenta and Yellow do the following:

C = c – K

M = m – K

Y = y - K

This will give you the CMYK values on a range of [0,255], you can then convert them to a percentage of the colour by dividing by 255 and multiplying times 100. 

Alternatively, the following formulas can be used:

R' = R/255

G' = G/255

B' = B/255

The black key (K) color is calculated from the red (R'), green (G') and blue (B') colors:

K = 1-max(R', G', B')

The cyan color (C) is calculated from the red (R') and black (K) colors:

C = (1-R'-K) / (1-K)

The magenta color (M) is calculated from the green (G') and black (K) colors:

M = (1-G'-K) / (1-K)

The yellow color (Y) is calculated from the blue (B') and black (K) colors:

Y = (1-B'-K) / (1-K)

 However white is also necessary. The use of white can best be explained with an example:

We want to produce the following colour:

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/RGB%20Sample%20Colour%20Purple.JPG" 
	 title="RGB Colour" width="270" height="200" ></a></p>

The CMYK values can be calculated:

c = 255 - R = 255 - 144 = 111

m = 255 - G = 255 - 73 = 182

y = 255 - B = 255 - 206 =  49


K = minimum (c,m,y) = minimum (111, 182, 49) = 49

C = c – K = 111 - 49 = 62

M = m – K = 182 - 49 = 133

Y = y - K = 49 - 49 = 0

Now we can convert this to a percentage:

C% =  62 * 100 / 255 = 24.31 %

M% = 133 * 100 / 255 = 52.16 %

Y% =  0 * 100 / 255 =  0 %

K =  49 * 100 / 255 = 19.22 %



Resources:

Colour conversion:  <td> <a href="https://www.rapidtables.com/convert/color/rgb-to-cmyk.html">RGB to CMYK conversion </a> </td> 


