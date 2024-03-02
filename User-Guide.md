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
Once your PDF is uploaded, you will be taken to the Project page. 

<br><img src="https://github.com/lizfischer/document-segmentation/assets/7800842/cf119717-c8d8-44c6-9dba-3fa181c4592e" width="50%">

By default, your project will take the name of the PDF you uploaded. To **rename** your project, click the pencil icon near the project name. 

<br><img src="https://user-images.githubusercontent.com/7800842/233429711-88031fe3-9056-414e-9d66-087d7fe89c14.png"  width="50%">

# PDF Segmentation Pipeline
To begin segmenting your PDF, choose "Start/Resume Workflow" from the project page. If you're just beginning a project, this button will drop you at the start of the segmentation workflow. If you're coming back to previously-started work, it will drop you at the first uncompleted workflow step. 

To navigate between workflow steps at any time (to, for example, correct some mistake), click the name of the step below the project title while in the workflow:
<br><img src="https://user-images.githubusercontent.com/7800842/233430310-903f4995-a114-4e3c-8fad-e6b4f6fd3bb2.png" width="50%">

## Extract Images
To begin the conversion of your PDF to images that can be processed by the tool, click "Start conversion" in the Extract Images workflow step. When conversion is complete, click "Next step."
<br><img src="https://user-images.githubusercontent.com/7800842/233430358-f7734064-a8b0-446b-879a-1cfc8bf428ba.png" width="50%">

## Split Pages
The Split Pages step is for dividing two-up scans, or one-up scans of texts that use a multi-column layout. If your PDF has more than two columns of text, please use an external PDF editor to split the content so there is only one or two columns per page.*

If your PDF has two columns of text, adjust the location of the yellow split indicator line by changing the percentage value in the text box & clicking "test value." When you've found a value that cleanly divides your pages in the appropriate location, click "Commit"
<br><img src="https://user-images.githubusercontent.com/7800842/233430641-b74ae447-8dac-41c0-93a5-be51e919d2f9.png" width="50%">

*in theory, you can use this to split pages with any number of columns equal to a power of two, but layouts of 4 or more columns are rare.

## Binarize
Once the PDF has been split to one column per image, the images must be converted from color or grayscale to strictly black-and-white. This is called [binarization](https://reference.wolfram.com/language/ref/Binarize.html). Simply press the "Start Binarization" button and wait for processing to finish.
<br><img src="https://user-images.githubusercontent.com/7800842/233430859-4bb75b7b-d40a-4f3f-ba22-105a5613491f.png" width="50%">

## Experiment with Thresholds
Following binarization, you have the chance to experiment with different settings to find the right gap size and sensitivity to correctly delineate the pieces of the page you wish to separate. 

Adjust the minimum width and blankness sensitivity, clicking "Test thresholds" between each adjustment, until the preview shows lines at the places you want the tool to split your document. 
You may need different settings to cut off the header or footer than you do for the main body text--in the following step, you'll have the opportunity to exclude text above and/or a gap with certain settings, and to split the page into documents based on a separate pair of settings.

When you've found the settings that produce the results you'd like, note them down and continue to the next step.
<br><img src="https://user-images.githubusercontent.com/7800842/233444209-71b86f45-5a35-460b-aa48-d02ed169b3d6.png" width="50%">

## Build Rules & Separatex
In the Bulild Rules step, use the settings you discovered during Experiment with Thresholds to split your document into individual entries.

If you wish to ignore headers or footers, use the "Ignore text above/below" to sepcify which text to discard. In the example below, the tool will discard any text above the upper-most gap that is at least 20 pixels (a header), and below the last gap with the same settings (a footer). 
*Note: Upper and lower margins do not count as gaps-- a gap is defined as space between lines of text*   

Next, specify the whitespace rule for splitting entries, and what the tools should do at the start of a new page. Start-of-page options include:
 - Always split: Entries never carry over from the previous page
 - Never split: Entries always carry over from the previous page
 - Regex: Start a new entry if the first line of text on a page matches the specified regular expression. *Tip: for testing your regular expressions, try [Regex101](https://regex101.com/)* 

Once you've entered all rules, click Submit to begin processing. 
<br><img src="https://user-images.githubusercontent.com/7800842/233445028-867a8a65-b204-4500-b1b6-eb1c4b8be06e.png" width="50%">

## Export Data
Once segmentation has finished, you'll have the opportunity to export the segmented entries. You can return to this step at any time by clicking Export Data from the workflow progress bar at the top of the screen.  
<br><img src="https://user-images.githubusercontent.com/7800842/233445647-f2afe7cb-055d-438e-87b2-fff6bc44b47b.png" width="50%">

The export includes the OCR text of each detected entry as a separate `.txt` file. File names follow the format of `Project Name_entry-#`
<br><img src="https://user-images.githubusercontent.com/7800842/233445754-41ac7b0c-9d20-4304-96d8-90baae06ee17.png" width="50%">

## Edit Entries
Edit Entries allows you to:
- Correct the OCR text of entries
- Merge entries that were incorrectly split
- Split entries that were incorrectly _not_ split
- Delete an entry
- Add an identifier to an individual entry, which will be reflected in the file name on export.
<br><img src="https://user-images.githubusercontent.com/7800842/233446492-6ac29ea0-874d-4759-ba19-aac761a422f1.png" width="50%">

In order, the controls are:
<br><img src="https://user-images.githubusercontent.com/7800842/233446291-040c1f0f-449b-4ecc-9801-306677be81b8.png" width="50%">

- undo (revert changes made since you last saved); 
- save current entry
- delete current entry
- split entry at cursor
- merge entry with previous
- find and replace text in current entry
- next entry
- previous entry

Split entry at cursor will create a new entry after the current one using any text _after_ the current cursor location in the editing window.
<br><img src="https://user-images.githubusercontent.com/7800842/233446145-1506862b-4298-4fb2-abe7-9ba3206a5668.png" width="50%">
