# Final Project – Define the Problem and Rough Prototype

## Part 1
### Objectives
**Goal:** Select a real-world problem that you, a friend, or a family member personally experience and refine your prototype design to address it. The goal of this week is to identify a meaningful challenge that can be solved through manufacturing and to develop the first iteration of your prototype using research, modeling, and feedback.

**Objective:** Choose a problem that can be addressed with 3D printing/laser cutting and develop an initial design concept.

### Research
#### Spiral Design Process
The spiral design process is an approach to designing a product in loops starting by testing and designing around constrains and risk and looping as the product develops. This reduces wasted resources on potential failure that could be found and resolved in prototyping. Once a prototype is complete, feedback is meant to be collected, improving the product as it is being designed, continuing to reduce waste.

For my final project, I will apply this process in my design for this week. I am choosing to prioritize smaller models which will allow testing of the key functions of the design, with this in mind. 
  
**Resource:**    
- https://www.geeksforgeeks.org/software-engineering/software-engineering-spiral-model/

#### FDM Anisotropic
FDM printing typically produces parts which are anisotropic or weaker in the Z direction than in the X and Y. This behavior will influence the strength of the part, and potentially its ability to meet its intended purpose, based on the orientation of the part. In my design, I will attempt to prioritize the strength of any of the flexures, fits, or areas of interaction between the parts through orientation in those axis'.

**Resource:**  
- https://rapidmade.com/isotropic-vs-anisotropic-strength-in-3d-printing/

#### SLA Shrinkage 
SLA printed parts typically experience shrinkage post-curing, a behavior that is important to consider when designing assembled parts. It mainly affects the dimensioning and allowable clearances/tolerances of each part. From the resource I've used, it seems shrinkage generally for resin can range from 1.5-3 percent. These percentages can be applied to chosen clearance dimensions to accommodate for shrinkage. Additionally, there are existing values aligning with different geometric limitations for different part designs. If I choose to do a resin print, I will pull values from the table provided in the resource I've cited below to accommodate for the post curing behavior of SLA. I will reflect on the values found in previous resin projects regarding the print shrinkage as well to make similar design choices.

**Resources:**  
- https://sgd3d.co.uk/3d-printing/sla-3d-printing-accuracy-tolerances/  
   
#### Laser Cut Kerf
In laser cutting, kerf refers to the material which is burnt away by the layer beyond the original design intent. This changes with material and laser settings. Determining the kerf produced by the material and chosen settings for the cut of your part is important so you may offset the laser, or accommodate clearance values to match the intent. If I choose to use laser cutting in my design, I will do a test coupon of the material to determine the setting which limits kerf, and accommodate laser settings as appropriate.

**Resources:**  
- https://sendcutsend.com/blog/what-is-kerf-in-laser-cutting/?srsltid=AY6E961SRIRCEjVQPQc8nsaZh8twEtHmsgEVnH3rquLNGTJFuAj9rz5i  

### Problem Definition
  
Initially, I considered issues which focused on myself and my environment for this project. A few years ago, I lost a travel sized chess board I had. I considered creating a small chess board using laser cut boards of wood, small screws or wooden adhesive, a designed or purchased hinge, and SLA printed pieces which could be stored within. This is inspired by the design seen below.
  
<img src="chessboard.jpg" alt="Description" width="50%">   

_Source:_ 
https://www.amazon.com/dp/B08Z3ML1VR?plpRedirect=mhFallback&ref=clp_hp_h_pc

The next problem came to mind on a walk with my dog. I considered creating a dog waste bag dispenser which had a large enough clasp to attach to her leash. The inspiration can be seen below.

<img src="poopbag.png" alt="Description" width="50%">   

https://www.chewy.com/pet-fit-life-leash-attachment-dog/dp/3727438

Once I had the initial idea of a product oriented toward my dog, I thought deeper about what I may be able to help her with. As she is a high energy, easily bored breed, I thought it would be a good idea to create a dog puzzle trainer. Essentially, a design similar to the one shown below, but with food always available, so she would not get frustrated while still teaching her the mechanisms of the puzzles.

<img src="puzzle.png" alt="Description" width="50%">   

### Problem Selection

Ultimately, I chose to go with the dog puzzle trainer because it has the most thought and reasoning behind it and I could demonstrate a few of the mechanisms which I've learned in this course through it.

To begin the design process, I started sketching the main parts which I imagine making up the design. The product is made up of seven small parts total. The box which can be filled with dog treats or food. Three panels with different pattern cuts and T-shaped extrudes two sides can be slid into the matching T-Shaped slots in the box. In those pattern cuts, knobs can be inserted and turned to rest and fit. The dog then moves these around and as they do, are exposed to new areas to grab food.


### Concept Development

**Concept Sketch:**  
  
<img src="finalprojsketch.jpg" alt="Description" width="50%">   
  
Once the concepts were determined, I assigned dimensions to the geometry, noted in the table and sketches above. Although I have decided to continue with this design, the materials available for manufacture of these parts are not safe to expose to my dog, so it is a prototype which can be continuously improved. In my opinion, it is best to be manufactured in food-grade safe plastic, but this design addresses the geometric, physical, and conceptual aspects of the problem.

