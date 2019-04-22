This page describes the toolchain used to build `dcgp.js`. First off a diagram of the toolchain is provided. After the diagram all parts of the toolchain are covered in more detail.


***


<p align="center">
  <img alt="dcgp.js toolchain" width="770" src="https://user-images.githubusercontent.com/26207957/56466951-0a395400-6419-11e9-888e-94d1aa534766.png">
</p>

## Docker images
The toolchain works in a 32-bit Ubuntu environment provided as a docker image called [`mikeheddes/dcgp.js-dependencies`](https://github.com/mikeheddes/dcgp.js-dependencies-image). This docker image has all dcgp's dependencies pre-installed. The image starts from the [`mikeheddes/emscripten-32bit`](https://github.com/mikeheddes/emscripten-32bit-image) image which has a 32-bit version of Emscripten installed on a 32-bit Ubuntu environment and has `node.js` installed and some other commonly used tools like `git`. The exact way dependencies and tools are installed in each image can be found in the `Dockerfile` of each repository. The `mikeheddes/emscripten-32bit` image also sets Emscripten's environment variables which makes it possible to use Emscripten's compiler by calling `emcc`.

## Step 1: building C++
`npm run build:cpp` runs `/build.cpp.js` which first resolves all files matching the `src/cpp/**/*.cpp` expression. These files are passed to the `emcc` command which transforms the files to the `dcgp.bc` bytecode file. Then lastly the `dcgp.bc` file and all dcgp's dependencies bytecode files are passed to `emcc` which links all the files together and outputs `dcgp.wasm` and `dcgp.js`. `dcgp.js` is the JavaScript glue code to start the module. 

The last `emcc` command to combine all the bytecode files to a wasm file also gets a `pre.js` file which is prepended to the `dcgp.js` output file. The `pre.js` file overrides some functions declared in the `dcgp.js` glue code to remove control over the WebAssembly module by Emscripten's glue code. Because of this the `initialise` function was added which the user must call and provide the `dcgp.wasm` file so the users are not limited to Emscripten's default location, which is the same location as the file that initialises WebAssembly. A use case for a custom wasm file location could be if one uses Webpack and enables hashes in the `file-loader` module to help with caching files, or when one uses a CDN to distribute the `dcgp.wasm` file.

## Step 2: building JavaScript
`npm run build:js` executes Rollup which bundles all JavaScript files including the generated `dcgp.js` glue code file and uses Babel to compile next generation JavaScript to JavaScript supported by all major browsers. Rollup generates two bundled JavaScript files, the first one is a universal module definition (UMD) bundle which can be used on any platform (browsers, node.js, etc.). The second is an ES module which preserves the new JavaScript `import`/`export` syntax, this bundle can be used in modern JavaScript projects. Webpack will for example by default look for the ES module (specified in the `module` field of `package.json`).

The `package.json` file holds a reference to the two bundles in the `main` and `module` properties for the UMD and ES module respectively. The generated files and a copy of the `dcgp.wasm` file are stored in `/lib/`. When running `npm publish` these files are send to NPM and anyone is able to `npm install dcgp@latest` for the latest stable or `npm install dcgp@next` for the latest unstable version.


