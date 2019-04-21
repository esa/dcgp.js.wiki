This page describes the toolchain used to build `dcgp.js`. First off an overview of the toolchain with all its parts is provided with the help of a diagram. After the diagram all parts of the toolchain are covered in more detail.


***


<p align="center">
  <img alt="dcgp.js toolchain" width="770" src="https://user-images.githubusercontent.com/26207957/56466951-0a395400-6419-11e9-888e-94d1aa534766.png">
</p>

## Docker images
The toolchain works in a 32-bit Ubuntu environment provided as a docker image called [`mikeheddes/dcgp.js-dependencies`](https://github.com/mikeheddes/dcgp.js-dependencies-image). This docker image has all dcgp's dependencies pre-installed. The image starts from the [`mikeheddes/emscripten-32bit`](https://github.com/mikeheddes/emscripten-32bit-image) image which has a 32-bit version of Emscripten installed on a 32-bit Ubuntu environment and has `node.js` installed and some other commonly used tools like `git`. The exact way dependencies and tools are installed in each images can be found in the `Dockerfile` of each repository.

## Step 1: building C++
When executing `npm run build:cpp` it runs `/build.cpp.js` which first resolves all files matching the `src/cpp/**/*.cpp` expression. These files will then be passed to the `emcc` command which transforms the files to a `dcgp.bc` bytecode file. Then lastly the `dcgp.bc` file and all dcgp's dependencies bytecode files are passed to `emcc` which links all the files together and outputs `dcgp.wasm` and `dcgp.js`. `dcgp.js` is the JavaScript glue code to start the module. 

The last `emcc` command to combine the bytecode to a wasm file also gets a `pre.js` file which is prepended to the `dcgp.js` output file. The `pre.js` file contains function overrides from the `dcgp.js` glue code to remove control over the WebAssembly module away from Emscripten's glue code. This way we were able to add the `initialise` function which you must provide the `dcgp.wasm` file yourself so you are not limited to Emscripten's default location, which is the same location as the file that initialises WebAssembly. A use case for a custom wasm file location could be if you use Webpack and use hashes in the file-loader module to help with caching files.

## Step 2: building JavaScript
...



