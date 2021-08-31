# Architecture
[This Diagram](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1w21BPrcsg4vAAOisTQ41N5AUnZH4GkSE%26export%3Ddownload) gives an overview of the architecture. Note that the Diagram supports clickable links and mouse hovers. This overview should make the repository initialization better understandable.

As we see the extension is made up from 3 major parts:
* [VSCode Extension](https://github.com/hm-riscv/vscode-riscv-venus): Contains all the code for the whole extension. Written in Typescript. Also incorporates venus as a submodule.
* [Venus](https://github.com/hm-riscv/venus): Contains the "Frontend" code of the Venus Simulator. Written in Kotlin. Note that the default branch is js, as this branch exposes most functionality to Javascript. Contains the backend as a submodule
* [Venus Backend](https://github.com/hm-riscv/venusbackend): Contains the backend of the Venus Simulator. Written in Kotlin. Unlike Venus contains no language specific/kotlinjs code.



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

Run Grunt to build venus and place the build-files in the right folder. This translates the Venus Simulator which is written in Kotlin to Javascript. This step is necessary everytime a change is made in Venus or Venusbackend.
```
npx grunt buildvenus
```

# Packaging
There are two packages we need to build. The first is the Venus Simulator, which consists of Venus and Venusbackend. To build the Venus Simulator run the command.
```
npx grunt buildvenus
```
This uses the Gruntfile.js in the root directory which runs gradlew in the Venus directory. The Venus and Venusbackend Kotlin files are build according to the build.gradle in the Venus root directory. As a last step grunt copies the venus.js from the build folder to the root folder. This venus.js file contains all logic of the Venus Simulator. From this directory the Venus Simulator is then imported by the VSCode extension.

The VSCode extension also needs to be built. For this we use [webpack](https://code.visualstudio.com/api/working-with-extensions/bundling-extension#using-webpack). This bundles the whole extension, including the Venus Simulator and puts creates /dist/extension.js. A link to this file is given in the package.json main entry. You can start this build process manually with:
```
npm run webpack
```
Note however that this is done automatically when starting to debug the extension and also when the extension is bundled with vsce. So normally this is not needed to do manually.


# Update submodule
```
# pull all changes in the repo including changes in the submodules
git pull --recurse-submodules

# pull all changes for the submodules
git submodule update --remote
```
You can also pull the changes for the repositories individually.




