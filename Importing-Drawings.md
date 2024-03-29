When importing AutoCAD drawings into 3ds Max, understanding and managing drawing scales is crucial to ensure that the imported geometry appears at the correct size and proportions within the 3D scene. Here you find some important considerations regarding drawing scales when importing from AutoCAD to 3ds Max.

# Programs to use
1. **DWG TrueView** (Free can be used localy) – for making first impresion and checks about dwg files we receive
1. **ZWCAD** (Used in remote PC) – Autocad like app, that lets you draw, change and adapt drawings for you to use in 3DS Max.

# Steps
## Step1- Review the file
Open the DWG file in ZWCAD or any other software to review its contents to plan your workflow. 
Important thing to check is complexy of dwg file: details, texts, blocks, hatched and markings so you can remove that all unneded stuff from it, for modeling its not needed to have very detailed drawings imported. 
While these elements may be useful for architectural purposes, they are not always needed for 3D modeling and visualization in 3ds Max.
For example those are texts (1), measurements, hatches (2 and 3), unneded blocks of furniture.

![image](https://github.com/rutamart/PGhandbook/assets/69855725/00f56700-13bd-421e-af23-cb23b7e2b862)


## Step2 - Remove and purge unused elements
Use the "PURGE" command in AutoCAD to remove any unused blocks, layers, linetypes, and other elements from the DWG file. This helps reduce file size and ensures that only necessary elements are imported into 3ds Max. 

![image](https://github.com/rutamart/PGhandbook/assets/69855725/b969d62c-3b47-4394-bd27-d0c44ddc0e0b)


Also use "SELECT SIMILAR" (for texts, measurements, hatches and etc.) command, it allows you to quickly select objects that share similar properties with a reference object and delete them. This feature is useful for selecting multiple objects of the same type or with similar attributes without having to individually pick each one. For example measurements or texts.

![image](https://github.com/rutamart/PGhandbook/assets/69855725/ebbe818d-8b57-4611-ba44-43cb1b0806c8)

## Step3
## Step4
# Final tips