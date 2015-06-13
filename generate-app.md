#Contents
1. [Create The Project Folder](#create-folder)
2. [Run The Generator](#run)
3. [Set Up Configurations](#setup)
4. [The Output Files](#output)
5. [Launch The Application](#launch)
6. [Demo Application](#demo)

# <a name="create-folder"></a> Create The Project Folder
First, you will need to create a new *`project_folder`* where you would like for your app files to be output by the generator, then change directory to this folder. 

>For documentation purpose it is being called *`project_folder`* but you can use any name that you want.

The *`project_folder`* will contain both the development and the distribution versions of the application.  
You can create the project folder directly under your local server root (recommended).
```
    $ mkdir <local_server>/<project_folder>
    $ cd <local_server>/<project_folder>
```

# <a name="run"></a> Run The Generator
Use this command to run the generator:
``` 
    $ yo freekerneljs 
```
If the generator is already installed and a newer version is available it will notify you of this.  
Alternatively you can use this command to upgrade:
``` 
    $ npm update -g generator-freekerneljs 
```

# <a name="setup"></a> Set Up Configurations
During installation, various configuration values can be set for your application.  
The generator wizard will prompt you for values, or you can accept default by pressing enter.  
After the installation is complete you can still set these values manually.

![](/FreeKernelJS/generator-freekerneljs/wiki/images/freekerneljs-generator.png)

#### Available configurations:
- **Select a template**  
Select which template you would like to use. For more details please refer to the [Templates](/FreeKernelJS/generator-freekerneljs/wiki/templates) page.  

- **Packages to be included**  
Use arrows and spacebar to select which packages to include in your application. This can be managed later from the bower.json file.  

- **Application name**  
This config will be set as the name of your package, so it must be unique and cannot use spaces.  
It will also define the name of main module of the application.  
Default value: *`freekerneljs-project`*.  
This can be changed later in the different files but make sure you use the same name in all places: package.json, bower.json, app.bootstrap.js, app.module.js, app.routes.js

- **Title of the application**  
The window title in browser, and the name of the application as displayed above the navigation bar. This can be managed later in code (see index.html, widgets/navbar/template.html).  

- **Description**  
The description of this application, can be managed later from the package.json file.  

- **Version**  
The <a href="http://semver.org/">version</a> of this application, can be managed later from the package.json file (defaults to 1.0.0).  

- **License**  
The license of this application, can be managed later from the package.json file (defaults to MIT).  

- **GitHub repository**  
Can be managed later from the package.json file.  

- **GitHub username**  
Can be managed later from the package.json file.  

- **Author name**  
Can be managed later from the package.json file.  

- **Author email**  
Can be managed later from the package.json file.  

- **Author url**  
Can be managed later from the package.json file.  

- **Home page**  
Can be managed later from the package.json file.


# <a name="output"></a> The Output Files

After installation is successful you can find the output files through the output path:
``` 
    $ cd <project_folder>/app
```

The *`project_folder`* should now have the following folders and files structure:
```
.
└── project_folder
    ├── app/
    ├── bower_components/
    ├── node_modules/
    ├── .bowerrc
    ├── bower.json
    ├── package.json
    └── Gruntfile.js
```
- **app folder**: containes the application.
- **bower_components folder**: contains external package dependencies that were installed by Bower, and are listed inside the bower.json file.
- **node_modules folder**: contains packages required by FreeKernelJS generator.
- **.bowerrc file**: can be edited to save external dependencies (managed by Bower) into a different location.
- **bower.json file**: a list of all external dependencies managed by Bower. You can add/change dependencies and/or versions.
- **package.json**: file that describes information of the application (name, description, version number, etc).
- **Gruntfile.js file**: contains Grunt tasks. Can be edited to add more tasks or manage existing tasks. For details please refer to the [Use Grunt Tasks in Development](/FreeKernelJS/generator-freekerneljs/wiki/grunt-tasks) page.

# <a name="launch"></a> Launch The Application
You should refer to this URL in the browser: *`http://<local_server>/<project_folder>/app`*.

> If the *`project_folder`* is not located directly under your server root, you can copy it there and then run the URL from browser.

The result should look something like the below image (depends on the template that you have selected):

![](/FreeKernelJS/generator-freekerneljs/wiki/images/app.png)

# <a name="demo"></a> Demo Application
Here is an example to an application that has been developed using FreeKernelJS Generator, and is based on freekerneljs-basic-app-md template:

<a href="https://github.com/FreeKernelJS/demos/tree/master/freekerneljs-demo-app">Demo App</a>