# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.
## DATE:05.10.2026
## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE

STEP 1: Create a New Sketch and Construction Reference
Click Create Sketch and select the XY Plane.
Select the Line tool (L) and enable Construction mode (X).
Draw a vertical construction centerline passing through the origin.
Draw horizontal construction lines to mark key height positions relative to the main center
origin:
Top Center: Vertical offset of 65 mm above the center origin.
Side Centers: Vertical offset of 26 mm below the center origin.
Bottom Center: Vertical offset of 26 mm + 24 mm = 50 mm below the center origin.
Add horizontal construction dimensions for the side centers: 47 mm left and right of the
vertical centerline.
<img width="272" height="407" alt="Screenshot 2026-10-05 111454" src="https://github.com/user-attachments/assets/61475409-a7ca-4b06-b9e4-cf832f9002ab" />



STEP 2: Draw Central Geometry
Switch back to normal lines (X to toggle off Construction).
Central Pitch Circles & Slots:
Draw two concentric reference circles from the main center: Ø40 mm and Ø66 mm.
Create the internal cutout feature with internal rounded slots of radius R6 mm arrayed
centrally around the Ø40 mm / Ø66 mm reference geometry using Circular Pattern.

STEP 3: Draw Top, Bottom, and Side Circular Hubs
Top Circles:
Center at (0, 65):
Inner hole: Ø20 mm
Outer arc/circle: Ø32 mm (Radius 16 mm)
Bottom Circles:
Center at (0, -50):
Inner hole: Ø10 mm
Outer arc/circle: Ø20 mm (Radius 10 mm)
Left & Right Side Circles:
Centers at (-47, -26) and (47, -26):
Inner holes: Ø7 mm (Radius 3.5 mm / labeled as R7 on inner circle)
Outer arcs/circles: R10 mm (Ø20 mm)

STEP 4: Add Connecting Tangent Arcs
Upper Outer Arcs:
Use the 3-Point Arc or Circle tool to draw arcs connecting the top outer circle (Ø32) to the
central body region on both sides.
Apply a Tangent Constraint between each arc and the adjacent circles/arcs.
Dimension both upper connecting arcs to R64 mm.
Lower Outer Arcs (Side to Bottom):
Draw arcs connecting the side outer circles (R10) to the bottom outer circle (Ø20).
Apply Tangent Constraints to all intersections.
Dimension both lower connecting arcs to R20 mm.
Mid Outer Arcs (Side to Central Body):
Connect the side outer arcs (R10) upward towards the main body with arcs of R20 mm,
maintaining Tangent relationships on both sides

<img width="580" height="914" alt="WhatsApp Image 2026-10-07 at 10 25 49 PM (1)" src="https://github.com/user-attachments/assets/487e137b-86ba-4745-9d8b-6e0eb20ec043" />



STEP 5: Trim and Finalize
Select the Trim tool (T).
Trim away all internal overlapping circular arc segments so that only the outer boundary and
specified inner profile holes remain.
<img width="210" height="252" alt="Screenshot 2026-10-05 111509" src="https://github.com/user-attachments/assets/6e6d502e-d3e4-41db-b0e1-c7aa2bd648b5" />

<img width="662" height="272" alt="WhatsApp Image 2026-10-07 at 10 25 49 PM" src="https://github.com/user-attachments/assets/9312e408-7656-4f31-aa7c-ebe42344fdf5" />



STEP 6: After finishing the sketch use finish sketch option to finalize the sketch.
<img width="658" height="770" alt="WhatsApp Image 2026-10-07 at 10 25 50 PM" src="https://github.com/user-attachments/assets/0fcd291b-7643-4351-a147-475c326d6466" />


STEP 7: After finishing the sketch switch to drawing mode to plot the sketch in ISO standard
OUTPUT:
<img width="881" height="625" alt="Screenshot 2026-10-05 103652" src="https://github.com/user-attachments/assets/5e4b0a38-a9de-40da-bb56-d9ea9f739b46" />


RESULT:
<img width="490" height="364" alt="WhatsApp Image 2026-10-07 at 10 34 44 PM" src="https://github.com/user-attachments/assets/1334af2e-4dba-4f68-bc65-7f5f56d19272" />



Thus the given sketch is drawn and drafted using fusion 360 tool







