These instructions are for compiling, unit testing and debugging the C++ based node.js addon. If you only want to use the qminer module, just follow the steps in README.md.

### Prerequisites

Apple XCode 

Python v2.7.3 is recommended. The latest version of Mac OS X, El Capitan, comes with Python 2.7 out of the box. It was also tested on python 2.6. It doesn't work on python 3.

	brew install python

Node.js version 7.x, 6.x, 5.x, 4.x or 0.12.x.

### Build

	git clone https://github.com/qminer/qminer.git && cd qminer
	npm install --build-from-source

### Run unit tests (from qminer root folder)

	npm test

### XCode 

To generate XCode project files, say:

	npm install node-gyp -g
	node-gyp configure -- -f xcode