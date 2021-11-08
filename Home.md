Welcome to the Img_valid_app wiki!

# Classification options (tabs)
The software is designed for two types of image annotation:
(1) **Time-series error quantification**: this option is used to validate the output of automated classifier on the yes/no (or correct/incorrect) basis. 
(2) **Taxonomic identification (phytoplankton or zooplankton)**: this option is used for manual classification of organisms from the images captured by the camera.

**TO START: Select the appropriate tab to begin your project.**


# Time-series error quantification (tab 1)
## Image classification
1) Provide the path to the (Test_ErrorQuantification) folder **containing** taxa-specific subfolders (and **NOT** the path to the taxa-specific folder itself!). A dialogue window will appear to confirm the selection of the directory. Click ‘_Confirm_’.

2) Click **‘Select Organism’** and select the taxon for image annotation.

3) If you are starting a new annotation effort, click ‘Start new effort’ and input your name when prompted. The username is used to create the output file – please keep it consistent. 
If you want to continue with an ongoing annotation, select ‘Continue existing effort’ and select the existing, species-specific output file when prompted. 

4) Proceed with image annotation. If the image is correctly classified– click 'YES (y)'
If the classification is incorrect, click

_**'NO - other (n)'**_ 

if the imaged organism can be clearly identified as another taxon, i.e. a living organism which can be with confidence identified to at least a taxonomic group level.
OR

_**'NO - can't identify (0)'**_ 

if the image can't be unequivocally classified as any taxa, i.e. a non-living particle or bad quality image.

5) You can stop image annotation at any point by simply quitting the program. The annotations are saved continuously in the output file. Note, switching to another classification tab ends the current annotation effort. 

## Output file
The output file is located in the (Test_ErrorQuantification) folder containing taxa-specific image folders for validation, i.e. the directory provided in step (1). Output files are generated individually for each classified species/taxon. The file name has the following format: 

\<Classified taxon>**_labels_date**\<start date of annotation effort: YYYYMMDD>**_**\<user name>**.csv**

The software saves the annotations on one-by-one basis. This means you can exit the program at any point and continue with your annotation effort later. 


# Taxonomic identification: Phytoplankton (tab 2) or zooplankton (tab 3)
## Image classification
1) Provide the path to the (Test_Identification) folder **containing all images**. A dialogue window will appear to confirm the selection of the directory. Click _‘Confirm’_.

2) If you are starting a new annotation effort, click _‘Start new effort’_ and input your name when prompted. The username is used to create the output file – please keep it consistent. 
If you want to continue with an ongoing annotation, select _‘Continue existing effort_’ and select the existing, species-specific output file when prompted.

3) Proceed to annotate images into their corresponding taxonomic class. Classes of particular interest are directly visible options, such as Lingulodinium, Dinophysis, Akashiwo, etc. 

If an imaged organism can be identified (with 75% confidence) as a different taxonomic class, i.e. a class not specified on the main interface, use _**‘Other (n)'**_ OR click _**‘Specify …’**_ to select from available options. 

If an imaged organism cannot be identified to taxonomic level with at least 75% confidence, or the image illustrates a non-living particle, use _**'Can't identify (0)’**_.


4) You can stop image annotation at any point by simply quitting the program. The annotations are saved continuously in the output file. Note, switching to another classification tab ends the current annotation effort. 

<>
## Output file
The output file is located in the same directory as the (Test_Identification) folder containing all images for taxa identification. Output file is specific to the image folder. The file name has the following format: 

\<Folder_name>**_identification_date**\<start date of annotation effort: YYYYMMDD>**_**\<user_name>**.csv**

The software saves the annotations on one-by-one basis. This means you can exit the program at any point and continue with your annotation effort later. 
**NOTE: Make sure the name of the folder does not include spaces.**

# Using keyboard entries
Letters/numbers in brackets next to each option suggest the keyboard entries that can be used. To activate the use of keyboard entries, either (i) mouse click in the vicinity of the classification buttons, or (ii) use the mouse for the first annotation and move it so that it does not overlay any classification buttons. 

