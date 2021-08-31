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

# Update submodule
```
# pull all changes in the repo including changes in the submodules
git pull --recurse-submodules

# pull all changes for the submodules
git submodule update --remote
```

# Architecture
[This Diagram](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1w21BPrcsg4vAAOisTQ41N5AUnZH4GkSE%26export%3Ddownload) gives an overview of the architecture. Note that the Diagram supports clickable links and mouse hovers.

