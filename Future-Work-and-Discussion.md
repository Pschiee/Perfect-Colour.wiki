Despite this design makes a full working product, there are several things that could be improved in the future:

**- More durable materials:**

The wooden box and base could be produced in a more durable material that would be more adequate for selling. This could be done with a higher budget.

**- Upgrading the DC motor to a linear actuator:**

Although a linear actuator was first considered, they were too expensive for the project budget. However, if a higher budget was available we would recommend the use of a linear actuator instead. It has several advantages, for example, it simplifies the mechanical design, so you do not have to make a  tube for the motor to travel through. They would have a longer pushing range, which would therefore allow you to use thinner syringes. This would decrease the diameter of the carousel, Therefore decreasing the size of the full structure, which would make the product more sell-able. In addition, having thinner syringes would make the paint dispensing more controlled. Therefore, a higher accuracy could be obtained, as sometimes left-over paint falls onto the mix after the machine stops dispensing, which makes the proportions less accurate. A linear actuator might also provide more control when dispensing the paint.

**- Smaller Syringes:**

With an appropriate motor or actuator,  smaller syringes can be used, reducing the size of the overall structure and making paint dispensing more accurate.

**- Bigger Pushing area:**

The pusher on the DC motor is very thin, so it therefore displaces the carousel sometimes due to the curvature of the syringes. however, we fixed this by putting a bolt in the end to increase the surface area. Something even bigger could be put instead to make slippage even less probable. Alternatively, using syringes with a flat top would also fix this problem.

**- Mixing surface:**

Depending on the amount of paint that the user would like to dispense, the mixing surface can be made bigger. Additionally, the product could come with several mixing palettes so the user can produce several colours and use them simultaneously, without the need to clean.

**- Accessibility of the mixing palette:**

Although the mixing palette is perfectly accessible at the moment, it could be discussed that it could be more comfortable to insert and extract from the bottom drawer of the machine. However, this has a draw back, which is that even though the palette would be more manoeuvrable, it would be farther away from the syringes. This would cause a delay in between the paint dispensing and the weight reading, which would then compromise the real-time efficiency.

**- Better Quality / Different Paints:**

Again, due to budget restrictions, the paints used were not the best quality and therefore do not have the best mixing qualities. We recommend the use of better acrylics in order to get a more accurate colour.
The paints we used to test the machine were Amsterdam Acrylics and can be seen  <a href="https://www.amazon.co.uk/Amsterdam-Acrylics-Standard-Primary-5X120ml/dp/B00GNXS4G0/ref=asc_df_B00GNXS4G0/?tag=googshopuk-21&linkCode=df0&hvadid=266255953593&hvpos=1o1&hvnetw=g&hvrand=12416093848417579741&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9046941&hvtargid=aud-545671390501:pla-300373849085&psc=1">here</a>.

It is important to note that the results obtained were measured with respect to the paints we have used. However, different paints will give different results, as the CMYK colours will not be the exact same. A suggested future improvement for the app is to include a calibration option for the paints used.

- White balancing:

With the application at the moment, the user will obtain the colour they are seeing at the exact moment they take the picture. This might not be the true colour if the lighting is not neutral white, for example, yellow lighting will distort the original colour. This application is useful to paint the colours you see, if however, what the user wants to obtain is the real colour, independently of the lighting it was taken in, the a white balance settings option should be obtained. This would complicate the application, as it would have to include more complex image processing. However, it could be an additional feature in the future.

**- Improvements to GUI:**

Due to time constraints, the decision was made to make a more simple GUI that works well. However there are improvements that could be made. Minor cosmetic changes such as a more slick design could be included. Larger changes such as an improvement to the progress bar could be made. Currently it only registers once a colour has finished dispensing however in the future it would be ideal for it to increase proportionately to the amount of total paint dispensed. This may require a large overhaul in how the measurements are made and therefore it was not included in this design. Another feature to include would be a warning when the paint is running out. A number of ideas were discussed to include:
* If the weight on the weight sensor is not changing then it can be determined to be out of paint.
* Once the DC motor has been push for a certain amount of time then it is assumed no more paint is left.
One benefit of doing this is so that the current amount of paint remaining could be stored so that the user can be warned before the paint is empty. It could then also determine if the colour can be made with the amount of paint left. However due to time constraints this cannot currently be implemented.

 <p align="right">
 <img src="https://github.com/Perfect-Colour/Perfect-Colour/blob/master/Images/Perfect_Colour_Logo_01.png" 
	 title="Perfect Colour" width="70" height="70" ></a></p>
