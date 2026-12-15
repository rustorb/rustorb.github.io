<p class="rustorb-hero" markdown>
![rustorb](../assets/images/rustorb-wordmark-light.svg#only-light){ width="480" }
![rustorb](../assets/images/rustorb-wordmark-dark.svg#only-dark){ width="480" }
</p>

# rustorb { .rustorb-sr-only }

**A CORBA ORB with its core written in Rust, and bindings for Rust, Python,
C++, Java, C#, C and Ruby.**

rustorb speaks GIOP 1.0 to 1.2 over IIOP, SSLIOP and omniORB's Unix domain
sockets, and is tested against
omniORB, omniORBpy and JacORB in every combination of client, server and
naming service. It is built to fit into existing CORBA systems: the Python
binding generates the same API as `omniidl -bpython`,
and a compatibility package runs omniORBpy applications such as
OpenRTM-aist-Python unchanged.

<div class="grid cards" markdown>

-   :material-rocket-launch: **[Quick start](quickstart.md)**

    A server and a client in Python, in five minutes, with `pip` or with
    Docker.

-   :material-download: **[Install](install/index.md)**

    The packages for Rust, Python, C++, Java, .NET, C and Ruby, the IDL compiler and the
    naming service.

-   :material-school: **[Tutorial](tutorial/index.md)**

    One IDL interface, a server and a client in each language, found
    through the naming service, all talking to each other.

-   :material-compass-outline: **[Guides](guides/index.md)**

    The POA, Any and valuetypes, DII / DSI, callback AMI, TLS and Unix
    sockets, timeouts, and moving from omniORBpy.

-   :material-book-open-variant: **[Reference](reference/orb-options.md)**

    ORB options, the naming service, and the design documents.

-   :material-access-point-network: **[DDS](dds/index.md)**

    rustorb-dds, a DDS implementation from the same project: RTPS,
    XTypes and DDS Security, tested with Cyclone DDS, Fast DDS, OpenDDS and
    ROS 2.

</div>

## What is in it

- **Protocol**: CDR, GIOP 1.0–1.2 with fragments, IORs, `corbaloc:` and
  `corbaname:`, code set negotiation, SSLIOP (TLS with rustls), omniORB's
  `giop:unix` endpoints (Unix domain sockets, Linux and macOS)
- **Server side**: the POA with the standard policies, servant managers,
  default servants, adapter activators, the three thread models and the
  `POAManagerFactory`
- **Types**: Any, TypeCode, DynAny, `fixed`, `long double`, valuetypes
  (custom, truncatable, boxed, `supports`), abstract interfaces
- **Naming Service**: CosNaming client and server, and the `rustorb-names`
  daemon (interoperable with omniNames, with persistence)
- **Asynchronous calls**: callback AMI (`sendc_` and reply handlers) for
  Python, C++, Java, C#, C and Ruby with `rustorb-idl -Wbami`, an optional async API for
  Rust
- **Interface Repository**: the read-only `rustorb-ifr` daemon, `_get_interface`
  and `create_operation_list`, and `rustorb-ifr2idl` to write IDL back
- **More**: DII / DSI and Portable Interceptors (every language), policies, call timeouts
  and `SyncScope` for oneway calls, omniORBpy's `omniORB.URI`

## Languages

| Language | Mapping | Package | IDL compiler |
| --- | --- | --- | --- |
| Rust | rustorb's own ([mapping](https://github.com/rustorb/rustorb/blob/main/docs/rust-mapping.md)) | `rustorb-core`, `rustorb-naming` on crates.io | `rustorb-codegen` in `build.rs` |
| Python 3.9+ | the standard IDL to Python mapping, omniORBpy layout | `pip install rustorb` | `rustorb-idl -bpython` |
| C++17 | IDL to C++11 | `rustorb-native` from the GitHub release | `rustorb-idl -bc++11` |
| Java 22+ | IDL to Java (`org.omg.*`), through the FFM API | `rustorb-<version>.jar` from the GitHub release | `rustorb-idl -bjava` |
| C# (.NET 8+) | IDL4 to C# | NuGet `Rustorb` | `rustorb-idl -bcsharp` |
| C99 | the OMG C mapping | `rustorb-c` from the GitHub release | `rustorb-idl -bc` |
| Ruby 3.0+ | the OMG Ruby mapping (RCLM 1.2) | `gem install rustorb` | `rustorb-idl -bruby` |

The current version is **0.10.0** ([release notes](https://github.com/rustorb/rustorb/releases/tag/v0.10.0),
[changelog](https://github.com/rustorb/rustorb/blob/main/CHANGELOG.md)).
Before 1.0, a new minor version may change the API.

## License

rustorb is licensed under either of the Apache License, Version 2.0 or the
MIT license, at your option. The IDL compiler (`rustorb-idl` and the
`rustorb-codegen` crate) is GPL-3.0-or-later, because it builds on
[idl_parser](https://github.com/sugarsweetrobotics/idl_parser); the code it
generates is not covered by that license.
