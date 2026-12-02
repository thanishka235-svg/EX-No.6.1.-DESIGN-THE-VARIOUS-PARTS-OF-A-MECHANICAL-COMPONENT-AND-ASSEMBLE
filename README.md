# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:19/11/2026
NAME: THANISHKA S REF NO: 26014076

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
### STEP 1:  Import & Scale Your Drawing

1. Open a new design in Fusion 360 and click Save (name it Geared Gripper).
2. Click Insert (top right toolbar) → Canvas.
3. Select your drawing image from your computer, click the Front Plane (vertical blue/red grid), and click OK.
4. In the Browser (left panel), expand the Canvases folder.
5. Right-click your image name and select Calibrate.
6. Click the far-left edge of the jaw tip, then click the far-right edge of the handle tip.
7. Type 212.11 and press Enter (your drawing is now 1:1 real-world size).

### STEP 2:  Generate the Two Gears

1. Click the Utilities tab at the top → Add-Ins → Scripts and Add-Ins.
2. Scroll down to SpurGear, click it, and click Run.
3. Enter these settings:
	• Module: 1.5
	• Number of Teeth: 16
	• Gear Thickness: 5 mm
	• Hole Diameter: 6 mm
4. Click OK to create Gear 1.
5. Press M (Move/Copy), check Create Copy, and drag the second gear straight down until its teeth touch Gear 1 cleanly.
6. Line both gears up directly over the two gears in your background image.

### STEP 3:  Trace & Extrude the Parts
1. Create the 2 Jaws:
	• Click Create Sketch → click the flat face of the top gear.
	• Use the Line (L) and Circle (C) tools to trace the top jaw outline and its 3 small holes.
	• Press E (Extrude), select the jaw shape, set distance to 5 mm, and set Operation to Join (this merges the jaw to the top gear).
	• Repeat on the bottom gear for the lower jaw.
2. Create the 2 Handles:
	• Click Create Sketch → click the Front Plane.
	• Trace the top handle and bottom handle shapes using Line (L) and Arc tools, plus the circular pivot holes.
	• Press E (Extrude), select both handle profiles, set distance to 8 mm, and set Operation to New Component.
3. Create the 4 Connecting Links:
	• Click Create Sketch → click the front face of the top handle.
	• Click Create → Slot → Center to Center Slot, click the center of the jaw pivot hole, and click the center of the handle pivot hole.
	• Press E (Extrude) to 3 mm as a New Component.
	• Repeat for the bottom link, then mirror both to the back side of the handles.
4. Create the Front & Back Frame Plates:
	• Click Create Sketch → click the front face of the gears.
	• Trace the central bracket plate that covers the 4 main pivot holes, and draw 6 mm circles at each pivot hole.
	• Press E (Extrude) to 3 mm as a New Component.
	• Copy (M → Create Copy) this plate to the back side so the total thickness from front to back is 23 mm.
We place the base model onto the X-Y plane.

### STEP 4: Add Pivot Pins & Make It Move

1. Add Pins:
	• Click Create Sketch on the front frame plate, draw 6 mm circles inside every pivot hole, and press E (Extrude) 23 mm through the assembly as New Components.
2. Lock the Frame:
	• In the left Browser, right-click the front frame plate and click Ground (a pushpin icon appears).
3. Connect Moving Joints:
	• Press J (Joint).
	• Click the center of the top jaw hole, then click the matching frame plate hole.
	• Go to the Motion tab in the pop-up window, select Revolute, and click OK.
	• Repeat J (Revolute) for the bottom jaw, both handles, and all 4 links.
4. Sync the Gears:
	• Click Assemble → Motion Link.
	• Select the Revolute joint of the top jaw and the Revolute joint of the bottom jaw.
	• Check Reverse and click OK—dragging one handle will now open and close both jaws together. 

### STEP 5: 
We follow the same steps for aligning the components onto their respective  slots on the base component.

### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 

<img width="866" height="602" alt="Screenshot 2026-11-30 222803" src="https://github.com/user-attachments/assets/00474141-ae6c-45c3-ab94-15d3ba011149" />

## OUTPUT:
<img width="973" height="683" alt="Screenshot 2026-12-01 075853" src="https://github.com/user-attachments/assets/53dc737f-3470-45a1-bd96-0d53a010c5af" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
