# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:06-12-2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Set Units & Create the Base Flange
In the left Browser tree, hover over Document Settings, click the Change Active Units icon next to Units, choose Millimeter (mm) and click OK.

On the Design top toolbar, go to the Solid tab and click Create Sketch (the green plus icon on a grid), then click the horizontal XY Plane .

Click Create > Circle > Center Diameter Circle on the toolbar:
Click the center origin and draw a circle with diameter 40 mm (inner reference) or directly lay out the outer mounting circles:

Place two circles 50 mm to the left and 50 mm to the right of the origin (100 mm center-to-center) with a diameter of 24 mm (R12), plus two concentric inner circles of diameter 10 mm ).

Place two circles 38 mm above and 38 mm below the origin (76 mm center-to-center) with diameters of 20 mm and 24 mm, plus two concentric inner circles of diameter 10 mm .

Click Create > Line and Create > Arc > Tangent Arc to connect the outer arcs smoothly into a closed base outline (120 mm overall length by 90 mm overall width).

Click the green Finish Sketch button on the top right of the toolbar.

Click Create > Extrude on the Solid toolbar, click the base flange profile (leaving the six 10 mm holes unselected), type 15 mm in the Distance box, verify Operation is set to New Body, and click OK.

2. Cut the Bottom Counterbore Recess
Click the bottom face of the ViewCube in the top-right corner of the canvas to look at the underside of the base.

Click Create Sketch and click the flat Bottom Face of the base flange.

Click Create > Circle > Center Diameter Circle, click the center origin, type 110 mm, and click Finish Sketch.

Click Create > Extrude, click inside the 110 mm circle, type -3 mm in the Distance box, confirm Operation changes to Cut, and click OK.

<img width="627" height="680" alt="Screenshot 2026-12-06 140441" src="https://github.com/user-attachments/assets/e117da00-4ce6-4c6b-aa32-45fba9ac5943" />

3. Build the Central Cylindrical Boss
Click the Home icon next to the ViewCube to return to the isometric view.

Click Create Sketch and click the flat Top Face of the 15 mm base flange.

Click Create > Circle > Center Diameter Circle, click the center origin, type 55 mm (Ø55), and click Finish Sketch.

Click Create > Extrude, select the 55 mm circle, type 50 mm in the Distance box (bringing total height from the bottom to 65 mm), set Operation to Join, and click OK.

4. Create the Tapered Side Ribs / Wings
Click Create Sketch and select the flat Top Face of the 15 mm base flange.

Click Create > Circle > Center Diameter Circle and draw two circles 50 mm to the left and right of the center (100 mm apart) with a diameter of 24 mm (R12 / outer boss profile).

Click Create > Line and draw four lines connecting the outer edges of the 55 mm central cylinder tangentially to the two side circles (use Constraints > Tangent on the toolbar if needed).

Click Finish Sketch.
<img width="457" height="215" alt="Screenshot 2026-11-30 183612" src="https://github.com/user-attachments/assets/e6df2b44-20bf-439f-9922-3eaf1f56bf07" />


Click Create > Extrude, select the two side wing profiles, type 25 mm for Distance (reaching 40 mm above the bottom face), set Operation to Join, and click OK.

To cut the 120° angled taper seen in Section A-A:
Click Create Sketch and select the vertical XZ Plane .

Click Create > Slice in the Sketch Palette on the right so you can see the cross-section clearly.

Click Create > Line and draw the two angled cut triangles starting from the top outer edge of the 55 mm cylinder down to the outer edge of the base flange (120° included angle between the two slopes).

Click Finish Sketch, click Create > Extrude, select both triangular cut profiles, set Direction to Symmetric, set Extent Type to All, verify Operation is Cut, and click OK.

5. Cut the Central Stepped Bore & Internal Cross Ribs
Click Create Sketch and select the flat Top Face of the 55 mm central cylinder.

Click Create > Circle > Center Diameter Circle and draw two circles at the center: 46 mm (Ø46) and 40 mm (Ø40).Click Finish Sketch.
Click Create > Extrude, select the inner 40 mm circle, type -15 mm for Distance, set Operation to Cut, and click OK.

Click Create Sketch on the newly formed floor inside the cylinder:
Click Create > Circle > Center Diameter Circle and draw two center circles: 20 mm (Ø20) and 10 mm (Ø10).

Click Create > Rectangle > Center Rectangle (twice) to draw two intersecting 5 mm wide crossbars extending from the 20 mm circle out to the 40 mm inner wall, then use Modify > Trim to clean up overlapping lines inside the 20 mm hub.Click Finish Sketch.

Click Create > Extrude, select the open pockets between the 5 mm cross ribs (leaving the 20 mm center hub and 5 mm ribs untouched), type -5 mm for Distance (total 20 mm depth from top), set Operation to Cut, and click OK.

Expand the Sketches folder in the left Browser, click the eye icon next to that last sketch to make it visible again, click Create > Extrude, select the center 10 mm circle (Ø10), set Extent Type to All, set Operation to Cut, and click OK.

Rotate to the bottom view, click Create Sketch on the bottom 110 mm recess face, draw a 30 mm center circle, click Finish Sketch, and use Create > Extrude with Distance set to -30 mm (Cut) to create the bottom bore shown in Section A-A.

6. Drill the Two Side Mounting Holes (2-Ø12)
Click Create Sketch and select the flat horizontal top face of the side wings (at the 40 mm height level).

Click Create > Circle > Center Diameter Circle and draw two 12 mm (2-Ø12) circles centered on the horizontal axis (aligned with the side bosses).Click Finish Sketch.

Click Create > Extrude, select both 12 mm circles, type -30 mm for Distance, confirm Operation is Cut, and click OK.

7. Apply Fillets (R2)
On the Solid toolbar, click Modify > Fillet.Type 2 mm (R2) in the Radius box.

Click on all sharp edges where the central cylinder, side wings, and mounting ears meet the top of the base flange, as well as the internal pocket corners shown in Section A-A, Section B-B, and Section C-C.

Click OK to complete the model.
8.click from design and mark the dimensions.

<img width="263" height="538" alt="Screenshot 2026-12-06 161046" src="https://github.com/user-attachments/assets/4158c6ef-88b5-4b97-a84e-4c697473bf82" />


## INPUT

<img width="970" height="680" alt="Screenshot 2026-12-06 170545" src="https://github.com/user-attachments/assets/36388f2a-a132-4ec5-bb0b-1e7c70cb4624" />


## OUTPUT

<img width="673" height="818" alt="Screenshot 2026-12-06 164538" src="https://github.com/user-attachments/assets/f278786f-4eff-4e1c-8ea5-21d414de3cb2" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.


