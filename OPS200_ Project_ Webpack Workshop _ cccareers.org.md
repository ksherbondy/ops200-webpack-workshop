## Project: Webpack Workshop

Make sure you clone the base project from [GitHub](https://github.com/cccareers/ops200-webpack-workshop.git). Also make sure to install **webpack** and **webpack-cli** globally. Follow the commands below:

```sh
# Install webpack and webpack-cli globally
$ npm install -g webpack webpack-cli

# You can confirm it's installed by running
$ webpack -v

# output example (might be a different version)
# 5.104.1
```

## Overview

We're going to use a tool called **webpack** to bundle and compile (or transpile) multiple JavaScript and React files into a single file that can be pulled into an HTML file.

## What is webpack?

**Webpack** is a module bundler for modern JavaScript applications. When **webpack** processes your application, it recursively builds a dependency graph that includes every module your application needs, then packages all of those modules into a small number of bundles - often only one - to be loaded by the browser.

This allows us to split programs and logic into multiple files as well as use code, or modules, authored by other developers and teams. The process of merging it all back into one file is usually referred to as **module bundling**, or just bundling.

**Webpack** also allows us to transform files as it puts them together through tools called loaders. This is most commonly used for transforming newer ES6 code into the more compatible ES5 syntax and for transforming JSX in React files into regular JavaScript.

## File Structure

Let's review the project files

```sh

ops200-webpack-workshop
    |- package.json
    |- public/
        |- index.html
        |- demo.js
```

The **public/** directory will be used to serve our files. Any static files (files that won't be generated) we can place in **public/**. Any built or generated files will be placed in **dist/**, more on that later.

In **public/**, we have a **demo.js** that relies on jQuery and a simple html file that loads both jQuery and the **demo.js** file.

## public/demo.js

```js

// append the text to the root div
$('#root').text('Demo is working!');
```

## public/index.html

```html
<html>
    <head>
        <title>Getting Started</title>
        <script src="https://unpkg.com/jquery@3.2.1"></script>
    </head>

    <body>
        <div id="root"></div>
        <script src="demo.js"></script>
    </body>
</html>
```

## Verify the Current Setup

Before we introduce webpack, let’s confirm the starter project is working as expected.

```sh
# Install dependencies (if you haven’t already)
$ npm install

# Start the Express Server
$ node server.js
```

Open your browser and visit:

```sh
http://localhost:3000
```

You should see:

```sh
Demo is working!
```

In this example, there is an implicit dependency between the **<script>** tags. Our **demo.js** file depends on **jQuery** being included in the page before it runs. This is because **demo.js** never declared a need for **jQuery**, it just assumes that the global variable **$** exists.

This causes a few issues: - It's not immediately apparent that **demo.js** is dependent on an external library. - If a dependency is missing or is loaded in the wrong order the page may break. - We could be including dependencies we do not need, increasing the load time of the site.

Now let's see how we can use **webpack** to solve these issues for this example.

## Creating a Bundle

First, we need to change the directory structure, separating the "source" code from the "distribution" code. The "source" code will go in **src/** and will contain all the code we'll write and edit. The "distribution" code will go in **dist/** and hold the output from the build process.

## **File Structure**

```sh
ops200-webpack-workshop
|- package.json
+ |- dist/
+ |- src/
+   |- index.js
|- public/
    |- index.html
    |- demo.js
```

Inside of **src/** we'll create a new **index.js** and we'll make sure to import the jQuery library from the **index.js** file instead of the **index.html**.

## **src/index.js**

```js
import $ from 'jquery';
// var $ = require('jquery');

$('div').text('Webpack is working!');
```

This file represents the **entry point**. This is the only file that we will have **webpack** load directly. From here, every other module must be loaded by using the special **import** syntax, which is very similar to the **require** used in Node, as shown in the commented line.

Another similarity to Node is that we'll need to use **npm** to install these external libraries.

**Note**: Not all libraries on npm will run in the browser. For example, Express for example runs in Node exclusively and jQuery is made for the browser. It is up to you as a developer to read about the packages, usually through the [npmjs website](http://npmjs.com/)

We will configure webpack to use **src/index.js** as the entry point and bundle all JavaScript files and dependencies into a single file called **bundle.js**. Because of this, we will remove the jQuery <script> tag and any references to demo.js, and instead load bundle.js in index.html.

Webpack will handle compiling and ordering all JavaScript for us, so index.html only needs one <script> tag going forward.

## public/index.html

```html
<html>
    <head>
        <title>Getting Started</title>
    </head>

    <body>
        <div id="root"></div>
        <script src="bundle.js"></script>
    </body>
</html>
```

In this setup, **index.js** explicitly requires **jQuery** to be present. By stating what dependencies a module needs, **webpack** can use this information to generate an optimized bundle where scripts will be executed in the correct order.

Let's run webpack to generate the **bundle.js** file.

### **webpack**

```sh
# Generate the bundle.js file 
$ webpack --mode development ./src/index.js --output-path dist --output-filename bundle.js
```

```sh
# Output generated
asset bundle.js 85.2 KiB [emitted] [minimized] (name: main) 1 related asset
runtime modules 663 bytes 3 modules
cacheable modules 279 KiB
  ./src/index.js 96 bytes [built] [code generated]
  ./node_modules/jquery/dist/jquery.js 279 KiB [built] [code generated]
webpack 5.104.1 compiled successfully in 926 ms
```

**Note:**

Output should look similar to this, but it doesn't have to be exact.

In the command, you can see the first argument **./src/index.js** is the entry point and the last argument **dist/bundle.js** is the output.

## Verify the New Setup

Now when you run **node server.js** in the command line, you should see "webpack is working!" and if you open the dev tools, you'll see only one file was downloaded.

```sh
# Start the Express Server
$ node server.js
```

Open your browser and visit:

```sh
http://localhost:3000
```

You should see:

```sh
Webpack is working!
```

## Modules

Now that webpack is bundling our code into a single file, it’s important to understand how webpack knows which files and libraries to include.

Webpack relies on ES6 modules, which use the **import** and **export** syntax, to build a dependency graph. Starting from **src/index.js**, webpack follows every import statement to determine which files and libraries are required and how they relate to each other.

Although most browsers do not fully support ES6 module syntax on their own, webpack handles this for us. It processes the import and export statements during the build step and generates browser-compatible JavaScript.

Note: By default, webpack only processes import and export statements. It does not transform other modern JavaScript features unless additional tools (like Babel) are configured.

## Using a Configuration File

Most projects will need a more complex setup, which is why **webpack** supports a configuration file. This is much more efficient than having to type in a lot of commands in the terminal.

A **webpack.config.js** file is already present at the root of the project.

### File Structures

```sh

ops200-**webpack**-workshop
|- package.json
|- webpack.config.js
|- dist/
|- src/
    |- index.js
|- public/
    |- index.html
    |- demo.js
```

## **webpack.config.js**

Locate this file and replace its contents with the configuration below.

```js
const path = require('path');

module.exports = {
    mode: 'none',
    entry: './src/index.js',
    output: {
        filename: 'bundle.js',
        path: path.resolve(__dirname, 'dist')
    }
};
```

Now we can run the same process, but instead of placing the extra arguments, we can use a much simpler command from the project root.

```sh
# Run webpack
$ webpack --config webpack.config.js
```

```sh
# Output
asset bundle.js 282 KiB [emitted] (name: main)
runtime modules 937 bytes 4 modules
cacheable modules 279 KiB
  ./src/index.js 96 bytes [built] [code generated]
  ./node_modules/jquery/dist/jquery.js 279 KiB [built] [code generated]
webpack 5.104.1 compiled successfully in 135 ms
```

**Note:**

Output should look similar to this, but it doesn't have to be exact.

If a **webpack.config.js** is present, the **webpack** command picks it up by default. We use the --config option here only to show that you can pass a config of any name. In larger projects you might have multiple config files (ex: webpack.dev.js, webpack.prod.js) and use --config to choose one.

A configuration file allows far more flexibility than simple CLI usage. We can specify loader rules, plugins, resolve options and many other enhancements this way.

### NPM Scripts

Rather than invoking webpack manually, this project already defines a build script in package.json that runs **webpack --mode development**. Using npm scripts is the recommended way to run project-local tooling.

## package.json

```json
{
...
"scripts": {
  "build": "webpack --mode development",
  "start": "npm run build && node server.js"
},
...
}
```

The **npm run build** command can be used in place of the longer commands we used earlier. Note that within **scripts** we can reference locally installed npm packages by name instead of writing out the entire path. This convention is the standard in most npm-based projects and allows us to directly call **webpack**, instead of **./node\_modules/.bin/webpack**.

Now run the following command and see if your script alias works:

```sh
# Run webpack using the build command
$ npm run build
```

```sh
# Output
asset bundle.js 320 KiB [compared for emit] (name: main)
runtime modules 937 bytes 4 modules
cacheable modules 279 KiB
  ./src/index.js 96 bytes [built] [code generated]
  ./node_modules/jquery/dist/jquery.js 279 KiB [built] [code generated]
webpack 5.104.1 compiled successfully in 134 ms
```

```sh
# Serve the project
$ node server.js
```

Open your browser and visit:

```sh
http://localhost:3000
```

You should still see:

```sh
Webpack is working!
```

To take this a step further, a **start** script has been created that automatically runs the build command first and then starts the server. This ensures the latest bundle is always generated before the application runs.

Because of this setup, you only need to run the following command:

```sh
# Build the project and then start the server
$ npm start
```

## Working with React

Now that webpack is working, we’ll update our configuration to ensure it can transform and bundle JSX used by React.

This project already includes the necessary tooling as part of the initial setup when you cloned the repository and ran **npm install**.

To allow webpack to read and transform JSX, it relies on a loader. Loaders process individual files as they are read and bundled together.

For this project, JSX is handled using **babel-loader**, which is already listed in the project’s dependencies and installed.

## **.babelrc**

The Babel tool requires a configuration file named **.babelrc**. This file already exists in the project and defines how Babel should transform our code.

Open the existing .babelrc file and review its contents:

```js
{
  "presets": ["@babel/preset-env", "@babel/preset-react"]
}
```

-   @babel/preset-env handles modern JavaScript features
    
-   @babel/preset-react enables JSX and React syntax
    

Next, we’ll modify the webpack configuration to ensure Babel is used when bundling our source files. Open **webpack.config.js** and update it to match the configuration below, which uses babel-loader.

## webpack.config.js

```js
const path = require('path');

module.exports = {
    mode: 'none',
    entry: './src/index.js',
    output: {
        filename: 'bundle.js',
        path: path.resolve(__dirname, 'dist')
    },
    module: {
        rules: [
            {
                test: /\.js$/,
                exclude: /node_modules/,
                use: {
                    loader: 'babel-loader'
                }
            }
        ]
    }
};
```

We'll update the source file to use React.

## src/index.js

```js
import React from 'react';
import ReactDOM from 'react-dom';

const rootElement = document.getElementById('root');
const sampleComponent = <div> React and webpack are working! </div>;
ReactDOM.render(sampleComponent, rootElement);
```

Great, now we should have a page rendering using the React library.

## Production

Our current webpack setup works well for development, but production environments have different priorities. When deploying an application, we want the final bundle to be smaller, faster, and more efficient. Webpack can handle many of these optimizations for us with minimal changes.

### Running webpack in production mode

The simplest way to enable production optimizations is to run webpack in production mode. This tells webpack to automatically apply performance-focused settings.

```sh
# run webpack in production mode
$ webpack --mode production
```

```sh
# Serve the project
$ node server.js
```

```sh
# Output
asset bundle.js 139 KiB [emitted] [minimized] (name: main) 1 related asset
runtime modules 663 bytes 3 modules
modules by path ./node_modules/react-dom/ 498 KiB 119 modules
modules by path ./node_modules/react/ 54.5 KiB 21 modules
modules by path ./node_modules/fbjs/lib/*.js 26.4 KiB
  ./node_modules/fbjs/lib/warning.js 1.85 KiB [built] [code generated]
  + 20 modules
modules by path ./node_modules/prop-types/ 27.1 KiB
  modules by path ./node_modules/prop-types/*.js 26.7 KiB 3 modules
  modules by path ./node_modules/prop-types/lib/*.js 384 bytes 2 modules
modules by path ./node_modules/react-is/ 2.69 KiB
  ./node_modules/react-is/index.js 196 bytes [built] [code generated]
  ./node_modules/react-is/cjs/react-is.production.min.js 2.49 KiB [built] [code generated]
./src/index.js 263 bytes [built] [code generated]
./node_modules/object-assign/index.js 2.06 KiB [built] [code generated]
./node_modules/create-react-class/factory.js 31.3
```

Open your browser and visit:

```sh
http://localhost:3000
```

You should now see:

```sh
React and webpack are working!
```

### Minification

One of the most important optimizations applied in production mode is minification. Minification reduces file size by removing unnecessary characters such as whitespace, line breaks, and comments. It may also shorten variable and function names.

While the resulting code is difficult for humans to read, it behaves exactly the same when executed by the browser. Smaller files download faster, which leads to improved load times and better performance for users.

Open the generated **bundle.js** file in the **dist** directory.

You’ll see that the file is compressed into far fewer lines, with whitespace removed and variable names shortened. This confirms that running webpack in production mode caused the bundle to be minified, even though the application behaves the same in the browser.

This is a built-in optimization that helps improve load times in production environments.

## Source Maps

After running webpack in production mode, you saw how the bundle becomes smaller and harder to read due to minification. That’s ideal for deployment, but not for everyday development.

To make debugging easier while we continue working locally, we’ll switch back to development mode and enable **source maps**. Source maps allow the browser to reconstruct your original folder structure and display your real source files in DevTools.

We can enable this with a simple change to our webpack configuration. Update **webpack.config.js** to the following:

## webpack.config.js

```js
const path = require('path');
const webpack = require('webpack');

module.exports = {
    mode: 'development',
    devtool: 'source-map',
    entry: './src/index.js',
    output: {
        filename: 'bundle.js',
        path: path.resolve(__dirname, 'dist')
    },
    module: {
        rules: [
            {
                test: /\.js$/,
                exclude: /node_modules/,
                use: 'babel-loader'
            }
        ]
    },
    plugins: [
        new webpack.DefinePlugin({
            'process.env.NODE_ENV': JSON.stringify('development')
        })
    ]
};
```

```sh
# Build the project and then start the server
$ npm start
```

When source maps are enabled, webpack creates an extra file in your dist folder:

```sh
ops200-webpack-workshop
    |- dist/
        |- bundle.js
        |- bundle.js.map   ← new file
```

**bundle.js.map** tells the browser how to link the minified bundle back to your original source code.

## What you’ll see in Chrome DevTools

1.  Open your browser and visit:

```sh
http://localhost:3000
```

2.  Open DevTools → Sources
    
3.  Find the **startnow-ops200-webpack-workshop** section.
    
4.  Expand it to see your original files, such as:
    

```sh
ops200-webpack-workshop
    |- node_modules
    |- src
    |- webpack
```

Chrome uses the bundle.js.map file to display your real source code for easier debugging.

### Exit Criteria

Enter Your Render URL in the next course activity.

-   Make sure all tests pass and push your work up to GitHub.
-   Submit the link to your GitHub repository in the next course activity.

