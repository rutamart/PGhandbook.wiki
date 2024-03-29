When importing AutoCAD drawings into 3ds Max, understanding and managing drawing scales is crucial to ensure that the imported geometry appears at the correct size and proportions within the 3D scene. Here you find some important considerations regarding drawing scales when importing from AutoCAD to 3ds Max.

# Programs to use
1. **DWG TrueView** (Free can be used localy) – for making first impresion and checks about dwg files we receive
1. **ZWCAD** (Used in remote PC) – Autocad like app, that lets you draw, change and adapt drawings for you to use in 3DS Max.

# Workflow
## Step 1- Review the file
Open the DWG file in ZWCAD or any other software to review its contents to plan your workflow. 
Important thing to check is complexy of dwg file: details, texts, blocks, hatched and markings so you can remove that all unneded stuff from it, for modeling its not needed to have very detailed drawings imported. 
While these elements may be useful for architectural purposes, they are not always needed for 3D modeling and visualization in 3ds Max.
For example those are texts (1), measurements, hatches (2 and 3), unneded blocks of furniture.

![image](https://github.com/rutamart/PGhandbook/assets/69855725/00f56700-13bd-421e-af23-cb23b7e2b862)


## Step 2 - Remove and purge unused elements
Use the "PURGE" command in AutoCAD to remove any unused blocks, layers, linetypes, and other elements from the DWG file. This helps reduce file size and ensures that only necessary elements are imported into 3ds Max. 

![image](https://github.com/rutamart/PGhandbook/assets/69855725/b969d62c-3b47-4394-bd27-d0c44ddc0e0b)


Also use "SELECT SIMILAR" (for texts, measurements, hatches and etc.) command, it allows you to quickly select objects that share similar properties with a reference object and delete them. This feature is useful for selecting multiple objects of the same type or with similar attributes without having to individually pick each one. For example measurements or texts.

![image](https://github.com/rutamart/PGhandbook/assets/69855725/ebbe818d-8b57-4611-ba44-43cb1b0806c8)

## Step 3 Check for overlapping geometry:
* This step can be completed in 3DS Max, if you have Sini optimization plugins installed. But in ZWCAD you can review for any overlapping block of drawing iterations, or existing and new situation drawings on each other, not checking this can cause issues during import. 

![image](https://github.com/rutamart/PGhandbook/assets/69855725/5b35ba89-dcc9-4392-a278-0ce3f9fdc7e7)
 

* Organize Layers and prepare for importing: Best is to hide unneeded layers (or remove unneeded items), and after all steps in the end copy and SAVE AS (only cleaned drawing) to the new clean file, because AutoCAD and 3ds Max use different coordinate systems by default. 

![Picture2](https://github.com/rutamart/PGhandbook/assets/69855725/088f9450-272d-45d5-87b8-c7a4301a0004)



* You need to ensure that the coordinate systems align correctly during the import process to avoid issues with orientation, shaped/curved lines quality and placement of objects.

![image](https://github.com/rutamart/PGhandbook/assets/69855725/aa06df48-2fde-4edf-a1e5-b0eaf11721eb)


* Also making sure that drawing is close to the center of coordinates (this part is important for optimal modeling process before moving to the next last step).

## Step 4 Unit conversion and scaling
* Unit Conversion: AutoCAD and 3ds Max use different default units. AutoCAD typically uses units like inches, feet, or milimeters, while 3ds Max uses generic units, which can represent any physical unit. It's essential to set the correct units in both programs before importing to ensure accurate scaling.
* Scaling Factor: Depending on the scale of the AutoCAD drawing and the units used in both AutoCAD and 3ds Max, you may need to apply a scaling factor during the import process. This scaling factor compensates for any differences in units and ensures that the imported geometry appears at the correct size within the 3D scene. You must check units used in drawing to select them in pop-up window you see in 3Ds Max when importing drawing.

![Picture1](https://github.com/rutamart/PGhandbook/assets/69855725/4f607c73-e80e-45e8-9d78-07ebc97805dd)

# Final tips
* Most common mistakes people make when importing are:
* Incorrect unit settings when importing. This also includes ignoring scale factors.
* Improper layer management. Leaving unneeded layers.
* Ignoring cleanup steps. Not cleaning file at all, leaving trash objects and etc.
* Coordinate system mismatch, drawings gets jaged or bad when far from cordinate center in 3Ds Max.
* By avoiding these common mistakes and following best practices for importing AutoCAD drawings into 3ds Max, you can ensure a smoother and more accurate transition from 2D drawings to 3D models.
