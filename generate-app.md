#Contents
1. [Create a Project Folder](#create-folder)
2. [Run the Generator](#run)
3. [Configurations](#config)
4. [The Output Files](#output)
5. [Launch The Application](#launch)
6. [Demo Application](#demo)

# <a name="create-folder"></a> Create a Project Folder
First you will need to create a new *"project_folder"* where you would like for your app files to be output by the generator, and switch to it. 

>For documentation purposes it is called *"project_folder"* but you can use any name that you want.

This folder will contain both the development and the distribution versions of the application.
You can create the project folder directly under your local server root (recommended), or copy the files there after generation.
```
    $ mkdir <project_folder>
    $ cd <project_folder>
```

# <a name="run"></a> Run the Generator
Use this command to run the generator:
``` 
    $ yo freekerneljs 
```
If the generator is already installed and a newer version is available it will notify you of this. Alternatively you can use this command to upgrade:
``` 
    $ npm update -g generator-freekerneljs 
```

# <a name="config"></a> Configuration
During installation, various configuration values can be set for your application. 
The generator wizard will prompt you for values, or you can accept default by pressing enter. 
After the installation is complete you can still set these values manually.

![](/FreeKernelJS/generator-freekerneljs/tree/master/docs/images/freekerneljs-generator.png)


Available configurations:
- **Select a template**. Select which template you would like to use. For more details see [Templates](#templates) section above.
- **Packages to be included**. Use arrows and spacebar to select which packages to inclued in your application. This can be managed later from bower.json file.
- **Application name**. The name of the main module of the application in the JavaScript files. By default it will use the name of the *"project_folder"* which contains this application.
- **Title of the application**. The window title in browser, and the name of the application as displayed above the navigation bar. This can be managed later in code (see index.html, widgets/navbar/template.html)
- **Description**. The description of this application, can be managed in package.json
- **Version**. The <a href="http://semver.org/">version</a> of this application, can be managed in package.json (default to 1.0.0).
- **License**. The license of this application, can be managed in package.json (default to MIT).
- **GitHub repository**. Can be managed in package.json
- **GitHub username**. Can be managed in package.json
- **Author name**. Can be managed in package.json
- **Author email**. Can be managed in package.json
- **Author url**. Can be managed in package.json
- **Home page**. Can be managed in package.json


# <a name="output"></a> The Output Files

After installation is successful you can find the output files through the output path:
``` 
    $ cd <project_folder>/app
```

# <a name="launch"></a> Launch The Application
The *"project_folder"* should now have the following folders and files:
```
.
└── project_folder
    ├── app/
    ├── bower_components/
    ├── test/
    ├── .bowerrc
    ├── bower.json
    └── Gruntfile.js
```
- app folder: containes the application.
- bower_components folder: contains external packages that were installed by Bower.
- test folder: for unit testing.
- .bowerrc file: can be edited to save external packages managed by Bower into a different location.
- bower.json file: a list of all external packages managed by Bower. You can add/change packages and/or versions.
- Gruntfile.js file: contains Grunt tasks. Can be edited to add more tasks. For details please refer to [Use Grunt Tasks in Development](#tools) section.

If the *"project_folder"* is not located directly under your server root, you can copy the *"app"* folder there and run the application in browser.

This should be the result:


<img src="https://github.com/FreeKernelJS/generator-freekerneljs/rawtree/master/docs/images/Clipboard01.png"/>

# <a name="demo"></a> Demo Application
Here is an example to an application that has been developed using FreeKernelJS Generator, and is based on [freekerneljs-basic-app-md](app/templates/freekerneljs-basic-app-md) template:

<a href="https://github.com/FreeKernelJS/demos/tree/master/freekerneljs-demo-app">Demo App</a>