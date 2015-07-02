#Contents
1. [Intro](#intro)
2. [Tasks](#tasks)
  1. [Watch Task](#watch)
  2. [Distribution Task](#dist)
  3. [Compile Sass Files Task](#compile)
  4. [Generate Documentation Task](#docs)
  5. [Unit Testing Task](#testing)

# <a name="intro"></a> Intro
You might want to use runner tasks during development.  
These tasks are provided by FreeKernelJS generator, but you will have to install [Grunt](http://gruntjs.com/) globally first, if you have not done so yet.  
For installation instructions please refer to the [Installation](/FreeKernelJS/generator-freekerneljs/wiki/installation) page.

# <a name="tasks"></a> Tasks
Available tasks are specified below.  
Any task must run from within the [workspace_folder](/FreeKernelJS/generator-freekerneljs/wiki/generate-app#workspace),
and since you can have multiple [Projects](/FreeKernelJS/generator-freekerneljs/wiki/generate-app#project) in your Workspace,
each task must also specify the name of the Project it refers to using the *`--project`* parameter.
``` 
    $ grunt <task_name> --project=<project_folder_name>
```
> <a name="important"></a> Please note that for both *`dist`* and *`compile-scss`* tasks you will need to have [Ruby installed](/FreeKernelJS/generator-freekerneljs/wiki/installation#ruby) for your environment to work.

#### <a name="watch"></a> Watch Task
Monitoring your application for changes each time you save a file in your project.  
To be able to use this task you need first to edit this file *`<workspace_folder>/<project_folder>/app/index.html`*,  
and uncomment the following line:
``` 
 <!-- <script src="//localhost:35729/livereload.js"></script> -->
``` 
Then
``` 
    $ cd <workspace_folder>
    $ grunt watch --project=<project_folder>
```
[live-reload](https://www.npmjs.com/package/live-reload) runs a server on the port to listen to changes triggered in a page, meaning you never have to press refresh.

#### <a name="dist"></a> Distribution Task
Compiling Sass files (.scss) into CSS, compressing JavaScript code, and creating a distribution version of the application.  
[Requirement](#important)
``` 
    $ cd <workspace_folder>
    $ grunt dist --project=<project_folder>
```
After running this task you will find the distributed version inside this folder: *`<workspace_folder>/<project_folder>/dist`*.  
You can now run the application in development or in production mode by selecting the corresponding URL:

*`http://<local_server>/<workspace_folder>/<project_folder>/app`* will run the application in development mode.  
*`http://<local_server>/<workspace_folder>/<project_folder>/dist`* will run the application in production mode.

#### <a name="compile"></a> Compile Sass Files Task
Compiles Sass files (.scss) into CSS.  
The output file is: *`<workspace_folder>/<project_folder>/app/assets/css/app.css`*.  
[Requirement](#important)
``` 
    $ cd <workspace_folder>
    $ grunt compile-scss --project=<project_folder>
```

#### <a name="docs"></a> Generate Documentation Task
Generates API documentation easily from comments in source code, for AngularJS application.  
Instructions about the format and how to write it can be found here: [Writing AngularJS Documentation](https://github.com/angular/angular.js/wiki/Writing-AngularJS-Documentation) 
``` 
    $ cd <workspace_folder>
    $ grunt docs --project=<project_folder>
```
After running this task the generated docs will be output to: *`<workspace_folder>/<project_folder>/app/docs`*.  
To run and test it in browser, open this URL: `http://<local_server>/<workspace_folder>/<project_folder>/app/docs`

#### <a name="testing"></a> Unit Testing Task
Continuously run tests during development using [Karma](https://karma-runner.github.io) server.   
Describe your tests with [Jasmine](http://jasmine.github.io/edge/introduction.html), each time you save a spec file your code will be re-tested against it, and any errors or warnings will be logged.
``` 
    $ cd <workspace_folder>
    $ grunt test --project=<project_folder>
```