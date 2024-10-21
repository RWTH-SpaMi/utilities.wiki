# General Information
Some general information can be found at https://help.itc.rwth-aachen.de/service/rhr4fjjutttf/

## Access
There are [different login nodes available](https://help.itc.rwth-aachen.de/service/rhr4fjjutttf/article/0a23d513f31b4cf1849986aaed475789/) to access the HPC cluster. It is important to remember that they all access the same file system!

# Software Stack

## The `zsh` shell
The ...
`source ~/.zshrc`

## [`module` system](https://help.itc.rwth-aachen.de/service/rhr4fjjutttf/article/450d33cc19fd4e50b1dd07027e9b55bd/)
The HPC cluster is equipped with a lot of pre-installed software. 

>[!WARNING]
>Upon login, there is a possibility that non-default modules are loaded. The most likely reason is a modification of the file `~/.zshrc`, which is 'loaded' upon login. This file gets modified for the compchem lecture.

>[!IMPORTANT]
>Some modules are not available by default, which causes the `module load <module name>` to fail. You have to load another module for them to become available. To find out which module(s) you have to load, use `module spider <module name>`.
