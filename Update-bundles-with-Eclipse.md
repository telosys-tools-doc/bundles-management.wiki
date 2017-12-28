## Configure Telosys in order to managed bundles as Eclipse projects in the workspace

Telosys configuration / "Advanced" tab : 

Templates bundles folder location :

Select **"Specific location : this current workspace (each bundle is a projetc)"**


## Import a bundle in Eclipse from GitHub 

### On GitHub

Choose the bundle you want to use/update. 

Use "Copy to clipboard" to copy the Git repository URL in the clipboard (for future use)


### On Eclipse

"Import..." 

    "Git" 

    "Project from Git"

    "Next >"

Select Repository Source : 

    "Clone URI"

    "Next >"

Source Git Repository 

    The location URI is filled with the GitHub repository URI stored in the clipboard

    "Next >"

Branch Selection : 

    keep "master"

    "Next >"

Local Destination 

    Click "Browse" and select the current workspace folder

    The directory must be : "Workspace Folder" + "Bundle Name"

    If necessary the bundle name can be changed at this step

    "Next >"

Select a wizard to use for importing projects

    "Import as general project"

    "Next >"

Import project 

    "Project name" : the Eclipse project name (= the bundle name)

    "Finish"


The bundle project is now ready with the Git remote "origin" defined

