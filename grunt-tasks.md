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
The following tasks are available.  
You must run any task from within the [project_folder](/FreeKernelJS/generator-freekerneljs/wiki/generate-app).

> <a name="important"></a> Please note that for both *`dist`* and *`compile-scss`* tasks you will need to have [Ruby installed](/FreeKernelJS/generator-freekerneljs/wiki/installation#ruby) for your environment to work.

#### <a name="watch"></a> Watch Task
Monitoring your application for changes each time you edit your project files.  
To be able to use this task you need first to edit *`project_folder/app/index.html`* file, and uncomment the following line:
``` 
 <!-- <script src="//localhost:35729/livereload.js"></script> -->
``` 
Then
``` 
    $ cd <project_folder>
    $ grunt watch
```

#### <a name="dist"></a> Distribution Task
Compiling Sass files (.scss) into CSS, compressing JavaScript code, and creating a distribution version of the application.  
[Requirement](#important)
``` 
    $ cd <project_folder>
    $ grunt dist
```
After running this task you will find the distributed version inside this folder: *`<project_folder>/dist`*.  
You can now run the application in development or in production mode by selecting the corresponding URL:

*`http://<local_server>/<project_folder>/app`* will run the application in development mode.  
*`http://<local_server>/<project_folder>/dist`* will run the application in production mode.

#### <a name="compile"></a> Compile Sass Files Task
Compiles Sass files (.scss) into CSS.  
The output file is: *`<project_folder>/app/assets/css/app.css`*.  
[Requirement](#important)
``` 
    $ cd <project_folder>
    $ grunt compile-scss
```

#### <a name="docs"></a> Generate Documentation Task
Generates documentation from comments in source code for AngularJS application.  
Instructions about the format and how to write it can be found here: [Writing AngularJS Documentation](https://github.com/angular/angular.js/wiki/Writing-AngularJS-Documentation) 
``` 
    $ cd <project_folder>
    $ grunt docs
```
After running this task the generated docs will be output to: *`<project_folder>/app/docs`*.  
To run and test it in browser, browse to: `http://<local_server>/<project_folder>/app/docs`

#### <a name="testing"></a> Unit Testing Task
Continuously run tests during development using [Karma](https://karma-runner.github.io) server.   
Describe your tests with [Jasmine](http://jasmine.github.io/edge/introduction.html), each time you save a spec file your code will be re-tested against it, and any errors or warnings will be logged.
``` 
    $ cd <project_folder>
    $ grunt test
```