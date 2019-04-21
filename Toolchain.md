This page describes the toolchain used to build `dcgp.js`. First off an overview of the toolchain with all its parts is provided with the help of a diagram. After the diagram all parts of the toolchain are covered in more detail.


***


<p align="center">
  <img alt="dcgp.js toolchain" width="770" height="362" src="https://user-images.githubusercontent.com/26207957/56466951-0a395400-6419-11e9-888e-94d1aa534766.png">
</p>

## Docker images
The toolchain works in a 32-bit Ubuntu environment provided as a docker image called [`mikeheddes/dcgp.js-dependencies`](https://github.com/mikeheddes/dcgp.js-dependencies-image). This docker image has all dcgp's dependencies pre-installed. The image starts from the [`mikeheddes/emscripten-32bit`](https://github.com/mikeheddes/emscripten-32bit-image) image which has a 32-bit version of Emscripten installed on a 32-bit Ubuntu environment and has `node.js` installed and some other commonly used tools like `git`. The exact way dependencies and tools are installed in each images can be found in the `Dockerfile` of each repository.

## Step 1: C++ building
...


