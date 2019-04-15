**1. Assessment of the responsiveness of the application in the context of the task / environment.**

With minimum latency the system allows the weight sensor to operate accurately which is critical as this is the real time aspect of the project. With the full project assembled the interactions of all the components in their environment worked well.

**2. Overall latency permitted between physical event and output (control output or display of data).**

The project has three components which could contribute to the overall latency. These are the weight sensor, the stepper and DC motor. Of these, the weight sensor is the only one that causes any latency of note because of the running average feature and it requires 5 samples before it can provide a result. However, the total latency is still small enough that this is not an issue.

**3. What deadlines need to be met?**

There were several low level deadlines, but the most important ones were the following:

- Logo Design by end of January:
The logo represents the product and brand. Therefore, it must represent the product correctly and it must be visually appealing (specially when our target market is artists). In addition, the logo will be included in all social medias, the website, the Github,etc. Therefore, it must have a great quality so it can be manipulated and well seen with different backgrounds (dark or white) and different sizes. For that reason the logo was produced in 5 different formats and vectorized to make it have a good quality in any scenario.

- Mechanical Design by the end of February: 
Including 3D drawings.The structure should be designed by the end of February in order to allow plenty of time to manufacture. Leaving a long manufacturing time is necessary, as many parts have to be manufactured by external people on the mechanical lab, which is overloaded with work. Therefore, it takes them at least a month to deal with orders. This goal was accomplished.

- Obtain all the main manufactured parts by the end of March:
This goal was challenging to meet, as the mechanical lab was over loaded on work, and despite the constant reminders, it was hard to obtain things from them. Despite this was taken into account in the planning phase, it was not expected to take so long, and therefore the building process got shifted backwards.

- Manufacture Mechanical Product by 7th of March:
This process should begin as soon as the mechanical parts are obtained and should be finished by the first week of March in order to allow time to test the final product. However, due to the delay in obtaining some parts from the Mechanical Workshop, this goal was not met on time and the manufacture process was completely finished by the 13th of May.Nevertheless, the most important parts (carousel and main structure with the adaptors) were obtained and put together on time, leaving the last part to the manufacture of the base and box for the product and its integration with the main structure.

- PCB Prototype Design by end of February:
This goal was accomplished on time. This allowed plenty of time to manufacture and test the prototype and making any adjustments to the design before the next deadline.

- PCB Final Design by end of March:
This was again accomplished, with spare time before the deadline, so enough time was allowed to manufacture the PCB.

- PCB Manufacture and test by the 3rd of April: 
A final functioning model of the PCB was finished (manufactured and tested) by the 3rd of April.

- Initial components outsourced and ordered by the end of January:
This would allow plenty of margin for changes, delivery problems, or faulty components. It was good to allow time for this, as several components have to be changed and new things had to be ordered afterwards.

- Stepper motor code written by the end of February and tested on prototype hardware:
This was used to spin the carousel so that the right paint would be under the DC motor when it has to be dispensed.

- DC motor code written by the 7th of March: 
This would be used as a linear actuator to dispense paint from the syringes.

- Weight Sensor code written by the 14th of March:
It was used to measure the weight of the paint dispensed from the syringes.

- Create email account for the Product by 24th of January:
This was done as it is an essential  in order to manage enquiries (if there were any) and create social media accounts.

- Social Media Accounts created by end of January:
This was set in order to have enough time to promote the product before the release. An account on several platforms such as Twitter, Facebook, Instagram or Pinterest was created.

- Regular Updates on the Progress of the project:
This was accomplished, and particularly good on Instagram, where you could not only make publications, but also post "stories" showing what is going on at that very moment.

NOTE: A more detailed list of our deadlines can be seen in the Gantt Chart on the <a href="https://github.com/Pschiee/Perfect-Colour/wiki/Project-Management">Project Management</a> section of the wiki:

**4. What is the sampling rate?**

