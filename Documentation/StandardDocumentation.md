# Standard Documentation
* Use clear concise language.
* All markdown files should be created with a descriptive concise name as Pascal Snake Case.  Example:  Main-Page.md
* All image files should be created with a descriptive concise name as Pascal Snake Case.  Example:  Main-Page.png
* The root page or home page should be named Main-Page.md
* For any mermaid diagrams that are created, when the user clicks the diagram, open up a new browser tab just showing the diagram.

## User Documentation
* For each web page, dialog, menu, or right click menu create a markdown file in docs/User and include the following.
    * The name of the page as an H1
    * Create a clear concise description and purpose of the web page or dialog.
    * If the page or dialog has input fields then create a section with the name of the page plus the word Fields as an H2.  For each field:
        * Create an H3 heading with the name of the field
        * Create a screenshot with a red arrow pointing to the field
        * Save User Documenation images to docs/User/Images
        * Create a clear concise description of the field, whether it is required, the valid range if applicable, and the maximum length if it is a string.
    * Create a H2 heading with the name of the page + Actions
        * For each button, or hyperlink, or menu option create an H3 heading with the name of the action.
        * Create a screenshot with a red arrow pointing to the button, hyperlink or menu option.
        * Save User Documenation images to docs/User/Images
        * Create a clear concise description what happens when the button, hyperlink, or menu option is clicked.    
* Create a markdown file in docs/User named Themes.md
    * Create an H1 with the application name plus the word Themes
    * For each theme create an H2 heading an an screenshot for that theme.

## Developer Documentation
* In the docs/Developer folder, create an Architecture.md.  Include the following:
    * Create a Architecture H1 heading
    * Create an Overview heading as an H2 and describe application from a technical perspective to a developer audience.  Describe the major design patterns used.
    * Create a Application Architecture heading as an H2. Create diagram in mermaid showing projects or folders in the solution with the relationships to each other.   
    * Create an Information Architecture Diagram as an H2.  Create a diagram in mermaid that shows a box for each web page and each component within the web page and their relationship to each other.
    * Create a Entity Binding Diagram heading as an H2.  Create a diagram in mermaid showing entities that are bound to web pages/components.
    * If the application connects to a database, create an Entity Relationship Diagram heading as an H2. Diagram entities that represent database tables with their relationships.
    * Create flow diagrams for the major functionalities in mermaid (limited to 10).  Show the boundaries for each project or folder in the diagrams.
* In the docs/Developer folder, create an Environment-Setup.md.  Describe how to:
    * Clone the repository
    * How to install Git, Rust, VSCode, VSCode extensions required for Rust, and RustRover for Windows, Mac, Debian Linux Distributions, Red Hat Distributions, and Arch Linux Distributions.
    * What software is required to package the application on Windows.
    * What software is required to package the application on Mac.
    * What software is required to package the application on Linux.
* In the docs/Developer folder, create a Getting-Started.md.  Include the following in sections:
    * Create a Getting Started H1 heading.
    * Create a Technology Highlights section that has a bullet point list of the languages used, the major frameworks, and the what is used for testing.
    * Create a Packages section that has a bullet point list of major packages used and a short explanation of how it is used in the application.
    * Create a Project Overview section as a table that explains what each project or folder in the Solution does
    * Create a Platform notes section and anything that the developer should be aware of for Windows, Linux, and Mac
    * How to build the software with VSCode and RustRover.
    * How to run the application with VSCode and RustRover.
    * How to run tests in VSCode and RustRover.
    * How to run cargo fmt in VSCode and RustRover.
    * How to run cargo clippy in VSCode and RustRover.
    * How to run cargo audit in VSCode and RustRover.
    * How to package the application on Windows, Linux, and Mac
* In the docs\Developer folder, create a GitHub-Actions-Workflows.md file.
    * Create a H1 heading of GitHub Actions Workflows
    * Create an H2 heading of Overview
        * Give an overview of the workflows and create a mermaid diagram of the relationships or dependencies.
    * Create a H2 section for each Workflow that describes the purpose, when it is run, what commands it executes, any artifacts that it uses, and any artifacts that it creates.  


## Index.md
* In the Documentation folder, create an Index.md 
* At the top create an H1 with the name of the application plus the word Documentation
* Create an H2 named Developer Documentation
    * In the Development section add a bulleted list of links to Architecture.md, Environment-Setup.md, Getting-Started.md, GitHub-Actions-Workflows.md, and License in that order.
* Create an H2 named User Documentation
    * Create links to the documentation for each feature.  Use headings, sections, and bullet points to group features semantically.

## GitHub Pages with Material for MkDocs
* Using the Index.md as a basis for creating documentation with a expandable, hierarchical navigation on the left and Markdown content and screenshots on the right.
* Create or update a GitHub action to build and publish GitHub pages with Material for MkDocs after a PR merge.

## README.md
* In the root folder of the solution create a README.md if one does not exist
* The first H1 should be the Application Name without any dashes.
* Create a Description heading as an H2 that describes the application.
* Create a screenshot of the application in dark mode and save it to docs/Images
* Create a Screenshot heading as an H2 that has a reference to the screenshot
* Create a Top Features heading as an H2 and list out the major features of the application as bullet points (no more than 10).  The text for each bullet point should link to the corresponding feature documentation in docs/User
* After the Top Features, create a link in bold named Full Documentation that links to GitHub pages for this application.
* Create a System Requirements heading as an H2 and list out what is required for Windows, Mac, and Linux to run the application as bullet points.  
    * Minimum OS Version
    * Minimum disk space
    * Memory requirements
    * Any Dependencies and where to download them
    * If WebView2 is required for the application for Windows, mention which versions of Windows already have it installed by default.
* Create a Installation heading as an H2 and explain how to download, install and run the software under Windows, Mac, and Linux.
* Create an AI Notice heading as an H2 that includes the following:
```text
This is a vibe coded application in Rust.  These checks must pass before any pull request is merged.
* cargo fmt is used to format the code according to Rust standards.
* All unit tests must pass.
* Minimum test coverage is 90%.  
* cargo clippy is used to ensure code quality.  It must pass before a PR is merged.
* CodeQL is used as a security audit.  
* cargo audit is used as a security audit for dependencies.   
* Gitleaks is used to ensure no secrets are checked in.  

Dependabot is configured to run daily on the repository and weekly on GitHub actions dependencies.
```
* Create a View Log Files section as an H2.
    * Explain how to view log files and the directory where they are stored in Windows, Mac, and Linux.
* Create a Settings Files section as an H2.
    * Explain what is stored in the settings file.
    * Explain where the settings file is located on Windows, Mac, and Linux.
    * Give an example of a settings file with the default settings where applicable.
* Add a Development section as an H2
    * In the Development section add a bulleted list of links to Architecture.md, Environment-Setup.md, Getting-Started.md, GitHub-Actions-Workflows.md, and License in that order.
    * The last bullet point should have a link in bold named Full Documentation that links to GitHub pages for this application.






