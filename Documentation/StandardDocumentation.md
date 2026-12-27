# Standard Documentation
Use clear concise language.

## User Documentation
* In the Documentation\User folder create markdown documenation for each feature that can be initiated by a user click.  
    * Create a screen shot and annotate with a red arrow pointing to the button, link, etc.
    * Save User Documenation images to Documentation\User\Images
* Create an Index.md that links to the documentation for each feature.  Use headings, sections, and bullet points to group features semantically.

## Developer Documentation
* In the Documentation\Developer folder, create an EnvironmentSetup.md.  Describe how to:
    * Clone the repository
    * How to install Rust, VSCode, VSCode extensions required for Rust, and RustRover for Windows, Mac, Debian Linux Distributions, Red Hat Distributions, and Arch Linux Distributions.
    * What software is required to package the application on Windows.
    * What software is required to package the application on Mac.
    * What software is required to package the application on Linux.
* In the Documentation\Developer folder, create an Architecture.md.  Include the following:
    * Create a Architecture H1 heading
    * Create an Overview heading as an H2 and describe application from a technical perspective to a developer audience.  Describe the major design patterns used.
    * Create a Application Architecture heading as an H2. Create an Application Architecture Diagram in mermaid showing projects in the solution with the dependencies to projects.   
    * If this is a web application create an Information Architecture Diagram in mermaid that shows a box for each web page and each component within the web page.
    * Create an Entity Relationship Diagram heading as an H2 and a diagram in mermaid showing entities that are bound to web pages/components or entities that represent database tables.
    * Create flow diagrams for the top 10 major functionalities in mermaid.  Show the boundaries for each project in the diagrams.
* In the Documentation\Developer folder, create a GettingStarted.md.  Include the following in sections:
    * Create a Getting Started H1 heading.
    * How to build the software with VSCode and RustRover.
    * How to run the application with VSCode and RustRover.
    * How to run tests in VSCode and RustRover.
    * How to run cargo fmt in VSCode and RustRover.
    * How to run cargo clippy in VSCode and RustRover.
    * How to run cargo audit in VSCode and RustRover.
    * How to package the application on Windows, Linux, and Mac


## README.md
* In the root folder of the solution create a README.md if one does not exist
* The first H1 should be the Application Name without any dashes.
* Create a Description heading as an H2 that describes the application.
* Create a screenshot of the application in dark mode and save it to Documentation/Images
* Create a Screenshot heading as an H2 that has a reference to the screenshot
* Create a Top Features heading as an H2 and list out the top 10 features of the application as bullet points.  The text for each bullet point should link to the corresponding feature documentation in Documentation\User
* After the Top Features, create a link in bold named Full User Documentation that links to Documentation\User\Index.md
* Create a System Requirements heading as an H2 and list out what is required for Windows, Mac, and Linux to run the application as bullet points.  
    * Minimum OS Version
    * Minimum disk space
    * Memory requirements
    * Any Dependencies and where to download them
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




# GettingStarted.md
* In the Documentation folder, create a GettingStarted.md
* Create a Project Overview section as a table that explains what each project in the Solution does
* Create a Technology Highlights section that has a bullet point list of the language used, the major frameworks, and the what is used for testing.
* Explain what development software to install on Windows, Linux, and Mac
* Explain how to clone the repository
* Create a Platform notes section and anything that the developer should be aware of for Windows, Linux, and Mac
* Explain how to build, run, and run the tests with Visual Studio Code
* Explain how to build, run, and run the tests with JetBrains Rider
* Explain how to build, run, and run the tests with Visual Studio on Windows
* Explain how to build, run, and run the tests on the command line