In this concept development process, I decided I would use FDM to print the box and panel, as they are larger parts with low detail and the knobs using SLA. SLA is best suited because of the curved geometry and small details on each part.

### Testing Critical Features

To test the critical features of my design, I chose to model a single box and panel with the T-Shaped sliding fit to test the sliding clearance and a knob to test the orientation and shrinkage of the complex part. As these parts are prototypes, I chose to translate the concept directly into CAD design. Unfortunately, in redesigning the box feature down the line, I overwrote the file and was unable to collect pictures of the model. Below are the panel and knob feature designs, a recovered step file of the first box, and the last testing box design. There are two box designs because I had a filament related failure on the first, and redesigned a simpler model to save time. 
  
**Model Visuals**  
  
<img src="FP1.png" alt="Description" width="50%">  <img src="FP2.png" alt="Description" width="50%">   <img src="FP3.png" alt="Description" width="50%">   <img src="FP4.png" alt="Description" width="50%">   <img src="FP5.png" alt="Description" width="50%">   <img src="FP6.png" alt="Description" width="50%">   <img src="FP7.png" alt="Description" width="50%">   <img src="FP8.png" alt="Description" width="50%">   <img src="FP9.png" alt="Description" width="50%">   <img src="FP10.png" alt="Description" width="50%">   <img src="FP11.png" alt="Description" width="50%">   <img src="FP12.png" alt="Description" width="50%">  <img src="FP13.png" alt="Description" width="50%">   <img src="FP14.png" alt="Description" width="50%">   
  
For this test, I am testing the functionality of the clearance I used in the past SLA sliding fit assignment. I used the clearance .0198in in areas of interference between parts exclusively on the panel. I reasoned this would make it easier to adjust dimensions if needed. I found the clearance to be too small in the end and the panel difficult to remove. For the knob, the test print will reveal the level of supports necessary for the design and the surface damage done. I was unhappy with the jagged edges over the surface where user interaction is meant to take place, and will adjust the orientation to compensate in the future.
  
**Test Print Visuals**  
  
<img src="TP1.jpeg" alt="Description" width="50%">
<img src="TP2.jpeg" alt="Description" width="50%">
<img src="TP3.jpeg" alt="Description" width="50%">

### Video Presentation

**Watch My Video or Download My Parts**  

https://drive.google.com/drive/folders/1mv2Ro_xcXFcUX80ZAjE2s61NqaLIYSn0?usp=sharing


## Part 2
### Refinement

**Feedback from Classmates**

<img src="Final feedback_1.jpg" alt="Description" width="50%">   
<img src="Final feedback_2.jpg" alt="Description" width="50%">   
<img src="Final feedback_3.jpg" alt="Description" width="50%">   
<img src="Final feedback_4.jpg" alt="Description" width="50%">   

**Personal Reflection**

1. What was the single most valuable piece of feedback you received?
The most valuable piece of feedback I received was regarding user safety. Although I had considered that the material would be unchangeably unsafe for true usage, the physical design could be improved to limit hazards like sharp edges.

2. What is one design change you will make for the next iteration?
I will consider what areas of the design are available to for contact and what can be done to improve the safety there. Additionally, I will scale the panel and box up to fit the true design intention.

3. What is one feature you need to test or validate for the next itteration?
I need the full sized box and panel with the working knobs to test if the sliding mechanism works as intended.

4. Which part of the Spiral Design Process will guide your next step (planning, risk analysis, engineering, evaluation)? Why?
Planning and risk analysis are the focus of my next step as my first design involved the primary evaluation and engineering needed for this design. Now that it has been determined the functional concepts work, my focus is planning on allowing them to work together well.

Outside of the feedback given from classmates, I noticed a few details would improve the design as well. The first of which are symbols across the parts which indicate the intended assembly. I plan to use arrows to do this. Additionally, I noticed the panel was most difficult to move at the corners which exist within the T-Shaped sliding fit. For that reason, in the iterated design I have decided to replace it with a curve to reduce the contact area, and therefore, the force needed to move the panel. I've chosen to simplify  the design and number of loose parts as well by making the three panels one single part. Lastly, I noticed some parts could be made thinner to reduce the overall mass and manufacturing time.

**CAD Visuals**  
  
_Below, the concept is scaled up and the knobs are made thinner. Arrow indicators are added to the panel and knob for user clarity and fillets are added around all parts to improve safety. Additionally, the sliding fit clearance is raised to 'insert.' When showing this model to classmate Jack Welch, he mentioned it would be useful to have a lip to remove the panel, and that feedback is directly implemented into the design._  