The weight sensor is the only component that is being sampled and this is at a rate of the weight sensor is approximately 53Hz.

**5. Buffering of data: how many samples?**

The buffer used holds five samples at a time and the average can be taken. This is used for the weight sensor as it disregards any faulty signals (for more information see our <a href="https://github.com/Pschiee/Perfect-Colour/wiki/Software">Software Wiki</a>).

**6. How does the buffering impact on the realtime performance and how much latency is introduced?**

The buffering does introduce some latency during the weight sensing because a running average has been taken. This running average consists of 5 samples and so this introduces a delay of 95ms to the system before a value is obtained. This can affect the paint dispensing, as the machine might dispense too much paint, therefore not obtaining the correct colour however because this delay is small and paint dispensing is not too fast, this doesn't have an impact.

**7. Postprocessing of data and how that introduces latencies / processor load?**

There is no postprocesing of data.

**8. How many channels?**

None.

**9. What bus protocol should be used (I2C, SPI, ...) and why?**

No communication protocols were implemented within the design. The weight sensor instead has its own protocol which is further detailed in the <a href="https://github.com/Pschiee/Perfect-Colour/wiki/Software">Software Wiki page</a>.

**10. Low level implementation: kernel or userspace and why?**

Using userspace for the project is because the implementation of C++ would be easier for all team members to understand the code.

**11. Data flow from hardware to GUI to output with data formats, latencies, processing and conversions.**

When the GUI commands the motor to rotate, there is minimum delay. A full rotation should take 6000ms and the total time from sending the command to completing the rotation is 6016ms. Therefore, there is only 16ms of latency.

**12. How many threads are needed and/or how can the load be distributed to allow a responsive application?**

One thread is needed whilst measuring the weight through the weight sensor. For more details see the <a href="https://github.com/Pschiee/Perfect-Colour/wiki/Software">Software Wiki page</a>.

**13. How to implement the GUI? Permitted refresh rate and latency resulted from it.**

Due to the lack of latency, it was deemed that no refresh rate is needed.

**14. Structure of the software in classes, associated unit tests to turn it into reliable software**

This is described in the <a href="https://github.com/Pschiee/Perfect-Colour/wiki/Software">Software Wiki page</a>.

**15. Team structure: which roles in a team of 3 and how equal contributions are guaranteed?**

The roles of the team are explained on the Project Management Section of the wiki. The roles were split according to the area of expertise of each team member. However,it was decided that all the team members would contribute and help out with each section,so the maximum learning benefit could be obtained. Additionally, the team worked together on the same space every day and had regular weekly meetings, which ensured a smooth running of the project and that every team member would be updated of the other areas of the project they were not in charge of. Each week, the tasks for each team member would be specified, and the previous weeks task would be discussed. Then the rest of the week would be used to complete those tasks. The constant team work ensured a correct balance of responsibilities and workload. It also ensured that no team mate was behind and everyone was equally contributing to the project. 

**16. How much time is allocated to hard, software and debugging and how is this interleaved?**

The hardware and software's development was started as early as January. From the beginning the member in charge of the electronic hardware knew that it was crucial to develop prototype boards so that it would not delay the development and testing of the software. The first testing and debugging began at the end of February. The mechanical hardware development also started in January, however, due to the need of using the Mechanical Workshop, there was a slight delay in the delivery of some parts. Nevertheless, everything was fit together by the end of March and as soon as the final PCB was manufactured, the team could start the final testing and debugging. With the mechanical structure and the electronics everything was interwoven and, thus, the full system was tested and debugged.

**17. Which version control software is used? How are releases / milestones done and numbered?**

The version control software used for the Perfect Colour project is github.

The releases have been pre-release versios are lower than 1 (0.1 and 0.2) and post-release versions are higher than 1.

On the Github, there were four main milestones opened. These were directly connected to the four main aspects of the project: mechanical hardware, electronic hardware, software and GUI development. Tese were then used to link issues to and track the progress of each project aspect. 

