## Prepare the dev environment

In Ubuntu bash:

```bash
sudo apt-get update
sudo apt-get install build-essential
```

This installs GCC and friends.

## Install Ninja

LLVM uses CMake and Ninja build systems. Ninja is not in apt. So install it manually:

```bash
sudo wget -qO /usr/local/bin/ninja.gz https://github.com/ninja-build/ninja/releases/latest/download/ninja-linux.zip
sudo gunzip /usr/local/bin/ninja.gz
sudo chmod a+x /usr/local/bin/ninja
ninja --version
```

This should print someting newer than `1.11.0`.

## Install CMake

Now install `CMake`.
```bash
sudo apt-get install cmake
```

## Acquire LLVM sources

`Argentum` uses the newest (o far it's LLVM-16).
So it is how to install it.

Go to https://releases.llvm.org/ and pick one (don't use via Git, it's unstable).
click `download` and on the next page right click `Source code(tar.gz)` and copy the URL.
In my case the URL is https://github.com/llvm/llvm-project/archive/refs/tags/llvmorg-16.0.0.tar.gz

In bash type (replace my URL with yours):

```bash
mkdir ~/proj && cd $_
wget -qO llvm16.tgz https://github.com/llvm/llvm-project/archive/refs/tags/llvmorg-16.0.0.tar.gz
tar -xzf llvm16.tgz
rm llvm16.tgz
```
The `tar.gz` archive contains one directory named after LLVM version, in my case it's  `llvm-project-llvmorg-16.0.0`.

## Build LLVM

Now we need two additional directories:
* one where everything will be configured and built,
* and another one where the built LLVM will be installed.

The first one should reside inside the `llvm-project-llvmorg-16.0.0`. It must be created manually. Usually it is `build`.

The second one is outside the `llvm-project-llvmorg-16.0.0`. I'll place it in `~/proj/llvm-16.0.0`.

Now make the CMake to prepare the Ninja build files:

```bash
cd llvm-project-llvmorg-16.0.0
mkdir build-dbg
cmake -S llvm -B build-dbg -G Ninja \
-DLLVM_BUILD_RUNTIME=OFF -DLLVM_BUILD_EXAMPLES=OFF -DLLVM_BUILD_TESTS=OFF -DLLVM_BUILD_UTILS=OFF \
-DCMAKE_BUILD_TYPE=MinSizeRel \
-DLLVM_TARGETS_TO_BUILD=X86 \
-DCMAKE_INSTALL_PREFIX=$(pwd)/../llvm-16.0.0
```

And now let's make the CMake to call Ninja to do the actual build:

```bash
cd build/
cmake --build .
```
It might take hours to build.

Few hours later...\
It's time to put the built artifacts to the `install-prefix` location:

```bash
cmake --build . --target install
```

Congrats! LLVM libs, headers, tools and cmake configs are in `~/llvm16.0.0` and ready to use.

## Add LLVM to project:

Add to `CMakeLists.txt`

```
find_package(LLVM REQUIRED CONFIG PATHS ../llvm16.0.0/lib/cmake/llvm NO_DEFAULT_PATH)

# This is to make sure all ok:
message(STATUS "Found LLVM ${LLVM_PACKAGE_VERSION}")
message(STATUS "Using LLVMConfig.cmake in: ${LLVM_DIR}")

include_directories(${LLVM_INCLUDE_DIRS})
add_definitions(${LLVM_DEFINITIONS})
llvm_map_components_to_libnames(llvm_libs support core nativecodegen orcjit) # add yours

#use llvm_libs where needed
target_link_libraries(...TARGET...
    ....
    ${llvm_libs})

```
