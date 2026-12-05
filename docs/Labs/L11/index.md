# A11 – Snap Fit Design for SLA Printing (Form 4)

## Objective
Design and 3D print a small artifact composed of two or more parts that snap together using the Form 4 SLA printer.
The goal is to design, test, and document a functional snap fit while understanding how material properties, tolerances, and printer settings affect assembly performance and durability.

A small artifact, provided that:
- It demonstrates a working snap fit between two or more components.

- It is not just a plain test block; the design must be creative and/or useful (e.g., a small enclosure, clip, latch, hinge, or functional connector).

- 2–3 student projects will share one build plate.


## Snap Fit Research and Modeling Principles

For this assignment, I decided to model and print a small Kuchi-Kopi action figure, and stand. I chose a cantilever snap fit because the geometry limits the needed material for function and appears like two legs beneath the character when out of the stand. The resource Snap Fit Joints for Plastics recommends a diminishing cross section of the cantilever beam of about 30%. Alongside that, authors detail that stress concentrations can be reduced at the base of the beam using fillets. I will use these recommendations in a double cantilever design fitting within slots. Hubs 'How to Design Parts for SLA 3D printing article details the minimum measurements needed to design the small details making up the figures face. I have decided to use engraved details rather than embossed to allow visual clarity among resin of all one tone on a small part.



**Resources:**   
- https://www.hubs.com/knowledge-base/how-design-parts-sla-3d-printing/
- https://qmolding.com/3d-printing-interlocking-parts/
- Snap Fit Joints for Plastics - Bayer Material Science

## Snap Fit CAD Design  

I began with a simple sketch of the two parts which make up the design. Research informed my design directly surrounding the cantilever; planning the diminishing cross section, minimum dimensions, and potential resources are all pulled from resources above.

**Hand Sketch**  
<img src="L11handsketch.jpg" alt="CAD view 1" width="50%" />
  
I chose to stick directly to the found information and design for H/2 diminishing height of the "cantilever beams." I chose a clearance of 0.04903in based on geometry chosen in the design sketch and these resources as well. Measurements decided upon were then input into the parameter table and the stand design was modeled.

<img src="L11CAD1.png" alt="CAD view 1" width="50%" />  <img src="L11CAD2.png" alt="CAD view 1" width="50%" />  <img src="L11CAD3.png" alt="CAD view 1" width="50%" />   <img src="L11CAD4.png" alt="CAD view 1" width="50%" />  <img src="L11CAD5.png" alt="CAD view 1" width="50%" />  <img src="L11CAD6.png" alt="CAD view 1" width="50%" />  <img src="L11CAD7.png" alt="CAD view 1" width="50%" />  <img src="L11CAD8.png" alt="CAD view 1" width="50%" />  <img src="L11CAD9.png" alt="CAD view 1" width="50%" /><img src="L11CAD10.png" alt="CAD view 1" width="50%" /> <img src="L11CAD11.png" alt="CAD view 1" width="50%" />   <img src="L11CAD12.png" alt="CAD view 1" width="50%" />   <img src="L11CAD13.png" alt="CAD view 1" width="50%" /> <img src="L11CAD14.png" alt="CAD view 1" width="50%" /> 


Measurements surrounding creating a shape which is similar to the original Bob's Burgers Kuchi Kopi Design are kept arbitrary to allow freedom for the design.


<img src="L11CAD15.png" alt="CAD view 1" width="50%" />  <img src="L11CAD16.png" alt="CAD view 1" width="50%" />   <img src="L11CAD17.png" alt="CAD view 1" width="50%" />   <img src="L11CAD18.png" alt="CAD view 1" width="50%" />   <img src="L11CAD19.png" alt="CAD view 1" width="50%" />   

_Documentation from the character model may look strange as I chose to input the measurements once the overall shape was complete to prevent distorting the sketch before the design was complete._

To test the design, I moved the parts to assembly where I noticed the parts did not quite align. This was due to unsymmetrical sketch geometry in the stand, and was revised before converting the files for the final print. Although undocumented, the revised part appeared align and both were converted to STL files for printing.
  
## Preprocessing and 3D Printing

To print this model, I oriented my parts on the plate with classmate Jack Welch. In orientation, I prioritized avoiding supports built on detailed features such as the eyes and on the snap fit feature within the stand. To reduce print time a 0.1mm layer thickness was used. Additionally, a Grey V5 resin was chosen as snap fits require some amount of flexure and clear resin is prone to snapping. Default print settings were accepted and the print was started as seen below.
   
  
**Printing Process Visuals**  
  
<img src="L11PRINT2.jpeg" alt="CAD view 1" width="50%" />  <img src="L11Time_volume.png" alt="CAD view 1" width="50%" />  <img src="L11angle30degree.png" alt="CAD view 1" width="50%" />   <img src="L11printbed.png" alt="CAD view 1" width="50%" />   <img src="L11printname.png" alt="CAD view 1" width="50%" />   <img src="L11supports.png" alt="CAD view 1" width="50%" />   

## Validation
  
**Final Part**  
<img src="L11PRINT1.jpeg" alt="CAD view 1" width="50%" />

I was happy to see that the first and final print of my model fit snugly with no wiggle room and is able to fit and stand stably. If anything, the fit is a bit tight and requires more force than intended to insert and could be increased by a small amount. 

## Post-Processing
**Post Process Visuals**   
<img src="L11PRINT3.jpeg" alt="CAD view 1" width="50%" />   <img src="L11PRINT4.jpeg" alt="CAD view 1" width="50%" />   <img src="L11PRINT5.jpeg" alt="CAD view 1" width="50%" />   


In post processing, parts were washed in the solvent bath and supports were removed simply using wire snippers. Then they were cured for around 10 minutes at 60 degrees Celsius. By the end, I was satisfied with the results and surface finish.
  
## Lessons Learned

SLA snap fits require further design to create flexion because of the parts 100% infill/density. To adjust to this material behavior, I've learned the proportional geometry and stress concentrations must be considered in the fit design. This can be done through the usage of fillets or the diminishing cross section seen in my parts. I was unaware of the minimum dimension for engraved detailed features and will consider using the chosen clearance in the future. Alongside that minimum, I kept most dimensions very close to researched measurements and I believe this aided in the success of the first print. Lastly, I was surprised that the final print was more flexible than initially imagined and will consider that in my future chosen clearances for fit designs.
