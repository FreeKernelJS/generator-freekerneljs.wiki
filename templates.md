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
Currently both templates offer the same features, and only differ by the UI library being used.  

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


#### :pencil: <a name="freekerneljs-basic-app"></a> freekerneljs-basic-app:  
A basic application which uses AngularJS as the MVC framework, combined with Bootstrap to provide the UI design.  
Please refer to the [freekerneljs-basic-app repository](https://github.com/FreeKernelJS/freekerneljs-basic-app) for more information.


#### :pencil: <a name="freekerneljs-basic-app-md"></a> freekerneljs-basic-app-md:  
A basic application which uses AngularJS as the MVC framework, combined with Angular Material to provide the UI design.   
Please refer to the [freekerneljs-basic-app-md repository](https://github.com/FreeKernelJS/freekerneljs-basic-app-md) for more information.


# <a name="custom"></a> Creating a Custom Template
The collection of templates can be enlarged by creating new templates and adding them to the generator.  
Each template is in fact represented by an independent npm package (if you have no knowledge regarding what npm is, you can start here: [npm Documentation](https://docs.npmjs.com/)).  

Start by creating a new template package which consists on the following folders structure and files names:  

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
**If you will not stick to this structure the template could not be used incorporated into the generator.**
* The `package.json` file must use a valid format defined by Node.js, and include "name" and "version" values.  
* `bowerrc` file must not have a leading dot at the beginning of the file name.  
* `_bower.json` file must use a valid format defined by Bower, and the file name must start with an underscore.  
* `app` folder must include `app.js` and `index.html` files.
  * All JavaScript files must be located under the `src` folder.
  * Use `test` folder to add testing to the application.
  * `docs` folder is optional. If you wish to add some custom content to the documentation you can use the `content` folder for this purpose. 
  * If you use Sass to add styling to your application you must locate all your scss files inside the `scss` folder.

When the template is ready, switch to your workspace and install the new package:
```
    $ cd <workspace_folder>
    $ npm install <package>
```
The package can be installed from any repository or from a local folder as described here: [npm install](https://docs.npmjs.com/cli/install).  

Finally you will need to list your package as a template that can be used by the generator.  
From your workspace: open the `templates.json` file.  
List the new template package name in the `templates` array.  
If you wish it to become the default template, you also need to set it as the value of `defaultTemplate` parameter.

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

Now each time you run the generator you can use the new template.