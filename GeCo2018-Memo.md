## Gepard Graphics

**Gepard Conference**,
Szeged
2018

Attendees: _Dániel Bátyai_ ([dbatyai](https://github.com/dbatyai)), _Zsolt Borbely_ ([bzsolt](https://github.com/bzsolt)), _Attila Dusnoki_ ([dati91](https://github.com/dati91)) _Kristóf Kosztyó_ ([kkristof](https://github.com/kkristof)), _Szilárd Ledán_ ([szledan](https://github.com/szledan)), _Péter Gál_ ([elecro](https://github.com/elecro))

---

### Overview

* Scripts were refactored
* The GL2D Path api works!
* Awesome transformations (path only)
* Image class overview
* Image related functions is working on vulkan
* SPIR-V magic by @elecro
* Planing

---

### Discussion

* merge development branches
* separate apps build from lib
* findgepard cmake
* x11/xcb
* EGL extensions (debug)
* third party dependency build script with stampfile
* svg opening/reading in library (libsvgtiny?)
* disable log colors/log level/+log file with env variables
* make install
* clang format
* android build
* docker
* gitter badge -> freenode
* real life use case

* GLES2:
* finish path api
* image support
* font support

* VULKAN:
* javascript binding
* transformations
* clearRect
* (clipping)
* path
* integrate kiln 

* update README:
```
1. Quick Start
  basic build and usage guide
2. Building, build options
  dependencies, verbose build guide, config options
3. Runtime configuration
  environment variables
4. Usage/embedding guide
  surfaces, examples
```
* add CONTRIBUTING.md

* Update source layout:
```
apps
  CMakeLists.txt
cmake
libgepard
  docs
  src
  tests
  CMakeLists.txt
layouttests
  CMakeLists.txt
thirdparty
  src
  lib
  (bin)
tools
README.md
CONTRIBUTING.md
```