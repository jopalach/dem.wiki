### yaml file
It would be nice to just have a single yaml file which defines the development environment. For example
```
dependencies:
   all:
      qt: 4.8.6
      gitpython: latest

   linux:
     x11: latest

   windows:
     boost: 1.54.0
     my_lib: dev
        path: C:\workspaces\my_lib\package
```
The structure gives the following:
- Specifies dependencies that all builds need
- Can specify individual dependencies based on platform
   - It wont look for the dependencies that are not for the current platform
- The *dev* version adds a *path* variable. This is useful if your working on a library that integrates into another. Then you do not need to always make new packages, just point it to your library sandbox

### Installing the dependencies
dem should be able to just go off and find all the dependencies and install them correctly. It could use a preference system to find the packages, or error if it cant. For example:
- Go off to the custom remote repo, and check for the package.
   - Found? Install it
   - Not found? 
      - Go off to the yum repo and search for the package
         - Found? Install it
         - Not found? Go off to pip and search for the package...

It should also know how to install each package:
- zip, tar, tar.gz,... Extract it
- rpm, deb,... install it with correct command
- dem... look inside for path

### The package.dem file
Instead of copying zips, tars, rpms all over the place, the project.dem file will tell dem where to go to get the file.
This file can just be in yaml format to make it easy to read. It should also be able to specify a custom install/uninstall command. For example:
```
location: //network/dem_repo/{{ platform }}
install:
   windows: msiexec /i {{ dem_install_path }} ...
```
or for example, what if one platform has a system install while another has a zip install
```
location:
   windows: <path to zip package>
```
this would know what to do for windows, then move on and try the next place for the package (ie. go to yum and see if it has it)
