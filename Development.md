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