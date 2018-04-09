**Requirement Set Name:** Content Presentation of Poem and Image Page

**Description:**

Defines the basic display template of each poem and image page. Once the user clicks on a specific poem or image to view, they would be taken to this page. 

If we build each image and poem into a JSON file, data binding could be used to display content based on what the user clicked and there would only be a need to build two app pages (instead of building out each poem and image onto its own webpage). This would be easier to debug, deploy and maintain.   

**Requirements**

* Each poem/image page shall include (if known): title, author, brief description, date of publication, link to original source, and content.
* The chosen font shall be well supported across browsers and include serif/sans-serif default backup.
* The content container shall be responsive and render properly on any browser window size (using Bootstrap).
* Each image shall include alt text to meet WCAG accessibility standards.  

