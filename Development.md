# Architecture
[This Diagram](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1w21BPrcsg4vAAOisTQ41N5AUnZH4GkSE%26export%3Ddownload) gives an overview of the architecture. Note that the Diagram supports clickable links and mouse hovers. This overview should make the repository initialization better understandable.

As we see the extension is made up from 3 major parts:
* [VSCode Extension](https://github.com/hm-riscv/vscode-riscv-venus): Contains all the code for the whole extension. Written in Typescript. Also incorporates venus as a submodule.
* [Venus](https://github.com/hm-riscv/venus): Contains the "Frontend" code of the Venus Simulator. Written in Kotlin. Note that the default branch is js, as this branch exposes most functionality to Javascript. Contains the backend as a submodule
* [Venus Backend](https://github.com/hm-riscv/venusbackend): Contains the backend of the Venus Simulator. Written in Kotlin. Unlike Venus contains no language specific/kotlinjs code.

# Prerequisites
* Git 
* VSCode
* [NodeJS (includes npm)](https://nodejs.org/en/)
* JDK ([Version 8](https://www.oracle.com/java/technologies/downloads/#java8) is recommended and tested, also default for kotlin compiler). Newer versions don't work because of incompatibility with old gradle/kotlin version in backend.  
* [Kotlin Compiler](https://kotlinlang.org/docs/command-line.html)

The Installation of most prerequisites above differs drastically betwenn OS. The way you install the prerequisites shouldn't matter.  
# Initialize the repository
Clone the repository
```
git clone https://github.com/hm-riscv/vscode-riscv-venus.git
```

Switch to the branch you want to develop on for example.
```
git checkout develop
```

Install dependencies 
```
npm install
```

Initialize submodules. You may have to run the command 2 times. Once to init the venus submodule, another time to init the venusbackend. Usually `--recursive` should do the trick. This clones both [Venus](https://github.com/hm-riscv/venus) and [Venus Backend](https://github.com/hm-riscv/venusbackend) repositories and puts them in the appropiate folders.
```
git submodule update --init --recursive
```

We also recommend installing the "ESLint" and "typescipt problem matcher" and "riscv highlighting" extensions. A popup should let you install those extensions when you first launch the extension workspace. Otherwise you can always go to the extension marketplace and filter by recommended to see those two extensions.

# Debugging and Packaging
To start debugging the extension you can simply run the "Extension with Rebuild" Debug launch configuration. 

In the background two packages are built. The first is the Venus Simulator, which consists of Venus and Venusbackend. Both are written in Kotlin and need to be translated to Javascript. 
The second package is the extension itself, which is written in Typescript. Building this extension needs/uses the Venus Simulator Javascript file build before. The extension build process takes the Venus Simulator and itself and wraps it into a single file. 

There are also two more debug launch configuration "Tests" and "Extension no Rebuild". All launch configurations can be viewed and modified under .vscode/launch.json. 

Building all packages from scratch can take some time. That's why there are two tasks provided which can rebuild the extensions automatically in the background. Those tasks are "watch" and "watchVenus". The tasks can be started with "ctrl+shift+p -> run tasks". The tasks can also be run automatically when opening the folder by changing the setting "runOn" in tasks.json. With this setup I recommend to debug the extension with configuration "Extension no Rebuild".

In the following the packaging architecture "stack" is outlined:
* **launch.json:** Holds debug configurations. Uses tasks.json
* **tasks.json:** Exposes commands as tasks to the launch.json and vscode. We use commands declared in package.json
* **package.json:** Holds metadata for the extension. Declares entry points. Also declares commands under "scripts" which can be used by tasks.json. Also some scripts are automatically used like "vscode:prepublish". Those scripts can also be run from the console with "npm run" for example "npm run watch". One advantage is that scripts run this way have full access to the local node_modules folder. webpack for example doesn't have to be installed globally this way. Note that the purpose of this declaration is to expose and combine commands for vscode. The declaration just wraps "real" commands like grunt and webpack commands. 
* **Gruntfile.js:** Grunt config file. Opens the Venus Simulator directory and launches the gradle wrapper to compile the Venus Simulator to Javascript. 
* **webpack.config.js:** The webpack configuration which compiles, packs, and minifies the whole extension into a single Javascript file /dist/extension.js. This entry point is also declared in package.json

Theoretically you can also build the extension with low level commands yourself. Even the watch tasks can be invoked manually. Just look at the package.json for the commands that are used. For example:
```
// npx let's you use local node_modules, similar to declaring scripts in package.json. 
// When u installed grunt and webpack globally u don't need to use npx.
// Executes the grunt file to build the Venus Simulator
npx grunt buildvenus
// Bundle the extension with webpack
npx webpack --mode development
// Use the same command that is also used by tasks.json to build the extension continually
npx webpack --watch --devtool nosources-source-map --mode development
```

To create the final extension file you can simply run vsce. Normally you don't need to do this manually, see [CI-CD](https://github.com/hm-riscv/vscode-riscv-venus/wiki/CI-CD)
```
npm run package
// or
vsce package
```


# Update submodule
```
# pull all changes in the repo including changes in the submodules
git pull --recurse-submodules

# pull all changes for the submodules
git submodule update --remote
```
You can also pull the changes for the repositories individually.




