#Contents
1. [About Themes](#about)
2. [FreeKernelJS Bootstrap Theme](#bootstrap-theme)
3. [Creating a Custom Theme](#custom)


# <a name="about"></a> About Themes
Each App that FreeKernelJS generates can use a single [Theme](/FreeKernelJS/generator-freekerneljs/wiki/Concept-and-Terminology#theme).  
Each Theme offers a different design in case you would like to use a different styling for your application.  


# <a name="bootstrap-theme"></a> FreeKernelJS Bootstrap Theme 
Currently FreeKernelJS Bootstrap Theme is being used by the `freekerneljs-basic-app` Template and will be automatically installed when you choose this template.


# <a name="custom"></a> Creating a Custom Theme
The collection of Themes can be enlarged by creating new Themes and import them into FreeKernelJS Generator.  

Each Theme is represented by an independent package or a Git repository, and contains Sass files (scss), images, fonts and any other file required for theming the application.  

**Step 1**: Start by creating a new Theme package which consists on a `bower.json` file inside.  
The `bower.json` file must be located at the root of your repository, and must have a valid format defined by Bower - [bower.json example](http://bower.io/docs/creating-packages/#bowerjson-example).  
**If you will not stick to this rule the Theme could not be used incorporated into the Generator.**

**Step 2**: Define the main files for your Theme  
The entry-point files necessary to use your package. Only one file per filetype.  
An example can be viewed here: [freekerneljs-bootstrap-theme - bower.json](https://github.com/FreeKernelJS/freekerneljs-bootstrap-theme/blob/master/bower.json)
```
    "main": [
        "app/images/favicon.ico",
        "app/scss/_app.scss",
        "bootstrap/javascripts/bootstrap.min.js"
    ],
```

**Step 3**: When the Theme package is ready, switch back to your Project folder and uninstall the current Theme:
```
    $ cd <workspace_folder>/<project_folder>
    $ bower uninstall <theme_name> --save
```

**Step 4**: Install the new Theme instead  
The new Theme can be installed from any Bower package or a Git repository as described here: [Install Packages](http://bower.io/#install-packages)
```
    $ cd <workspace_folder>/<project_folder>
    $ bower install <new_theme> --save
```

**Step 5**: Register the new Theme with your App  
Open `bower.json` file from within your Project folder: `<workspace_folder>/<Project_folder>/bower.json`.  
Edit the `fkjs_theme` field to point to the new Theme:
```
    "fkjs_theme": "freekerneljs-bootstrap-theme"
```

**Step 6**: Re-build your Project
```
    $ cd <workspace_folder>
    $ grunt default --project=<project_name>
```
 
Open your browser and run the application to view the change.