<img src="FPP1.png" alt="Description" width="50%">  <img src="FPP2.png" alt="Description" width="50%">   <img src="FPP3.png" alt="Description" width="50%">   <img src="FPP4.png" alt="Description" width="50%">   <img src="FPP5.png" alt="Description" width="50%">   <img src="FPP6.png" alt="Description" width="50%">   <img src="FPP7.png" alt="Description" width="50%">   <img src="FPP8.png" alt="Description" width="50%">   <img src="FPP9.png" alt="Description" width="50%">   <img src="FPP10.png" alt="Description" width="50%">   <img src="FPP11.png" alt="Description" width="50%">   <img src="FPP12.png" alt="Description" width="50%">  <img src="FPP13.png" alt="Description" width="50%">   <img src="FPP14.png" alt="Description" width="50%">  <img src="FPP15.png" alt="Description" width="50%">  <img src="FPP16.png" alt="Description" width="50%">   <img src="FPP17.png" alt="Description" width="50%">   <img src="FPP18.png" alt="Description" width="50%">   <img src="FPP19.png" alt="Description" width="50%">   <img src="FPP20.png" alt="Description" width="50%">   <img src="FPP21.png" alt="Description" width="50%">   <img src="FPP22.png" alt="Description" width="50%">   <img src="FPP23.png" alt="Description" width="50%">   <img src="FPP24.png" alt="Description" width="50%">   <img src="FPP25.png" alt="Description" width="50%">   <img src="FPP26.png" alt="Description" width="50%">  <img src="FPP27.png" alt="Description" width="50%">   <img src="FPP28.png" alt="Description" width="50%">    <img src="FPP29.png" alt="Description" width="50%">  <img src="FPP30.png" alt="Description" width="50%">  <img src="FPP31.png" alt="Description" width="50%">  

#### Printing Process of Panel and Box

I chose to keep my manufacturing arrangement of using FDM for the box and panel and SLA for the knobs.

In orienting the box, my primary concern was choosing an orientation which would fit the design. Infill density and wall thickness are lowered to reduce the overall print time of the part. Although this reduced print time significantly, I had difficulty continuing to reduce that time through revising the support structures. In the end, I accepted the default supports and set the part to print using organic supports.  The panel was set to print as well using nearly the exact same settings and supports.

**Final Box and Panel Print Settings**  
_Panel:_  
<img src="PPS1.png" alt="Description" width="50%">  <img src="PPS2.png" alt="Description" width="50%">   <img src="PPS3.png" alt="Description" width="50%">       
_Box:_  
<img src="BPS1.png" alt="Description" width="50%">  <img src="BPS2.png" alt="Description" width="50%">   <img src="BPS3.png" alt="Description" width="50%">   <img src="BPS4.png" alt="Description" width="50%">   
  
I had concerns that the filament loaded into the Prusa Core One would not be enough for the part and came early the next morning to find that was true. I reloaded the machine using the same PLA material. This is where I found issues to begin in my print. I watched the print for around twenty minutes or so before leaving it to finish.  

<img src="FAILRESTART.jpeg" alt="Description" width="50%">  

I returned shortly after the expected print time finished, and a failed print which stopped just before the final wall, stating the material was incorrect. I'm unsure if the filament was changed once I had left, or if there is another reason for this failure, but it was clear from the appearance of the last printed surface that printing could not resume. The panel, however, printed sucessfully.

**Final Box Print Fail and Sucessful Panel**  
<img src="FINALPANEL.jpeg" alt="Description" width="50%">  <img src="FINALFAILURE.jpeg" alt="Description" width="50%">  <img src="FINALPANEL.jpeg" alt="Description" width="50%">  
<img src="WALLSUPPORT.jpeg" alt="Description" width="50%">  <img src="FAILURE.jpeg" alt="Description" width="50%">  
_Featured above are the tools used to remove supports from the final panel shown._

To accommodate to this issue quickly, I designed and printed a panel which fits in the gap, closing the box off. Although this successfully closes the box, it does not allow the panel to sit properly for the knobs. In other words, it can only be used with two compartments rather than three, but is a successful design.

**Wall Print and Box**  
  
<img src="FINALBOX.jpeg" alt="Description" width="50%">  <img src="BOXSUPPORT.jpeg" alt="Description" width="50%">  <img src="FINALPANEL.jpeg" alt="Description" width="50%">
  
#### Printing Process of Knobs

<img src="KNOB1.jpeg" alt="Description" width="50%">  

I chose to print the knobs using Gray resin rather than the Clear resin used in the test print. Clear resin is more prone to shattering and I have thinned the part, so I would want to accommodate for that.

**Print Visuals**  
_These knobs were printed at a 30 degree angle and oriented to avoid supports on surfaces which are meant for user interaction._  
<img src="SLA_print.png" alt="Description" width="50%">  
<img src="KNOB2.png" alt="Description" width="50%">  <img src="KNOB3.png" alt="Description" width="50%">  <img src="KNOB4.png" alt="Description" width="50%">  <img src="KNOB5.png" alt="Description" width="50%">  

### Final Assembly

_Instructions for the use of this design: Treats or food are put into each compartment and the panel is inserted with the arrow indicator facing up. Insert T panel at bottom of knobs into each cut in panel and turn 90 degrees. Allow dog to push knobs around, working for the food beneath._
  
<img src="FINALASSEM.jpeg" alt="Description" width="50%">  

### Video Presentation

https://drive.google.com/file/d/14jlsPwLHTR22RImdfQlxL4UAqaY1uDb2/view?usp=sharing
