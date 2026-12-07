# EX No.4.1. CUT SECTION OF SOLIDS
## DATE:5/12/2026

## AIM
To1 create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
STEP-1: Start the sketch command

Open the Fusion and click File > New Design.
Check the unit is mm in the document settings.
Save the file with the name ec-4.1.
Select Create Sketch.

STEP-2: Select the sketch plane

Select the TOP (XY) plane.

STEP-3: Create the flange sketch

Select Sketch > Circle > Center Diameter Circle.
Now hover over the origin of the sketch. You should see the cursor snap to this location.
Click once to begin placing the circle.
Type the Tab button and enter the value dia 50 mm.
Click again to place the circle.
Draw one more circle on the left side of the origin on the horizontal line. Type the Tab button and enter the value dia 30 mm.
Select Sketch > Dimension and give the distance between the origin and this small circle as 35 mm.
Do the same for the right side with dia 30 mm and 35 mm distance. Now the total length is 100 mm (35 + 35 + R15 + R15).
Select Sketch > Line and draw the two straight lines on the top and bottom, joining the small circle and the big circle. Hover the cursor and see the tangent sign, then click.
Select Sketch > Trim and remove the extra arc portion of the circles inside the shape, so the flange is one closed profile. Keep the full dia 50 circle as it is for the next step if you want, or draw it again later.
Select Sketch > Circle > Center Diameter Circle.
Hover over the center of the left small circle. You should see the cursor snap to this location.
Click once and type the Tab button and enter the value dia 12 mm.
Do the same for the right small circle with dia 12 mm.
Click Finish Sketch after completing.
<img width="518" height="567" alt="Screenshot 2026-12-07 211716" src="https://github.com/user-attachments/assets/bddb525c-fc50-4e44-be93-65df13ab09fc" />
<img width="370" height="467" alt="Screenshot 2026-12-07 211722" src="https://github.com/user-attachments/assets/c863df05-151b-4e55-9810-6ce85e983adf" />
<img width="616" height="312" alt="Screenshot 2026-12-07 211734" src="https://github.com/user-attachments/assets/2f9e1ae4-ecb2-4939-a1c8-4e6ed16de656" />




STEP-4: Extrude the flange

Select Extrude.
Select the flange profile only. Don't select the two dia 12 mm circles, because the holes should be open.
Click again to place the value.
Type in the value of 10 mm.
Press ENTER to accept the value.

STEP-5: Start the sketch command

Select Sketch > Create Sketch.

STEP-6: Select the sketch plane

Select the TOP SURFACE of the flange.

STEP-7: Create the circle for the boss

Select Sketch > Circle > Center Diameter Circle.
Now hover over the origin of the sketch. You should see the cursor snap to this location.
Click once to begin placing the circle.
Type the Tab button and enter the value dia 50 mm.
Click again to place the circle.
Click Finish Sketch after completing.

STEP-8: Extrude the boss

Select Extrude.
Select the dia 50 mm circle sketch.
Click again to place the value.
Type in the value of 28 mm. Now the total height is 38 mm (10 mm flange and 28 mm boss).
Choose the operation JOIN so it become one body.
Press ENTER to accept the value.

STEP-9: Start a new sketch for the through hole

Select Create Sketch.
Select the TOP SURFACE of the boss.

STEP-10: Create the circle for the through hole

Select Sketch > Circle > Center Diameter Circle.
Now hover over the origin of the sketch. You should see the cursor snap to this location.
Click once to begin placing the circle.
Type the Tab button and enter the value dia 20 mm.
Click again to place the circle.
Click Finish Sketch after completing.

STEP-11: Cut the through hole

Select Extrude.
Select the dia 20 mm circle sketch.
Change the operation to CUT.
Choose the distance as ALL and check the direction is going downward.
Press ENTER to accept the value.
Now the hole is going through the full body from top to bottom.

STEP-12: Start a new sketch for the counterbore

Select Create Sketch.
Select the TOP SURFACE of the boss again.

STEP-13: Create the circle for the counterbore

Select Sketch > Circle > Center Diameter Circle.
Now hover over the origin of the sketch. You should see the cursor snap to this location.
Click once to begin placing the circle.
Type the Tab button and enter the value dia 30 mm.
Click again to place the circle.
Click Finish Sketch after completing.

