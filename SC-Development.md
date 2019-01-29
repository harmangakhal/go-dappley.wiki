# Dappley V8 Development Environment Setup

## Building V8 Library
*Ref: https://v8.dev/docs/build*

### Prerequisite: Depot Tools

Clone the  _depot_tools_  repository:
```bash
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
```

Add  _depot_tools_  to the  _end_  of your PATH (you will probably want to put this in your  `~/.profile`, `~/.bashrc`  or  `~/.zshrc`). Assuming you cloned  _depot_tools_  to  `/path/to/depot_tools`:
```bash
export PATH=$PATH:/path/to/depot_tools
```

### Compile V8 as Shared Libraries

Clone the V8 repository to a desired directory (e.g. /path/to/) with `gclient`:
```bash
cd /path/to/
gclient fetch v8
```

Install dependencies:
```bash
cd v8/
gclient sync
./build/install-build-deps.sh
```

Generate build configurations that instruct the compiler to build V8 as shared libraries:
```bash
gn gen out/x64.release --args='is_debug=false target_cpu="x64" v8_target_cpu="x64" is_component_build=true is_clang=false use_custom_libcxx=true v8_use_snapshot=false v8_use_external_startup_data=false'
```

Compile with the generated configurations (this may take a while):
```bash
ninja -C out/x64.release
```
This generates .so files in the `out/x64.release` folder:
```bash
ls out/x64.release/*.so
# out/x64.release/libc++.so
# out/x64.release/libv8_for_testing.so
# out/x64.release/libv8.so
# out/x64.release/libicui18n.so
# out/x64.release/libv8_libbase.so
# out/x64.release/libicuuc.so
# out/x64.release/libv8_libplatform.so
```

## Building Dappley Library

Copy V8 shared library files to _go-dappley_ repository:
```bash
cd /path/to/v8/
cp out/x64.release/*.so $GOPATH/src/github.com/dappley/go-dappley/contract/lib/
# Optional: You may then remove the v8 source code to save disk space:
# rm -r /path/to/v8/
```

Use the following command to build the dappley library for smart contract:
```bash
cd $GOPATH/src/github.com/dappley/go-dappley/contract/v8/
make build
```
This generates a shared library file `libdappleyv8.so` under `go-dappley/contract/lib` folder.

Install the library to system:
```bash
make install
```

## Importing Dappley V8 Libraries in Golang

To use the dappley V8 library in Golang, load the `dappleyv8` library (e.g. in `./lib/libdappleyv8.so`) with  the `cgo` command near top of the go file. Then, also import the "C" wrapper. For example:
```go
package xyz

/*
#cgo LDFLAGS: -L${SRCDIR}/lib -ldappleyv8
*/
import "C"
```
