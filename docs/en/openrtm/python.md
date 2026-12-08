# OpenRTM-aist-Python on rustorb

OpenRTM-aist-Python imports `omniORB` and `CORBA` and uses stubs generated with
`omniidl -bpython`. rustorb's Python mapping follows the standard IDL to Python
mapping with omniORBpy's module layout, and the package
`rustorb-omniorb-compat` provides the `omniORB` modules on top of rustorb. So
OpenRTM-aist-Python runs unchanged; only its stubs come from `rustorb-idl`,
which takes omniidl's options.

## Install

```sh
pip install "rustorb>=0.9.0" "rustorb-omniorb-compat>=0.9.0" rustorb-idl
```

OpenRTM-aist-Python's build makes its stubs with the `build_idl` command of
[RTM-Python-build-idl](https://github.com/OpenRTM/RTM-Python-build-idl), whose
`omniidl` option names the IDL compiler. Point it at `rustorb-idl` with a
configuration file, and build in the current environment (where `rustorb-idl`
is installed):

```sh
pip install setuptools wheel setuptools_scm \
    "RTM-Python-build-idl@git+https://github.com/OpenRTM/RTM-Python-build-idl"
printf '[build_idl]\nomniidl = rustorb-idl\n' > rustorb-idl.cfg
git clone https://github.com/OpenRTM/OpenRTM-aist-Python.git
DIST_EXTRA_CONFIG=$PWD/rustorb-idl.cfg pip install --no-build-isolation ./OpenRTM-aist-Python
```

Your own IDL is compiled the same way: `rustorb-idl -bpython -C <dir> -I<includes> Foo.idl`.

## What works

The examples (ConsoleIn / ConsoleOut, SeqIn / SeqOut, MyServiceProvider /
MyServiceConsumer) and rtshell (`rtls`, `rtcat`, `rtconf`, `rtcon`, `rtact`,
`rtdeact`, `rtexit`, ...), with each other and with C++, Ruby and .NET
components. rustorb 0.9.0 or later is needed for OpenRTM-aist-Python's
current master (`LOCATION_FORWARD` in the manager).
