#Contents
1. [About Templates](#about)
2. [List of Templates](#list)
  1. [freekerneljs-basic-app](#freekerneljs-basic-app)
  2. [freekerneljs-basic-app-md](#freekerneljs-basic-app-md)
3. [Creating a Custom Template](#custom)

# <a name="about"></a> About Templates
FreeKernelJS offers a collection of templates from which you can choose one to generate a Web app.   
Each template contains different features and UI libraries, and can be used to generate a variety of applications.  

# <a name="list"></a> List of Templates 
The following templates are available for generating applications.  
  
#### :pencil: <a name="freekerneljs-basic-app"></a> freekerneljs-basic-app:  
A basic application which uses AngularJS as the MVC framework, combined with Bootstrap to provide the UI design.  
Please refer to the [freekerneljs-basic-app repository](https://github.com/FreeKernelJS/freekerneljs-basic-app) for more information.

**Features**:
  * Routing and sharing data between different sections in the application.
  * Modular architecture that can be extended.
  * Define a Theme to be used in the application.
  * Best practices for performance.
  * Responsive UI
  * Http service
  * Localization
  * Sass CSS preprocessors.
  * Documentation format and configurations, to be used with ngdoc.
  * Unit testing with Jasmine.
  * HTML 5 structure.


#### :pencil: <a name="freekerneljs-basic-app-md"></a> freekerneljs-basic-app-md:  
A basic application which uses AngularJS as the MVC framework, combined with Angular Material to provide the UI design.   
Please refer to the [freekerneljs-basic-app-md repository](https://github.com/FreeKernelJS/freekerneljs-basic-app-md) for more information.

**Features**:
  * Routing and sharing data between different sections in the application.
  * Modular architecture that can be extended.
  * Best practices for performance.
  * Responsive UI
  * Http service
  * Localization
  * Sass CSS preprocessors.
  * Documentation format and configurations, to be used with ngdoc.
  * Unit testing with Jasmine.
  * HTML 5 structure.


# <a name="custom"></a> Creating a Custom Template
The collection of Templates can be enlarged by creating new Templates and import them into FreeKernelJS Generator.  

Each Template is in fact represented by an independent package or a Git repository, that can also be published using npm (if you have no knowledge regarding what npm is, you can read about it here: [npm Documentation](https://docs.npmjs.com/)).  

**Step 1**: Start by creating a new `Template package` which consists on the following folders structure and files names:  

```
.
└── app/
│   ├── assets/
│   │   └── scss
│   ├── docs/
│   │   └── content/    
│   ├── src/
│   ├── test/
│   ├── app.js
│   └── index.html
├── _bower.json
├── bowerrc
└── package.json
```
**If you will not stick to this structure the Template could not be used incorporated into the Generator.**
* The `package.json` file must use a valid format defined by npm, and includes the "name" and "version" fields ([Specifics of npm's package.json handling](https://docs.npmjs.com/files/package.json)). 
* `bowerrc` file must not have a leading dot at the beginning of the file name.  
* `_bower.json` file must use a valid format defined by Bower, and the file name must start with an underscore ([bower.json example](http://bower.io/docs/creating-packages/#bowerjson-example)).  
* `app` folder must include `app.js` and `index.html` files.
  * All JavaScript files must be located under the `src` folder.
  * Use `test` folder to add testing to the application.
  * `docs` folder is optional. If you wish to add some custom content to the documentation you can use the `content` folder for this purpose. 
  * The `scss` folder: this folder only contains the `app.scss' file, which being used as a pointer to the selected theme. For more information please read: [Creating A Custom Theme](/FreeKernelJS/generator-freekerneljs/wiki/Themes#custom).

**Step 2**: When the `Template package` is ready, switch to your workspace and install the new package:
```
    $ cd <workspace_folder>
    $ npm install <package>
```
The package can be installed from any repository or from a local folder as described here: [npm install](https://docs.npmjs.com/cli/install).  

**Step 3**: Finally you will need to list the new package as a Template that can be used by the Generator.  
* From your Workspace: open the `templates.json` file.  
* List the new `Template package` name inside the `templates` array.  
* If you wish it to become the default selected Template when running the Generator, you also need to set it as the value for `defaultTemplate` field.

Example:
```
{
  "templates": [
    "freekerneljs-basic-app",
    "freekerneljs-basic-app-md",
    "my-template"                  // Add your template here
  ],
  "defaultTemplate": "my-template" //Set it as the default template (optional)
}
```

Now each time you run the Generator you can use the new Template.