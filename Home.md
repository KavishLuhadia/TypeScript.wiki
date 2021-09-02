Welcome to the TypeScript wiki!

Create a node project 
Initialize a node project 
npm init
This will create a package.json file, this is required to create a node artifact. We can give it a name, version, etc. and publish it to npm repository.

Inside package.json we have a "main" section and its value is index.js. This is the starting point of our application.

Create a typescript file "index.ts".
Compile using "tsc index.ts", we will get a file name index.js inside "out" directory created by typescript compiler.

Now to run the file  ==> node index.js

Instead of writing two commands for compilation and run, what we can do is inside package.json "scripts" node, we can create script target here lets say we create "start" : "tsc index.ts && node index.js"
We can now fire only one command for compilation and running the file and the command is npm start.

Installing libraries and type definitions 

Lets say we want to import lodash library
npm install lodash
We want to import everything from the library, 
import * as lod from lodash (lod is just a variable name, we can give any name)
We also need to install type definatio  of lodash by doing npm install @types/lodash. lodash is a JS library, when we did npm install at that time JS library gets installed in our project. But here we are using typescript, we need to install type definitions for third party libraries so that autocomplete will work and we have type-checking capabilities.
More information about typescript definitions of all other JS libraries can be found at 
https://github.com/DefinitelyTyped/DefinitelyTyped

Note: When we pass in files for compilation with "tsc src/index.ts", our tsconfig.json is ignored. nom build script should just be tsc without passing any files. 
 
 