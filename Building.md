This page lists various tips to build kakoune with specific options or on esoteric platforms.
For more common info about building, refer to the dedicated section in the README.

### Building with [[clang|Clang]]
Bash shell
```sh
cd src
export CXX=clang++; make
```

Fish shell
```sh
cd src
env CXX=clang++ make
```

### Building on GuixSD
```sh
cd kakoune/src
guix environment --ad-hoc gcc@6.3.0 make@4.2.1 boost@1.61.0 ncurses@6.0 libstdc++@4.9.4 binutils@2.27
make
env LD_LIBRARY_PATH=$LIBRARY_PATH ./kak
```