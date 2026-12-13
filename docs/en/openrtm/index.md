# OpenRTM-aist

[OpenRTM-aist](https://openrtm.org/) is the robot middleware from AIST, built
on CORBA. Its C++, Python and Java versions run on omniORB, omniORBpy and the
JDK's ORB by default. rustorb can be **one more ORB option** for each of them,
next to the ones OpenRTM-aist already supports: the defaults stay as they are,
and the components talk to each other over GIOP whichever ORB each one uses.

rustorb also brings OpenRTM-aist to **Ruby and .NET**, through
[librtmc](https://github.com/rustorb/openrtm-aist-c), a thin C API over the
C++ OpenRTM-aist that does not depend on the ORB.

| Language | How | Status |
| --- | --- | --- |
| [C++](cpp.md) | OpenRTM-aist built with `-DCORBA=rustorb` (rustorb's classic C++ mapping) | builds and runs (fork) |
| [Python](python.md) | OpenRTM-aist-Python on rustorb's Python mapping and its omniORBpy-compatible modules, stubs from `rustorb-idl` | runs (OpenRTM-aist-Python unchanged) |
| [Java](java.md) | OpenRTM-aist-Java on rustorb's Java mapping (JDK 22+) | builds and runs (fork) |
| [Ruby and .NET](ruby-dotnet.md) | components in Ruby or C# on librtmc, over the C++ OpenRTM-aist on omniORB or rustorb | works; gem `openrtm-aist`, NuGet `OpenRTM.Aist` 0.1.0 |

The changes to OpenRTM-aist itself are kept on rustorb's forks for now and
have not been proposed upstream. Everything below is checked across
processes: C++, Python, Ruby and .NET components connect their data ports
and service ports to each other, and rtshell manages them, with OpenRTM-aist
on omniORB and on rustorb
([interop harness](https://github.com/rustorb/openrtm-aist-c/tree/main/interop)).
