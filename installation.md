#Contents
1. [Step 1: Install Node.js](#nodejs)
2. [Step 2: Install Yeoman, Grunt and Bower](#bower)
3. [Step 3: Install FreeKernelJS Generator](#freekerneljs)
4. [Problems During Installation](#problems)
  1. [Error: EACCES mkdir](#error-per)
  2. [peerDependencies Warning](#peerDependencies)
5. [Recommendations](#recommendations)
  1. [Install Git](#git)
  2. [Install Ruby](#ruby)

# Install FreeKernelJS
Follow these steps to setup your environment and install FreeKernelJS:

#### <a name="nodejs"></a> Step 1: 
Install [Node.js](https://nodejs.org) (including npm)

#### <a name="bower"></a> Step 2: 
Install [Bower](http://bower.io/), [Yeoman](http://yeoman.io/), and [Grunt](http://gruntjs.com/) globally:  
``` $ npm install -g bower yo grunt-cli ```

#### <a name="freekerneljs"></a> Step 3: 
Install FreeKernelJS Generator globally:   
``` $ npm install -g generator-freekerneljs ```

-------------------------------------------------------------

#### <a name="problems"></a> Problems During Installation 
* <a name="error-per"></a> **Error: EACCES mkdir**
```
npm http GET https://registry.npmjs.org/bower
npm http 304 https://registry.npmjs.org/bower
npm ERR! Error: EACCES, mkdir '/usr/local/lib/node_modules/bower'
npm ERR!  { [Error: EACCES, mkdir '/usr/local/lib/node_modules/bower']
npm ERR!   errno: 3,
npm ERR!   code: 'EACCES',
npm ERR!   path: '/usr/local/lib/node_modules/bower',
```
Make sure to have the **appropriate permissions or root access**, so you will be able to install it globally.  
For example, on iOS use "sudo": `sudo npm install -g bower yo grunt-cli`.

* <a name="peerDependencies"></a> **peerDependencies Warning**
```
npm WARN peerDependencies The peer dependency yo@>=1.0.0 included from generator-freekerneljs will no
npm WARN peerDependencies longer be automatically installed to fulfill the peerDependency
npm WARN peerDependencies in npm 3+. Your application will need to depend on it explicitly.
```
Warnings can be ignored, however if you want to fix this you will need to uninstall the generator, update Yeoman, then re-install:
```
  $ npm uninstall -g generator-freekerneljs
  $ npm update -g yo
  $ npm install -g generator-freekerneljs
```

#### <a name="recommendations"></a> Recommendations
- <a name="git"></a> Install [Git](http://git-scm.com/).
- <a name="ruby"></a> Install [Ruby](https://www.ruby-lang.org/en/) with gem sass.  
First you need to test if Ruby and Sass are installed on your machine:
``` 
$ ruby -v
$ sass -v 
```
If command not found, to install Ruby use an installer or a manager: [Windows](http://rubyinstaller.org/downloads/), [iOS](http://railsinstaller.org/en), [Linux](https://www.ruby-lang.org/en/documentation/installation/).  
Then install the gem sass: 
``` 
    $ gem install sass
```