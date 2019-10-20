Welcome to the Codeforces++ wiki, the official documentation for this project. Here's some information to get you started:

## Building the Userscript
We use [parcel](https://parceljs.org) to bundle the javascript and [yarn](https://github.com/yarnpkg) as the package manager. To build in watch mode just run `yarn start` in your terminal, or `yarn build` to build in production mode. The outputs will be in the `dist/` directory

## Structure
All of the userscript js files are found in the `src/` folder. Outside of this folder there are currently only 2 js files: `meta.js` -- the header of the userscript -- and `bundler.js` -- a script that runs after the parcel build to add the header to the final build file.

Every file except for `index.js`, `config.js` and `dom.js` add some specific functionality to the userscript, like adding a tutorial button or updating the standings periodically. These modules are called once in `index.js` to add the desired functionality. They're usually pretty small files and don't communicate with other modules, so understanding them should be straightforward.