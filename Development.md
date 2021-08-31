# Architecture
[This Diagram](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1w21BPrcsg4vAAOisTQ41N5AUnZH4GkSE%26export%3Ddownload) gives an overview of the architecture. Note that the Diagram supports clickable links and mouse hovers. This overview should make the repository initialization better understandable.

As we see the extension is made up from 3 major parts:
* [VSCode Extension](https://github.com/hm-riscv/vscode-riscv-venus): Contains all the code for the whole extension. Written in Typescript. Also incorporates venus as a submodule.
* [Venus](https://github.com/hm-riscv/venus): Contains the "Frontend" code of the Venus Simulator. Written in Kotlin. Note that the default branch is js, as this branch exposes most functionality to Javascript. Contains the backend as a submodule
* [Venus Backend](https://github.com/hm-riscv/venusbackend): Contains the backend of the Venus Simulator. Written in Kotlin. Unlike Venus contains no language specific/kotlinjs code.



# Initialize the repository

Switch to the branch you want do develop on for example
```
git checkout develop
```

Install dependencies 
```
npm install
```

Initialize submodules. You may have to run the command 2 times. Once to init the venus submodule, another time to init the venusbackend. Usually `--recursive` should do the trick.
```
git submodule update --init --recursive
```

Run Grunt to build venus and place the build-files in the right folder
```
npx grunt buildvenus
```

# Packaging


# Update submodule
```
# pull all changes in the repo including changes in the submodules
git pull --recurse-submodules

# pull all changes for the submodules
git submodule update --remote
```
# pull 