**18. What is the release strategy / publication / publicity?**
**How is that measured and deemed to be successful?**

The product was publicised from January on all the social media platforms. The target was to obtain followers that would be potential costumers (artists). Therefore, several art pages were followed and a network with several artists was created. The publicity was done through several posts anticipating the release of the project (including a countdown on Instagram) and updating on the progress of the design and manufacturing process. In addition, some fun posts were done to, to give a friendly image and entertain the audience. On the final two weeks before the release, the social media posts were increased, to give the audience a more constant reminder of what is coming.

The final product was released with proper pictures and videos demonstrating that the product works.

The team focused mainly on promotion through <a href="https://www.instagram.com/perfect_colour_paint/">Instagram</a>, as this is one of the most used social media by our target audience (young artists) and has very useful features, such as being able to share stories, which connects you further with your followers. The objective on Instagram was to obtain at least 50 followers coming from preferably artistic or technological backgrounds. This was achieved. Additionally, we aimed to engage the audience and get them to comment and share our posts, which happened in several occasions (some examples are shown in the picture bellow. Therefore, the social media campaign was deemed to be successful. Nevertheless, all social networks were used and promoted.

<p align="left">
 <img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/Instagram%20Comments%20Perfect%20Colour.jpg" 
	 title="Instagram Comments" width="400" height="400" ></a></p>

**19. Would users of social media or generally users would like it and share it?**

As shown above, the product was warmly welcomed by many social media users and shared. In addition, the product was discussed with several Fine Arts students when the project selection phase was going on, and he feedback was highly positive. It was considered a unique product, creative and  useful for many artists. Therefore, if the product was going to be launched for real, we believe it would be successful.

**20. Measurement of success of the application in the context of the problem given and evaluation of it.**

After multiple tests we would deem the product to be a success for several reasons:

- The problem given (hard to mix the exact colour you want with acrylics) is solve with Perfect Colour producing it for you

- It not only solves the problem, but it solves it on an efficient manner, as it produces the new colour faster than a human would, it avoids wastage of paint (through trial and error), allow you to get the exact amount of paint you want an it will get you a more accurate colour. In addition, it brings a cost saving to the user, as they only need to invest in 5 primary colours, which are cheaper than specific colours.

**21. Originality of the project, impact, usefulness and able to demonstrate realtime performance.**

The project is definitively original, as no one has done an acrylic mixing machine before. It is rare for engineering and art to mix together, or for engineers to target making art more efficient. When the idea was thought of, it was consulted with several Fine Arts students. They had never thought of it before. When enquired how did they obtain the colour they desired, the answers were something along the lines of "there are techniques, but it is mainly trial and error". They all agree it is something that gets easier with time, however there is a lot of paint wasted on the process, and not every artist is willing to go through this long learning curve. Many of them will just choose to buy already made colours, which are pricey. However, none of them had thought of the existence of a machine like this. In addition, they were asked if they knew how the colours works mathematically (i.e. how to obtain the perfect proportions). None of them did. It is something intuitive for them. This is where engineering can come in handy, with heir objective and technical perspective on the problem, they just have to figure out the "mathematics of acrylics". Once this is solved, we are capable of designing a product that delivers this and will make a lot of painters happy.

We believe this product could help a lot of beginner painters that are inexperienced in colour mixing. In addition, it can help hyper-realistic painters that want to depict a very accurate picture  of reality. Furthermore, any painter that is interested in painting, but not really on the long preparation process to paint would benefit from the machine. 

Furthermore, the product demonstrates a good real-time performance, as otherwise a precise colour would not be obtained, as the incorrect proportions of the 5 colours would be used.



 <p align="right">
 <img src="https://github.com/Perfect-Colour/Perfect-Colour/blob/master/Images/Perfect_Colour_Logo_01.png" 
	 title="Perfect Colour" width="70" height="70" ></a></p>