STEP-14: Cut the counterbore

Select Extrude.
Select the ring between the dia 30 mm and dia 20 mm circles (don't select the inner dia 20 mm part).
Change the operation to CUT.
Type in the value of 6 mm.
Press ENTER to accept the value.
Now you can see the step inside the boss, same as the 3D model.

STEP-15: Start a new sketch for the side hole

Select Create Sketch.
Select the RIGHT plane from the origin folder in the browser (the plane which is standing and facing the side of the boss).

STEP-16: Create the circle for the side hole

Select Sketch > Circle > Center Diameter Circle.
Hover over the vertical line passing through the origin. You should see the cursor snap to the line.
Click once to begin placing the circle at the height of 26 mm from the bottom of the flange.
Type the Tab button and enter the value dia 6 mm.
Select Sketch > Dimension and give 26 mm from the bottom edge to the center of the circle.
Click Finish Sketch after completing.

STEP-17: Cut the side hole

Select Extrude.
Select the dia 6 mm circle sketch.
Change the operation to CUT.
Choose the direction towards the left side of the boss (same side as in your front view).
Type in the value of 25 mm, so it start from the center and go out through the wall of the boss.
Press ENTER to accept the value.
Now the small hole is open into the dia 20 mm bore.

STEP-18: Check the model

Rotate the model and check the two dia 12 mm holes are open on both side of the flange.
Check the dia 20 mm hole is going fully through the body.
Check the counterbore step and the dia 6 mm side hole are visible from the top.
Check the total length is 100 mm and the total height is 38 mm.
Save the file.
<img width="502" height="570" alt="Screenshot 2026-12-07 211729" src="https://github.com/user-attachments/assets/591c3665-c4c7-48fb-9d62-652cf2cdee2e" />


STEP-19: Start the drawing
<img width="503" height="531" alt="Screenshot 2026-12-07 211738" src="https://github.com/user-attachments/assets/d423b980-b664-4584-923d-b347c2a20e60" />


Go to File > New Drawing > From Design.
Choose the standard ISO, sheet size A3 or A4, and scale 1:1.
Click OK.

STEP-20: Place the views

Select Create > Base View and choose the FRONT view. Place it on the upper left side of the sheet.
Click OK.
Select Projected View and pull the mouse downward to make the top view.
Click again to place it and press ENTER.
Select Projected View again and pull the mouse to the right of the front view to make the side view.
Select Base View again, choose the isometric view and place it on the lower right side of the sheet.

STEP-21: Show hidden lines and center lines

Double click each view and choose the display style Visible and Hidden Lines.
Select Geometry > Center Mark and click the two dia 12 mm holes and the center of the bore in the top view.
Select Geometry > Centerline and draw the center line of the bore in the front view and the side view.
Draw the center line of the dia 6 mm hole also.

STEP-22: Add the dimensions

Select Dimensions > Dimension.
In the front view, click the two ends of the flange and add 100 mm length.
In the side view, add the width dia 50, the height 38 mm and the hole position 26 mm.
Click the small hole in the side view and add dia 6.
In the top view, click the top and bottom edge of the flange and add 47.92 mm.
Click the counterbore and add dia 30, click the bore and add dia 20.
Click the flange holes and add dia 12, click the round end and add R 15.
Move the dimensions little bit away from the views so they don't touch the lines.

STEP-23: Fill the title block

Double click the title block.
Type your name Vijay Anand R, the date and the part name ec-4.1.
Check the sheet number show 1/1.

STEP-24: Save and export

Click Save to save the drawing.
Select Export > Export PDF.
Type the file name ec-4.1 and click Save.
Open the PDF once and check everything is correct
## SKETCHES:
<img width="1906" height="977" alt="Screenshot 2026-12-05 224258" src="https://github.com/user-attachments/assets/bd66e8fe-8c7a-44e3-9580-c0ae798ebdc8" />

## OUTPUT:
<img width="1021" height="727" alt="Screenshot 2026-12-05 224503" src="https://github.com/user-attachments/assets/0b8fdb37-5d02-4656-a523-bd571932a4b2" />

## RESULT:

Thus, the cut section for solid model is created.

