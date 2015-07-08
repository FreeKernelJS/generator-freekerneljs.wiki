#Contents
1. [Creating a Workspace](#workspace)
2. [Generating a New Project](#create-project)
3. [Set Up Configurations](#setup)
4. [The Output Files](#output)
5. [Launch The Application](#launch)
6. [Upgrading Your Workspace](#upgrade)
7. [Convert To Independent Package](#convert)


# <a name="workspace"></a> Creating a Workspace
FreeKernelJS uses a work environment which called [Workspace](/FreeKernelJS/generator-freekerneljs/wiki/Concept-and-Terminology#workspace).

The *`workspace_folder`* can be created directly under your local server root (recommended).  
You can set it up with any name that you choose.
> For documentation purpose it will be named *`workspace_folder`*

```
    $ mkdir <local_server>/<workspace_folder>
```


# <a name="create-project"></a> Generating a New Project
Once you have a Workspace, you can run the Generator inside and start creating new [Projects](/FreeKernelJS/generator-freekerneljs/wiki/Concept-and-Terminology#project).  
To run the Generator and to generate a new Project, first switch to your Workspace folder:
```
    $ cd <local_server>/<workspace_folder>
```
Then use this command:
```
    $ yo freekerneljs 
```
If the Generator is already installed and a newer version is available it will notify you of this.  
For more information on how to upgrade read [Upgrading Your Workspace](#upgrade).

> Running the Generator for the first time will take longer than the usual because it needs to install all the npm dependencies.  
On a very slow machine it might take up to 10 minutes.


# <a name="setup"></a> Set Up Configurations
During installation, various configuration values can be set for your Project.  
The Generator wizard will prompt you for values, or you can accept default by pressing enter.  
After the installation is complete you can still set these values manually.

![](/FreeKernelJS/generator-freekerneljs/wiki/images/freekerneljs-generator.png)

#### Available configurations:
- **Select a template**  
Select which Template you would like to use. For more details please refer to the [Templates](/FreeKernelJS/generator-freekerneljs/wiki/templates) page.  

- **Packages to be included**  
Use arrows and spacebar to select which packages to include in your application. This can be managed later from within the bower.json file.  

- **Project name**  
This config will be used as the name of your Project folder, so it must be unique and cannot use spaces.  
It will also define the name of main module of the application.  
Default value: *`<templateName>-<random_number>`* (for example: *`freekerneljs-basic-app-md-950413`*).  
This can be changed later in the different files but make sure you use the same name in all places: package.json, bower.json, app.bootstrap.js, app.module.js, app.routes.js

- **Title of the application**  
The window title in browser, and the name of the application as displayed above the navigation bar. This can be managed later in code (see *`<project_folder>/app/index.html`* and *`<project_folder>/app/widgets/navbar/template.html`*).  

- **Description**  
The description of this application, can be managed later from within the package.json file.  

- **Version**  
The <a href="http://semver.org/">version</a> of this application, can be managed later from within the package.json file (defaults to 1.0.0).  

- **License**  
The license of this application, can be managed later from within the package.json file (defaults to MIT).  

- **Repository**  
Specify the place where your code lives. Documentation: [Specifics of npm's package.json handling](https://docs.npmjs.com/files/package.json#repository)  
Can be managed later from within the package.json file.  

- **GitHub username**  
Can be managed later from within the package.json file.  

- **Author name**  
Can be managed later from within the package.json file.  

- **Author email**  
Can be managed later from within the package.json file.  

- **Author url**  
Can be managed later from within the package.json file.  

- **Home page**  
Can be managed later from within the package.json file.


# <a name="launch"></a> Launch The Application
After generation is successful you can find the output files of the application through the output path:
``` 
    $ cd <workspace_folder>/<project_folder>/app
```
To run it you need to refer to this URL in the browser: *`http://<local_server>/<workspace_folder>/<project_folder>/app`*.

> If the *`project_folder`* is not located directly under your server root, you can copy it there and then run the URL from browser.

The result should look something like the below image (depends on the Template that you have selected):

![](/FreeKernelJS/Generator-freekerneljs/wiki/images/app.png)


# <a name="upgrade"></a> Upgrading Your Workspace
Whenever you run the generator it will asynchronously check in the background for available updates.  
If a newer version is available it will notify you of this.

The upgrade must be preformed from within the Workspace folder.  
To upgrade use these commands in that order:
``` 
    $ cd <workspace_folder>
    $ npm update -g generator-freekerneljs
    $ yo freekerneljs --update
```


# <a name="convert"></a> Convert To Independent Package
To convert a Project into an independent package that can be managed and maintained outside the Workspace, take these steps:

1. Copy the Project folder to a different location on your machine.
2. Install npm dependencies in this Project folder:

``` 
    $ cd <new_location>/<project_folder>
    $ npm install
```

After completing this process, you can run any [Grunt tasks](/FreeKernelJS/generator-freekerneljs/wiki/grunt-tasks) from this location without using the "--project" parameter.
``` 
    $ cd <new_location>/<project_folder>
    $ grunt watch
    $ grunt dist
    $ grunt compile-scss
    $ grunt docs
    $ grunt test
```