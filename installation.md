# Contents
1. [Step 1: Install Git](#git)
2. [Step 2: Install Node.js](#nodejs)
3. [Step 3: Install Yeoman, Grunt and Bower](#bower)
4. [Step 4: Install FreeKernelJS Generator](#freekerneljs)
5. [Problems During Installation](#problems)
  1. [Error: EACCES](#error-per)
  2. [Error: npm ERR!](#error-npm)
  3. [Warning: fsevents](#fsevents)
  4. [Warning: peerDependencies](#peerDependencies)
6. [Recommendations](#recommendations)
  2. [Install Ruby](#ruby)

# Install FreeKernelJS
Follow these steps to setup your environment and install FreeKernelJS:

#### <a name="git"></a> Step 1:
Install [Git](http://git-scm.com/).

#### <a name="nodejs"></a> Step 2: 
Install [Node.js](https://nodejs.org)

#### <a name="bower"></a> Step 3: 
Install [Bower](http://bower.io/), [Grunt](http://gruntjs.com/), and [Yeoman](http://yeoman.io/) globally:  
```
    $ npm install -g bower grunt-cli yo
```

#### <a name="freekerneljs"></a> Step 4: 
Install FreeKernelJS Generator globally:   
```
    $ npm install -g generator-freekerneljs
```

-------------------------------------------------------------

# <a name="problems"></a> Problems During Installation 
#### <a name="error-per"></a> Error: EACCES
```
npm http GET https://registry.npmjs.org/bower
npm http 304 https://registry.npmjs.org/bower
npm ERR! Error: EACCES, mkdir '/usr/local/lib/node_modules/bower'
npm ERR!  { [Error: EACCES, mkdir '/usr/local/lib/node_modules/bower']
npm ERR!   errno: 3,
npm ERR!   code: 'EACCES',
npm ERR!   path: '/usr/local/lib/node_modules/bower',
```
Make sure to have the **appropriate permissions or root access**, so you will be able to install packages globally.  
On Windows you must have installation and access permissions set for your user.  
On iOS use "sudo": `sudo npm install -g bower yo grunt-cli`.  
On Linux use "sudo" for the specific targeted folder: `sudo chown -R $USER /usr/local/lib/node_modules`.  
> For further explanation about using sudo when installing npm packages on Linux you can refer to this article: [Sets your user account](http://foohack.com/2010/08/intro-to-npm/)


#### <a name="error-npm"></a> Error: npm ERR!
```
npm ERR! tar.unpack error reading ...
```
When re-installing frequently sometimes npm's cache gets confused. You can reset it using:
```
npm cache clean
```
Then run the generator again.  
For other issues with npm: [Troubleshooting](https://github.com/npm/npm/wiki/Troubleshooting)

#### <a name="fsevents"></a> Warning: fsevents
```
npm WARN optional dep failed, continuing fsevents@0.3.6
```
The "FSEvents" package (been required by Karma) is only available for OS X so if you are installing on a different platform this warning will appear.  
It is safe to ignore it and continue as usual.

#### <a name="peerDependencies"></a> Warning: peerDependencies
```
npm WARN peerDependencies The peer dependency yo@>=1.0.0 included from generator-freekerneljs will no
npm WARN peerDependencies longer be automatically installed to fulfill the peerDependency
npm WARN peerDependencies in npm 3+. Your application will need to depend on it explicitly.
```
Any peerDependencies warnings can safely be ignored.  
If you would like to read more about it please refer to the [Peer Dependencies article](http://blog.nodejs.org/2013/02/07/peer-dependencies/) on their official website.

# <a name="recommendations"></a> Recommendations
- <a name="ruby"></a> Install [Ruby](https://www.ruby-lang.org/en/) with gem sass.  
First you need to test if Ruby and Sass are installed on your machine:
``` 
    $ ruby -v
    $ sass -v 
```
If command not found -  
To install Ruby use an installer or a manager: [Windows](http://rubyinstaller.org/downloads/), [iOS](http://railsinstaller.org/en), [Linux](https://www.ruby-lang.org/en/documentation/installation/).  
Then install the gem sass: 
``` 
    $ gem install sass
```