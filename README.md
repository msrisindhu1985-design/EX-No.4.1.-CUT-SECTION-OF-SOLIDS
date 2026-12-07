# EX No.4.1. CUT SECTION OF SOLIDS
## DATE:10/11/2026
### NAME:DHARSHINI S.S
### REF NO: 26019502

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

### Step 1: Create the Base Flange

 1.Start a Sketch: Click Create Sketch and select the Front (XZ) Plane (or any vertical plane).
 2.Draw Circles: 
    • Draw a center circle at the origin with a diameter of 50 mm (or two R15 mm arcs at the ends). 
    • Place two points vertically aligned with the origin—one 35 mm above and one 35 mm below (70 mm total spacing). 
    • Draw two 30 mm diameter (R15 mm) outer circles and two 12 mm diameter inner holes centered on those two points.
 3.Connect Tangents: Use the Line tool to connect the outer edges of the 50 mm center circle to the top and bottom R15 mm circles. Apply Tangent constraints to all four contact points.
 4.Extrude: Finish the sketch, select the flange profile (excluding the two 12 mm holes), and Extrude it forward by 10 mm.

![image](https://user-images.githubusercontent.com/113594316/198825274-c6a8d3ee-fb19-4641-b915-8d2e000c40a8.png)

### Step 2: Extrude the Cylindrical Boss

1.New Sketch: Select the front face of the 10 mm flange and click Create Sketch.
2.Draw Boss Circle: Draw a circle centered at the origin with a diameter of 50 mm.
3.Extrude: Finish the sketch and Extrude this circle forward by 28 mm (Join operation). The total thickness from the back face to the front of the boss is now 38 mm

![image](https://user-images.githubusercontent.com/113594316/198825301-194365b4-69d2-42ad-8545-a68d3ca1f442.png)

### Step 3: Add the Counterbored Center Hole

 1.Activate Hole Tool: Go to Create > Hole (or press H).
 2.Select Placement: Click the front flat face of the 50 mm boss and snap the center point to the origin.
 3.Set Hole Parameters:
   • Extents: All (cuts completely through the 38 mm body). 
   • Hole Type: Counterbore. 
   • Counterbore Diameter: 30 mm.
   • Counterbore Depth: 6 mm.
   • Hole Diameter: 20 mm.
 4.Click OK to cut the hole.

![image](https://user-images.githubusercontent.com/113594316/198825328-205fac21-1322-4d67-894b-6fd92e454e26.png)

### Step 4: Add the Top Oil/Pin Hole (Ø6 mm)

 1.Create Tangent Plane: Go to Construct > Tangent Plane, click the outer cylindrical surface of the 50 mm boss, and set the angle so the plane sits horizontally on top (0°).
 2.Sketch the Hole Center: Click Create Sketch on this new tangent plane. Place a Point aligned with the vertical center axis, dimensioned 12 mm back from the front face of the boss.
 3.Cut the Hole: Finish the sketch and use the Hole tool (or Extrude Cut) with a diameter of 6 mm, cutting downward until it breaks into the 20 mm inner bore (To Object -> inner bore wall).

![image](https://user-images.githubusercontent.com/113594316/198825337-455049de-f053-48b8-9dd0-ebeb189c0dde.png)

## INPUT:
<img width="755" height="581" alt="Screenshot 2026-12-06 135328" src="https://github.com/user-attachments/assets/e0c3a0d9-f3d7-4e76-be5d-d3a727b4b0f1" />

## OUTPUT:
<img width="736" height="512" alt="Screenshot 2026-12-06 140242" src="https://github.com/user-attachments/assets/003f6906-8477-438e-89bc-66bc108b9e37" />

## RESULT:

Thus, the cut section for solid model is created.

