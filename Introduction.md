# Introduction

The Habitat Group site is a stand-alone site based on Habitat.

Habitat Group is a shell company with a worldwide footprint and operating in several different business areas. The corporate website is a simple brochure site with information about the company, headlining their operating areas, their worldwide locations and press information.

## Setup
To set up the Habitat Group website locally:  

1. Install Sitecore and Webforms for Marketers in c:\websites on http://habitat.dev.local
2. Install Habitat onto the Sitecore installation following the habitat installation guidelines
3. Add the hostname group.dev.local to the binding on the IIS and in your local hosts file
4. Fork the Habitat Group Website repository from GitHub into c:/projects/sitecore.demo.group
5. Open a command line
    1. Change the command line to c:/projects/sitecore.demo.group
    2. Run “npm install” to install gulp and the required node modules in the folder
    3. Run “gulp” to build, publish and sync the Habitat Group website onto the Sitecore installation
6. Visit http://group.dev.local in your browser to view the Habitat group website
7. A rebuild of the Sitecore master search index might be needed. Please refer to the Sitecore documentation.


