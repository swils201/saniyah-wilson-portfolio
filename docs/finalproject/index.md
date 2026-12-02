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

For this test, I am testing the functionality of the clearance I used in the past SLA sliding fit assignment. I used the clearance .0198in in areas of interference between parts exclusively on the panel. I reasoned this would make it easier to adjust dimensions if needed. I found the clearance to be too small in the end and the panel difficult to remove. For the knob, the test print will reveal the level of supports necessary for the design and the surface damage done. I was unhappy with the jagged edges over the surface where user interaction is meant to take place, and will adjust the orientation to compensate in the future

**Test Print Visuals**


### Video Presentation

### Presentation
<img src="FinalFeedback1.jpg" alt="Description" width="50%">   
<img src="FinalFeedback2.jpg" alt="Description" width="50%">   


## Part 2
