# OpenRTM-aist (C++) on rustorb

OpenRTM-aist's CMake build already lets you choose the ORB
(`-DCORBA=omniORB|TAO|...`). rustorb's fork adds `-DCORBA=rustorb`. OpenRTM-aist
uses the classic OMG IDL to C++ mapping (`_var` and `_ptr` types), which
rustorb provides from 0.9.0 as a layer over its C ABI
(`#include <rustorb/classic/CORBA.h>`, IDL compiled with `rustorb-idl -bcxx`).
The design is in
[docs/openrtm-cpp.md](https://github.com/rustorb/rustorb/blob/main/docs/openrtm-cpp.md)
(Japanese).

## Build

You need rustorb's C++ package (`rustorb-native-<version>-<platform>` from the
[release](https://github.com/rustorb/rustorb/releases/latest), or a build from
source installed with `cmake --install`), `rustorb-idl`, CMake and a C++17
compiler.

```sh
pip install rustorb-idl
git clone -b claude/project-thread-y1kz0m https://github.com/rustorb/OpenRTM-aist.git
cmake -S OpenRTM-aist -B build -DCORBA=rustorb -DORB_ROOT=/opt/rustorb \
      -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/opt/openrtm
cmake --build build -j
cmake --install build
```

`ORB_ROOT` is rustorb's install prefix. This builds the library, `rtcd2`,
`openrtmNames` and the examples. Components are written as with any other
ORB; `find_package(OpenRTM)` from the install gives them the rustorb flags.

## What works

The examples (ConsoleIn / ConsoleOut, SeqIn / SeqOut, MyServiceProvider /
MyServiceConsumer) across processes, with each other and with components on
omniORB; the master and slave managers over `corbaloc`; data ports over
`corba_cdr` and `shared_memory`, push and pull. Name servers: `openrtmNames`,
omniNames or `rustorb-names`.
