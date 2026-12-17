# OpenRTM-aist-Java on rustorb

OpenRTM-aist-Java is built with JDK 8, `idlj` and the JDK's ORB by default.
rustorb's fork adds a build on rustorb's Java mapping (JDK 22 or later, through
the FFM API), the way the existing build for JacORB is added: sources in
`jp.go.aist.ForRustOrb`, and an Ant target.

## Build

You need `rustorb-<version>.jar` and the native library
`rustorb-native-<version>-<platform>` from the
[release](https://github.com/rustorb/rustorb/releases/latest), `rustorb-idl`,
JDK 22+ and Ant.

```sh
pip install rustorb-idl
git clone -b claude/project-thread-gcvvku https://github.com/rustorb/OpenRTM-aist-Java.git
cd OpenRTM-aist-Java/jp.go.aist.rtm.RTC
ant buildAllRustOrb -Drustorb.jar=/path/to/rustorb-0.10.0.jar
```

The IDL files are compiled with `rustorb-idl -bjava -Wbidlj_names`, which
names the classes as `idlj` does. Run components with
`--enable-native-access=ALL-UNNAMED -Drustorb.ffi.library=<path to librustorb_ffi>`.

## What works

The SimpleIO and SimpleService examples, with each other and with components
on the JDK's ORB, in both byte orders.
