**Story:** As a developer, I want to use data binding, so that I only have to build and maintain two webpages to display all poetry and image content (coming from a JSON file).

**Estimated Size:** Rosa: large (see my sizing note); Laura: large;

**Acceptance Criteria:**

* JSON file is compiled with accurate information regarding (if known) the poem or image title, author, publication date, brief description, and content.
* An appropriate Javascript framework will be needed (suggestion: Vue.js).
* One component will be needed to display poems and one for images (unless Javascript can be used to show/hide containers based on nature of content (font vs. image) - then only one component will be needed).
* Components will need to display all information in JSON file and display "not known" if not known. 
* Include a way to display errors if something goes wrong ("You have to be logged in to view this page," etc.)