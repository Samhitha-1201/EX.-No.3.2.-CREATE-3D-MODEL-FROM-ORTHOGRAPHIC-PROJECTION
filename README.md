# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 28-11-2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Step-1: Start Sketch command and Select the Plane  
1. Open Autodesk Fusion 360.
2. Create a new design file.
3. Click on Create Sketch.
4. Select the Front(XZ) Plane.

<img width="1920" height="1080" alt="Screenshot 2026-10-11 204032" src="https://github.com/user-attachments/assets/16958674-de3b-49a1-a94e-89c1c93f107f" />

   
### Step-2: Create the Curved Portion  
1. Select the Circle > Center Diameter Circle  tool from the Sketch toolbar.
2. Draw the circle of radius to 220 mm with origin as center.
3. Use the line tool to make the circle a semi circle and use the Trim tool to trim the unnecessary parts .
4. Select the Rectangle  tool.
5. Draw a rectangular opening at the centre of the curved portion.
6. Set the length to 120 mm and the width to 60 mm.
7. Use the Trim tool to cut the unnecessary parts.
8. Click Finish Sketch to complete the front profile. 

<img width="1153" height="608" alt="Screenshot (20)" src="https://github.com/user-attachments/assets/1e59e26d-ecb4-4737-a3c3-31291da8645c" />

<img width="1920" height="1080" alt="Screenshot (21)" src="https://github.com/user-attachments/assets/178e896b-0ba5-456c-8c29-003752c1ce92" />

<img width="496" height="983" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/e800238c-0f48-4a3f-b95a-d59526315557" />

  
### Step-3: Extrude the Profile 
1. Select the Extrude command from the Solid toolbar.
2. Choose the profile.
3. Enter the extrusion distance as 150mm.
4. Press Enter to complete the extrusion.
	
<img width="830" height="774" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/12b6e937-37ff-4449-861f-950524089383" />

	
### Step-4: Create a new Offset Plane
1. Click Construct > Offset plane from the solid toolbar.
2. Then select the Left(YZ) plane.
3. Set the offset distance to 60mm.
4. Press Enter.

<img width="637" height="567" alt="WhatsApp Image 2026-11-29 at 15 52 36" src="https://github.com/user-attachments/assets/d0a827b6-6ea1-4ad5-b714-f81c256e75e9" />

	
### Step-5: Sketch on the new Offset Plane
1. Click Create Sketch and Select the newly created offset plane.
2. Select the Rectangle  tool.
3. Draw a Rectangle at the base of the surface
4. Set the length to 120 mm and the width to 30 mm.
5. Click Finish Sketch.

<img width="1002" height="503" alt="Screenshot (23)" src="https://github.com/user-attachments/assets/436df24a-2fc8-43ca-9c9e-42ab55f03bf8" />

   
### Step-6: Extrude the Profile
1. Select the Extrude command from the Solid toolbar.
2. Select the rectangular sketch.
3. Enter 150 mm as the extrusion distance.
4. Press Enter to complete the extrusion.

<img width="830" height="774" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/12b6e937-37ff-4449-861f-950524089383" />
   
### Step-7: Fillet
1. Click the Fillet from the solid toolbar.
2. Select the both sides from the rectangular profile that need to be filleted.
3. Type the fillet radius as 60 mm and press enter.

<img width="613" height="607" alt="WhatsApp Image 2026-11-29 at 15 55 23" src="https://github.com/user-attachments/assets/8af1e585-22d9-4724-ad78-4ef148f617b3" />

  
### Step-8:  Create the Circular Hole 
1. Select Sketch > Create Sketch.
2. Choose the top surface of the side profile.
3. Select Circle > Center Diameter Circle.
4. Draw a circle of diameter of 40 mm at the center of the side profile.
5. Maintain an origin-to-centre distance of 150mm.

<img width="1153" height="608" alt="Screenshot (20)" src="https://github.com/user-attachments/assets/b1db8192-2cee-4d71-8004-f1524d6d9c76" />


### Step-9: Mirror
1. Click Create > Mirror from the solid toolbar.
2. Select the profile at the side and select the left(YZ) plane as the mirror plane.
3. Press Enter to mirror.

<img width="948" height="833" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/c2915199-9b8e-4054-9721-c908c303d1ca" />

  
### Step-10: Create the Centre Hole

1. Select Sketch > Create Sketch.
2. Choose the top surface of the model as the sketch plane.
3. Select Circle > Center Diameter Circle.
4. Using the Center Diameter Circle tool ,draw a circle with origin as the centre.
5. Set its diameter to 20 mm.
6. Click Finish Sketch.

<img width="1153" height="608" alt="Screenshot (20)" src="https://github.com/user-attachments/assets/b1db8192-2cee-4d71-8004-f1524d6d9c76" />

### Step-11: Extrude the Profile
1. Select the Extrude command from the Solid toolbar.
2. Select the circular sketch.
3. Change the operation to Cut.
4. Set the extent to Through All.
5. Press Enter to create the hole.
### Step-12: Create drawing file
1. Click File > New > Drawing
2. Place the required views of the projection.
3. Mark the dimensions.

<img width="330" height="391" alt="WhatsApp Image 2026-11-29 at 15 59 20" src="https://github.com/user-attachments/assets/83c6d198-a7ef-4156-8a81-6175f4d96b21" />

<img width="1045" height="697" alt="{9E6E5DFA-D5CE-4169-AEEE-54BF8D2EBD90}" src="https://github.com/user-attachments/assets/6a41d674-1f25-4c52-bf02-7a78f942775f" />


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

## OUTPUT:

<img width="1008" height="713" alt="{5719309C-A0E8-4A18-84D1-33C6ADB797DD}" src="https://github.com/user-attachments/assets/597979a5-0f50-4b14-89b8-0ecd2d2a93c7" />


## RESULT:
Thus, 3D model is created from orthographic projection.



