This page aims to summarise the mathematics of paint. If you want to create your own paint mixing machine, this is the logic you want to follow.

When a user chooses a colour in the PC Application, you can obtain the RGB (Red, Green, Blue) values of this colour. The red, green and blue use 8 bits each, which have integer values from 0 to 255. This makes 256*256*256=16777216 possible colours. However, in order to create colours suing acrylics, the paint proportions must be done in CMYK (Cyan, Magenta, Yellow, Key) and white. These five base colours, mixed to different proportions, should be able to mix into any colour you would like.

Therefore, we must transform RGB values into CMYK. This is a simple conversion, as CMY are the complimentary colour of RGB respectively. Therefore, if both RGB and CMYK values are int he range of [0:255] then we can us ethe following formulas:


**R' = R/255**

**G' = G/255**

**B' = B/255**

The black key (K) colour is calculated from the red (R'), green (G') and blue (B') colours:

**K = 1-max(R', G', B')**

The cyan colour (C) is calculated from the red (R') and black (K) colours:

**C = (1-R'-K) / (1-K)**

The magenta colour (M) is calculated from the green (G') and black (K) colours:

**M = (1-G'-K) / (1-K)**

The yellow colour (Y) is calculated from the blue (B') and black (K) colours:

**Y = (1-B'-K) / (1-K)**

 However white is also necessary. The use of white can best be explained with an **example**:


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



R' = R/255 = 144/255 = 0.5647

G' = G/255 = 73/255 = 0.2863

B' = B/255 = 206/255 = 0.8078


K = 1-max(R', G', B') = 1-max(0.5647, 0.2863, 0.8078) = 1 - 0.8078 = 0.1922 = 19.22 %


C = (1-R'-K) / (1-K) = (1-0.5647-0.1922) / (1-0.1922) = 0.3010 = 30.1 %


M = (1-G'-K) / (1-K) = (1-0.2863-0.1922) / (1-0.1922) = 0. 6456 = 64.56 %


Y = (1-B'-K) / (1-K) = (1-0.8078-0.1922) / (1-0.1922) = 0 = 0 %

As we can see, this CMYK values are correct:

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/RGB%20to%20CMYK.JPG" 
	 title="RGB to CMYK Colour" width="300" height="300" ></a></p>


Now, imagine the user requires 10 grams (w=10g) of paint. In order to calculate the grams of each colour we must do the following:

T = C + M + + K = 0.301 + 0.6456 + 0 + 0.1922 = 1.1388

Now divide the desired weight by the Total:

x = w / T = 10 / 1.1388 = 8.7812

Now from the 30.1% of Cyan, 30.1% will be Cyan colour, the rest (69.9%) will be white. Therefore:

C = 8.7812 * 0.3010 * 0.3010 = 0.7956g

Wc = 8.7812 * 0.3010 * (1 - 0.3010) = 1.8475g

M = 8.7812 * 0.6456 * 0.6456 = 3.66g

Wm = 8.7812 * 0.6456 * (1- 0.6456)=  2.0091g

Y = 8.7812 * 0 * 0 = 0g

Wy = 0g

K = 8.7812 * 0.1922 * 0.1922 = 0.3244g

Wk = 8.7812 * 0.1922 * (1-0.1922) = 1.3634g

Therefore the total white needed will be:

W = Wc + Wm + Wy + Wk = 1.8475 + 2.0091 + 0 + 1.3634 = 5.22g

Just to double check, adding them all should give you the 10 grams required:

w = C + M + Y + K + W = 0.7956 + 3.66 + 0 + 0.3244 + 5.22 = 10g

This should  be all you need to know to calculate the correct proportions.


**Resources:**

Colour conversion:  <a href="https://www.rapidtables.com/convert/color/rgb-to-cmyk.html">RGB to CMYK conversion </a>  


 <p align="right">
 <img src="https://github.com/Perfect-Colour/Perfect-Colour/blob/master/Images/Perfect_Colour_Logo_01.png" 
	 title="Perfect Colour" width="70" height="70" ></a></p>