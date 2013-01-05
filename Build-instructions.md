# Build instructions

Currently there is no need to build the sources, but in future versions they will aid in combining the sources and performing tests to prevent regressions due to optimizations and code changes.

## Dependencies
 * node.js > 0.8.0
 * npm
 * grunt >= 0.3.0
 * jshint

## Installation

You need to have access to a recent version of `node.js` and `npm`. Installation instructions for this can be found at [HowToNode.org - Introduction to npm](http://howtonode.org/introduction-to-npm). After you have installed these components, perform:

    $ npm install

from the root of the repository. This will install all necessary components as described in the `package.json`. After this you can perform the main build task using the command:

    $ grunt

which starts a `jshint`.