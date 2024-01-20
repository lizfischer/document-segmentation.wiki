# Workflow overview
The document segmentation application runs in a web browser, and takes the user through the following workflow:
1. **Extract Images**: A PDF is converted into a series of JPG images.

2. **Split Pages**: If there are two columns of text on a page, you indicate where on the image the column divide is, and the software splits each image into two separate images.

3. **Binarize Images**: Images are converted from color or grayscale to binary matrices (i.e., each pixel becomes fully black or fully white.)

4. **Experiment with thresholds**: Adjust two parameters until gap detection returns the desired results: the width of a gap in pixels, and the “blankness sensitivity”—the percentage of pixels in a horizontal slice of the image that can be black for that space to still be considered “blank.”

5. **Build rules & separate**: Using the thresholds you settled on in the previous step, build three rules for segmentation: 
    * Which (if any) text should be ignored at the top or bottom of each page,
    * Which gaps indicate the start of a new entry, and
    * What happens at the start of a new page—always start a new entry, never start a new entry, or start a new entry if the text matches a specified pattern.

    Once these rules are set, the software OCRs each image and divides the OCRed text based on the segmentation rules.

6. **Export data**: Download a zipped folder containing one text file for each segment of your document.

7. **Edit Entries** (optional): You may review OCR and segmentation results side by side with the original image and make manual corrections to the OCR text or the segmentation splits (by joining, splitting, or deleting segments). You may also specify a custom identifier for each segment. 


# Creating a Project
From the application home page, select the New Project button, then choose a PDF to upload.
Once your PDF is uploaded, you will be taken to the Project page. By default, your project will take the name of the PDF you uploaded. To **rename **your project, click the pencil icon near the project name. 

![Screenshot of the project page](https://user-images.githubusercontent.com/7800842/233429711-88031fe3-9056-414e-9d66-087d7fe89c14.png)

# PDF Segmentation Pipeline
![image](https://user-images.githubusercontent.com/7800842/233430310-903f4995-a114-4e3c-8fad-e6b4f6fd3bb2.png)

## Extract Images
![image](https://user-images.githubusercontent.com/7800842/233430358-f7734064-a8b0-446b-879a-1cfc8bf428ba.png)

## Split Pages
![image](https://user-images.githubusercontent.com/7800842/233430550-0f4f56a0-fac6-4fd0-831f-eb52c7da608e.png)
![image](https://user-images.githubusercontent.com/7800842/233430641-b74ae447-8dac-41c0-93a5-be51e919d2f9.png)

## Binarize
![image](https://user-images.githubusercontent.com/7800842/233430859-4bb75b7b-d40a-4f3f-ba22-105a5613491f.png)

## Experiment with Thresholds
![image](https://user-images.githubusercontent.com/7800842/233444209-71b86f45-5a35-460b-aa48-d02ed169b3d6.png)

## Build Rules & Separate
![image](https://user-images.githubusercontent.com/7800842/233445028-867a8a65-b204-4500-b1b6-eb1c4b8be06e.png)

## Export Data
![image](https://user-images.githubusercontent.com/7800842/233445647-f2afe7cb-055d-438e-87b2-fff6bc44b47b.png)
![image](https://user-images.githubusercontent.com/7800842/233445754-41ac7b0c-9d20-4304-96d8-90baae06ee17.png)

## Edit Entries
![image](https://user-images.githubusercontent.com/7800842/233446492-6ac29ea0-874d-4759-ba19-aac761a422f1.png)

![image](https://user-images.githubusercontent.com/7800842/233446291-040c1f0f-449b-4ecc-9801-306677be81b8.png)

![image](https://user-images.githubusercontent.com/7800842/233445876-d9af2629-cddb-48ec-9c13-fd66a4af868e.png)
![image](https://user-images.githubusercontent.com/7800842/233446145-1506862b-4298-4fb2-abe7-9ba3206a5668.png)
