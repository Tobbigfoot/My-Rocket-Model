# The base model of the rocket
This file describes the steps taken to model the main blueprint of the rocket (the body, nose cone and the wings) while not covering the interior electronics,. the motor and the nozzle. We used Autodesk Fusion 360 to
model this part. Each subheading represents a separate part created in Fusion, which were connected in an assembly model at the end.   

## Part 1 - The rocket body and wings
### The rocket body
I started with a sketch, sketching two circles with the same center; with their respective diameters of 57mm and 60mm. The 3mm gap in between them will be later used is the only solit, with the interior being hollow and it
will also later be used to connect the nose cone to the main body.

I then extruded the gap between these two circles to a height of 600mm.

### The wings
The wings were created using a sketch on a parallel plane along the vertical edge of the rocket body. I drew a 100mm line along the edge of the rocket body. From the top point of that line I drew another line forming a 45° angle
with the first one. This one I extended to the point where its end point would be 45mm from the first line and 50mm vertically from it. From this point I drew a third 50mm line parallel to the first line, aligning it exactly
with the bottom end line of the rocket. Then I drew a fourth line from the end of the third one up to the start of the first one, closing the trapezoid shape.

With the trapezoid ready to be extruded, I extruded it in a symmetric way, 3mm to each side. After that, I added a 20mm basic fillet on the intersections of lines 2 and 3 of the trapezoid to smooth the aerodynamic shape.
With that, the wing is complete.

Lastly, I applied a circular pattern of a quantity of 3 to the rocket body and the wing, resulting in a rocket body body with 3 aligned wings each 120° from the other. 

**Creating the wing circular pattern**
![Creating the wing circular pattern](<../../images/WhatsApp Image 2026-12-12 at 17.46.47 9.jpeg>)

**The full rocket body and wings**
![The full rocket body and wings](<../../images/WhatsApp Image 2026-12-12 at 17.46.47 10.jpeg>)

