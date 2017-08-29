These instructions are for compiling, unit testing and debugging the C++ based node.js addon. If you only want to use the qminer module, just follow the steps in README.md.

### Prerequisites

- Python v2.7.3 is recommended. It was also tested on python 2.6.

- [Visual C++ Redistributable Packages for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) download **vcredist_x64.exe** for node.js x64 or **vcredist_x86.exe** for node.js x86.

- Node.js version 8.x, 6.x, 4.x. 

- Install all the required tools and configurations using Microsoft's windows-build-tools using `npm install --global --production windows-build-tools` from an elevated PowerShell or CMD.exe (run as Administrator).

### Build

```
git clone https://github.com/qminer/qminer.git && cd qminer
npm install --build-from-source
```

After the first build you can open the Visual Studio solution file **qminer\build\binding.sln** and build from IDE.

### Run unit tests (from qminer root folder)

	npm test

### Debug C++ code 

Instructions tested on node 0.12.7. For other versions of node change the version accordingly in the instructions below.

Let's say our working directory is "C:\code". 
 - Download [https://nodejs.org/download/release/v0.12.7/node-v0.12.7.tar.gz]
and extract the archive to "C:\code". This will create the folder: "C:\code\node-0.12.7"
	
Build node:

	cd "C:\code\node-0.12.7"
	vcbuild release x64 nosign
	vcbuild debug x64 nosign

Now when you open the solution (binding.sln in qminer\build), first select Debug configuration. 
Then select action_after_build - properties - Debugging and set:
- Command: c:\code\node-0.12.7\build\Debug\node.exe
- Command Arguments: script.js
- Working Directory: path_to_script_folder

### Building debug mode

npm install --build-from-source --debug --msvs_version=2015

### Linear algebra:

TODO
