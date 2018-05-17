## Overview
Author: Li Huang, 05/10/2018

CyGraphSpace is the Cytoscape app that allows user to upload graphs and their styles directly from
the Cytoscape app to GraphSpace without manually exporting the network and upload it from the website.
The CyGraphSpace uses CyGraphSpaceApp as the Cytoscape app. The CyGraphSpaceApp uses GraphSpaceJavaClient 
as part of its dependencies to establish its connection with the GraphSpace.

## How to set up CyGraphSpace using Eclipse:
- go to the CyGraphSpace github page: https://github.com/Murali-group/CyGraphSpace
- clone repository, the repository includes both CyGraphSpaceApp and GraphSpaceJavaClient, both act as seperate eclipse project.
- Import both projects as "Existing Maven Projects" into Eclipse 
    - run "make clean" and "update project" on both projects.
- CyGraphSpaceApp uses Java 8 and GraphSpaceJavaClient uses Java 5
- In CyGraphSpaceApp, remove "miglayout15-swing.jar" from the build path if Eclipse is yelling error on it.
- To generate CyGraphSpace app (the jar file):
    - ensure GraphSpaceJavaClient jar exists in GraphSpaceJavaClient target directory, if not, run make install on GraphSpaceJavaClient
    - run make install on CyGraphSpaceApp, the result jar file is the cytoscape app you can use.
        
## Development overview:
- CyGraphSpaceApp - the cytoscape app. The app includes code base for:
    - The GUI in Cytoscape
    - The logic for export/upload network to graphspace
- GraphSpaceJavaClient
    - The Java Client library for the GraphSpace REST API
    - required library for CyGraphSpaceApp

* You will be most likely to work on CyGraphSpaceApp for development.
    
## CyGraphSpaceApp classes overview:
The flowchart below shows an overview of the app with the classes responsible for each step:

![](https://raw.githubusercontent.com/wiki/Murali-group/CyGraphSpace/img/app-process-flowchart.png)

- CyActivator
    - used to register services used by CyGraphSpaceApp
    - Edit class when you need to add/remove/edit new services to CyGraphSpaceApp
- CyObjectManager
    - utility variables and methods to maintain Cytoscape singleton properties
    - consists of the access to all the services registered in CyActivator
    - Edit class when you need to add/remove/edit new services to CyGraphSpaceApp
- Server
    - Singleton class used to store connection and session variables to be used to connect to GraphSpace
    - Called by the PostGraphTask and UpdateGraphTask to export/update graph
- CyGraphSpaceMenuAction    
    - class for setting up the CyGraphSpaceApp menu action
    - The class is called by CyActivator to add the menu action
    - binds to event listener PostGraphMenuActionListener
- PostGraphToolBarCoponent
    - class for setting up the tool bar component
    - the class is called by CyActivator to add the tool bar component
    - binds to event listener PostGraphMenuActionListener
- PostGraphMenuActionListener
    - action listener for user clicking the menu action and the tool bar component
    - when event is being triggered:
        - creates and shows the loadingFrame
        - creates and shows the authentication dialog if user did not login previously
        - othwerwise populates the currently selected network
- AuthenticationDialog
    - the class constructs the authentication dialog for user to input host, username, and password
    - triggered by PostGraphMenuActionListener
    - once user successfully login, populate sthe currently selected network
- PostGraphDialog
    - Confirmation dialog that asks if user wants to export the network
    - pop up after user authenticate and the network is populated
    - is called by the populate method in PostGraphExportUtils (after network is been populate)
    - when user agrees to export the network in the dialog, the class runs the postGraphTask
- UpdateGraphDialog
    - Confirmation dialog that asks if user wants to update the network
    - pop up after user authenticate and the network is populated
    - is called by the populate method in PostGraphExportUtils (after network is been populate)
    - when user agrees to export the network in the dialog, the class runs the UpdateGraphTask
- PostGraphTask
    - Task class that exports the graph to GraphSpace
    - is called by the PostGraphDialog
    - Uses Server class to export graph
- UpdateGraphTask
    - Task class that updates the graph to GraphSpace
    - is called by the UpdateGraphDialog
    - Uses Server class to update graph
- PostGraphExportUtils
    - Utility class that handles the logic on converting user selected network to JSON format for export/update to GraphSpace
    - Consist of wrapper method "populate" to handle the logics
    - Call by AuthenticationDialog or PostGraphMenuActionListener directly
    - Calls PostGraphDialog or UpdateGraphDialog at the end of the "populate" method
- MessageConfig
    - Utility class that stores all the status and error messages display to users.
    - Used by various classes when display information to the UI
- GetGraphPanel
    - class for setting up the Cytoscape panel to get graphs
    - currently unavailable as of beta release
