# Interface Repository

An **Interface Repository** (IFR) answers questions about IDL at run time:
what the struct `IDL:RTC/TimedLong:1.0` holds, which operations an
interface has and what their parameters are. A tool that reads it can show
the types of a running system, call operations through the
[DII](dii-dsi.md) without generated code, or write the IDL back and
generate stubs from it.

rustorb's repository, `rustorb-ifr`, is **read-only**: it serves the
definitions of the IDL files you give it, through the standard IFR
interfaces (CORBA 3.4 Part 1, chapter 14), to clients of any ORB. The idea
is one repository per host, next to the programs that use that IDL, and
tools that read the repositories of several hosts.

```
host A:  rustorb-ifr ← A.ifr.json
host B:  rustorb-ifr ← B.ifr.json
            ▲
            │ lookup_id, describe, ...
            │
central tool:  DII calls, or rustorb-ifr2idl → IDL → stubs
```

## Run a repository on each host

`rustorb-idl -bifr` writes the definitions of an IDL file, and of the files
it includes, as a data file; `rustorb-ifr` serves the data files:

```sh
cargo install rustorb-ifr                  # or the rustorb-ifr archive of the release
rustorb-idl -bifr -C ifr MyService.idl     # writes ifr/MyService.ifr.json
rustorb-ifr -load-dir ifr                  # listens on port 12809
```

| Option | Meaning |
| --- | --- |
| `-start [PORT]` | the port (default **12809**) |
| `-load FILE` | a data file (repeatable) |
| `-load-dir DIR` | every `*.ifr.json` in `DIR` (repeatable) |
| `-ignoreport` | listen only on the `-ORBendPoint` addresses |

The repository is `corbaloc::host:12809/InterfaceRepository`. The data files
are all its state: to change the definitions, change the files and start
it again. If two files define the same repository ID differently, it does
not start. Operations that would change the repository raise
`NO_IMPLEMENT`. Without a Rust toolchain, take the prebuilt binary from the
[GitHub release](https://github.com/rustorb/rustorb/releases/latest)
(`rustorb-ifr-<version>-<platform>`, also in `bin/` of `rustorb-native`).

## Read it

The IFR stubs are where the standard mappings put them; in Python, in
`CORBA`:

```python title="read_ifr.py"
import sys
from rustorb import CORBA

orb = CORBA.ORB_init(sys.argv)
repo = orb.string_to_object(
    "corbaloc::localhost:12809/InterfaceRepository")._narrow(CORBA.Repository)

# A struct, by repository ID: its members.
tc = repo.lookup_id("IDL:RTC/TimedLong:1.0")._narrow(CORBA.IDLType)._get_type()
for i in range(tc.member_count()):
    print(tc.member_name(i), tc.member_type(i).kind())

# An interface: its operations and their parameters.
itf = repo.lookup_id("IDL:SimpleService/MyService:1.0")._narrow(CORBA.InterfaceDef)
for op in itf.describe_interface().operations:
    print(op.name, [(p.name, p.mode) for p in op.parameters])
```

`contents`, `lookup` (by scoped name), `lookup_name`, `describe` and the
TypeCodes of every definition work the same way, from omniORB, omniORBpy
and JacORB clients too.

## An object's own interface

A server whose ORB has the initial reference `InterfaceRepository` answers
`_get_interface()` with the object's `InterfaceDef`:

```sh
python server.py -ORBInitRef InterfaceRepository=corbaloc::localhost:12809/InterfaceRepository
```

```python
itf = obj._get_interface()          # a CORBA.InterfaceDef
```

Without the reference, or when the repository has no entry for the object,
the call raises `INTF_REPOS`. omniORB and JacORB servers answer the same
way with `rustorb-ifr` as their repository.

## Call through the DII

`ORB.create_operation_list` turns an `OperationDef` into the argument list
of a [DII](dii-dsi.md) request, so a client can call an operation it has
only a reference and the repository for:

```python
op = itf.lookup("echo")._narrow(CORBA.OperationDef)
args = orb.create_operation_list(op)                 # in / out / inout, with TypeCodes
args.item(0).argument = CORBA.Any(args.item(0).argument.typecode(), "hello")
req = obj._create_request(None, "echo", args, None)
req.set_return_type(op._get_result())
req.invoke()
print(req.return_value().value())                    # hello
```

## Write the IDL back: rustorb-ifr2idl

`rustorb-ifr2idl`, in the `rustorb-idl` package, reads one or more
repositories (or data files) and writes IDL, from which `rustorb-idl` makes
stubs as usual:

```sh
pip install "rustorb-idl[ifr]"
rustorb-ifr2idl -o idl corbaloc::hostA:12809/InterfaceRepository \
                       corbaloc::hostB:12809/InterfaceRepository
rustorb-idl -bpython -C gen -I idl idl/*.idl
```

`-o DIR` writes a file per top-level module, `--single FILE` one file;
`--id` and `--module` keep only some definitions and what they need, and
`-b BACKEND` passes the IDL straight to `rustorb-idl`. If the hosts define
the same repository ID differently, it reports where and writes nothing.
Comments, the `#include` layout, annotations and constant expressions are
not in a repository and do not come back. Details:
[docs/ifr2idl.md](https://github.com/rustorb/rustorb-idl/blob/main/docs/ifr2idl.md).

## OpenRTM-aist ports

The ports of an RTC already name their types by repository ID: a data
port's `dataport.data_type` (`IDL:RTC/TimedLong:1.0`), and the IOR of a
service port's interface. A tool passes them to the robot's repository's
`lookup_id`, so the RTC's ORB does not need to know about the repository.
[examples/ifr](https://github.com/rustorb/rustorb/tree/main/examples/ifr)
has two robots, each with its own `rustorb-ifr`, and a central tool that
has none of their IDL: it prints their port types, calls a service port
through the DII and merges their IDL.

## In other languages

| | Rust | C++ | Java |
| --- | --- | --- | --- |
| IFR stubs | `rustorb_ifr::client` | generate `$(rustorb-idl --idl-dir)/InterfaceRepository.idl` | `org.omg.CORBA` |
| An object's interface | `obj.get_interface()`, `rustorb_ifr::client::interface_of(&obj)` | `obj->_get_interface()` | `obj._get_interface_def()` |
| Argument list | `rustorb_ifr::client::create_operation_list(&orb, &op)` | `orb->create_operation_list(op)` | `orb.create_operation_list(op)` |
| Serve a repository in your program | `InterfaceRepository::start(&orb, model)` | | |

.NET has the stubs in the namespace `Corba` (`obj._get_interface()`,
`orb.create_operation_list(op)`), Ruby in `CORBA`. C has no IFR stubs.

More: [interface-repository.md](https://github.com/rustorb/rustorb/blob/main/docs/interface-repository.md).
