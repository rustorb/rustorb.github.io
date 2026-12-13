# Features and status

This page sums up what rustorb brings to OpenRTM-aist, how it is built, what
has been checked and what is still missing (as of rustorb 0.9.0,
December 2026).

## How it fits together

```mermaid
flowchart TB
  subgraph orbs["ORB options (one per process)"]
    direction LR
    omni["omniORB / omniORBpy / JDK ORB<br/>(defaults, unchanged)"]
    rorb["rustorb<br/>(one more option)"]
  end
  cpp["OpenRTM-aist (C++)"] --> orbs
  py["OpenRTM-aist-Python"] --> orbs
  java["OpenRTM-aist-Java"] --> orbs
  rtmc["librtmc<br/>(C API, no CORBA types)"] --> cpp
  rb["Ruby components"] --> rtmc
  cs[".NET (C#) components"] --> rtmc
```

- **C++, Python, Java**: rustorb is chosen at build time, next to the ORBs
  OpenRTM-aist already supports. The default builds do not change.
  Components on different ORBs talk over GIOP as usual.
- **Ruby, .NET**: new languages. Their components run inside the C++
  OpenRTM-aist through librtmc, so they get the C++ implementation's
  behavior (connectors, buffers, execution contexts, the manager), on
  whichever ORB the C++ OpenRTM-aist was built with: omniORB or rustorb.
  rustorb is used only to convert values to and from CDR.

## What each language has

| | C++ | Python | Java | Ruby | .NET |
| --- | --- | --- | --- | --- | --- |
| How | `-DCORBA=rustorb` | unchanged, on rustorb's omniORBpy-compatible modules | `ant buildAllRustOrb` (JDK 22+) | librtmc | librtmc |
| ORB under the component | rustorb | rustorb | rustorb | omniORB or rustorb (C++ side) | omniORB or rustorb (C++ side) |
| Lifecycle, execution contexts, manager | ✓ | ✓ | ✓ | ✓ | ✓ |
| Configuration parameters | ✓ | ✓ | ✓ | ✓ | ✓ |
| Data ports, push / pull, `corba_cdr` | ✓ | ✓ | ✓ | ✓ | ✓ |
| Data ports, `shared_memory` | ✓ | — | — | ✓ | ✓ |
| Service ports (provided / required) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Service operations with object references | ✓ | ✓ | ✓ | not yet | not yet |
| Master / slave managers, `corbaloc` | ✓ | ✓ | — | ✓ | ✓ |
| rtshell (`rtls`, `rtcon`, `rtconf`, `rtact`, ...) | ✓ | ✓ (runs on rustorb) | — | ✓ | ✓ |

✓: checked; —: not checked yet.

### Ruby and .NET

- Any IDL type in data ports and service ports: the types come from
  `rustorb-idl -bruby` / `-bcsharp`, the data types of `BasicDataType.idl`,
  `ExtendedDataTypes.idl` and `InterfaceDataTypes.idl` are included.
- Service ports go through DSI (provided) and DII (required) in librtmc, so a
  new interface needs no C++ code: only the IDL compiled for Ruby or C#.
  User exceptions, system exceptions and oneway operations work.
- Ruby: OpenRTM calls arrive on its own threads and are handed to Ruby
  dispatcher threads. An execution context asked for 1 kHz runs
  `on_execute` about 909 times a second in Ruby, as fast as the same
  component in C on librtmc on that machine.
- .NET: `LibraryImport` and function pointers, no reflection-based
  marshaling.

## What has been checked

- **Across processes and languages**
  ([interop harness](https://github.com/rustorb/openrtm-aist-c/tree/main/interop),
  run in CI): Ruby and .NET components with C++ and Python ones, both
  directions, in three scenarios (SimpleIO with `TimedLong`, SeqIO with
  sequences, SimpleService with service calls), plus rtshell. 40 of 40
  checks pass with OpenRTM-aist on omniORB, and 40 of 40 with OpenRTM-aist
  on rustorb.
- **C++ on rustorb**: OpenRTM-aist's examples across processes, against
  components on omniORB; master and slave managers; little and big endian.
- **Java on rustorb**: SimpleIO and SimpleService, against components on the
  JDK's ORB, in both byte orders.
- **librtmc** against OpenRTM-aist 2.0.2 and 2.1.0 (openrtm.org's packages)
  and current master, on omniORB 4.2 (Ubuntu 22.04), omniORB 4.3 (Ubuntu
  24.04) and rustorb. Tests run on Ubuntu 22.04 and 24.04; on Windows
  (Visual Studio 2022, the 2.1.0 installer) it builds.
- **Ruby** 3.1 and 3.3, **.NET** 8, on Linux.

## How much it changes OpenRTM-aist

| | Where | Size |
| --- | --- | --- |
| C++ | fork [rustorb/OpenRTM-aist](https://github.com/rustorb/OpenRTM-aist) | 15 files, +262 / −16 lines: the `rustorb` choice in CMake, `ORB_IS_RUSTORB` branches next to the existing ORB-specific code (CDR stream, IOR utilities, manager), a CMake package config |
| Python | none needed; build option of [RTM-Python-build-idl](https://github.com/OpenRTM/RTM-Python-build-idl) | optional: an environment variable for the IDL compiler (+6 lines) and a README section |
| Java | fork [rustorb/OpenRTM-aist-Java](https://github.com/rustorb/OpenRTM-aist-Java) | 10 files, +601 / −36 lines: `jp.go.aist.ForRustOrb` (like `ForJacOrb`), an Ant target, and reading IOR profiles in their own byte order |
| Ruby, .NET | new repositories; no change to OpenRTM-aist | librtmc about 3200 lines of C++, Ruby binding about 2600 lines, .NET binding about 2400 lines |

None of these changes has been proposed to OpenRTM-aist upstream yet.

## Not yet / known limits

- Ruby and .NET: service operations that pass object references.
- The Ruby gem (`openrtm-aist`) and the NuGet package (`OpenRTM.Aist`) do
  not include librtmc or OpenRTM-aist: install them first. Prebuilt librtmc
  archives for openrtm.org's packages (Ubuntu, Windows) come with librtmc's
  releases.
- OpenRTM-aist 2.0.2 and 2.1.0 themselves: big endian push connectors and
  pull over `shared_memory` do not work, and the manager needs its CORBA
  servant. Current master works; librtmc's tests leave these out on the
  releases.
- Windows: librtmc builds; Ruby and .NET on Windows are not tested.
