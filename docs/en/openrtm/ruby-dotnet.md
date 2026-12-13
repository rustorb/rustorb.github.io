# OpenRTM-aist for Ruby and .NET

Components in Ruby or C# run on the C++ OpenRTM-aist through
[librtmc](https://github.com/rustorb/openrtm-aist-c), a C API over it that
hands only handles, strings and CDR bytes across, never a CORBA type. The
CORBA side of a component (the RTObject, ports, connectors, execution
contexts, naming) is the C++ one, on whichever ORB OpenRTM-aist was built
with: omniORB, or rustorb. The language side gives the component logic, and
converts the values of data ports and service ports with rustorb's CDR
support (`Rustorb::Cdr` in Ruby, `Rustorb.Cdr` in .NET, rustorb 0.9.0 or
later) and the types that `rustorb-idl -bruby` / `-bcsharp` generate. The
design is in
[docs/openrtm-ruby-dotnet.md](https://github.com/rustorb/rustorb/blob/main/docs/openrtm-ruby-dotnet.md)
(Japanese).

| | Repository | Language side |
| --- | --- | --- |
| librtmc | [openrtm-aist-c](https://github.com/rustorb/openrtm-aist-c) | C (ABI 0.3); builds against OpenRTM-aist 2.0.2 and 2.1.0 (openrtm.org's packages) or current master |
| Ruby | [openrtm-aist-ruby](https://github.com/rustorb/openrtm-aist-ruby) | Ruby 3.1+, a C extension |
| .NET | [openrtm-aist-dotnet](https://github.com/rustorb/openrtm-aist-dotnet) | .NET 8+, P/Invoke |

## Install

Both need an installed OpenRTM-aist 2.x and librtmc built against it.
Prebuilt librtmc for openrtm.org's OpenRTM-aist 2.1.0 packages (Ubuntu 22.04,
24.04, Windows) is on the [librtmc releases](https://github.com/rustorb/openrtm-aist-c/releases).
Then:

=== "Ruby"

    ```sh
    OPENRTM_DIR=/opt/openrtm gem install openrtm-aist -- --with-rtmc-dir=/opt/rtmc
    ```

    [openrtm-aist on RubyGems](https://rubygems.org/gems/openrtm-aist). The gem
    builds its C extension when it is installed.

=== ".NET"

    ```sh
    dotnet add package OpenRTM.Aist
    ```

    [OpenRTM.Aist on NuGet](https://www.nuget.org/packages/OpenRTM.Aist). The
    package does not include librtmc: it loads the installed one (on the
    library path, or `RTMC_DIR`).

## Build from source

librtmc builds against an installed OpenRTM-aist:

```sh
git clone https://github.com/rustorb/openrtm-aist-c.git
cmake -S openrtm-aist-c -B build-rtmc -DOpenRTM_DIR=<dir of OpenRTMConfig.cmake> \
      -DCMAKE_INSTALL_PREFIX=/opt/rtmc
cmake --build build-rtmc -j && cmake --install build-rtmc
```

Then the Ruby or .NET side, from its repository:

=== "Ruby"

    ```sh
    gem install rustorb
    pip install -r tools/rustorb-idl.txt
    RTMC_DIR=/opt/rtmc OPENRTM_DIR=/opt/openrtm rake    # the extension, then the tests
    ```

=== ".NET"

    ```sh
    pip install -r tools/rustorb-idl.txt
    export RTMC_DIR=/opt/rtmc OPENRTM_DIR=/opt/openrtm
    dotnet build OpenRTM.Aist.sln
    dotnet test tests/OpenRTM.Aist.Tests
    ```

## A component

=== "Ruby"

    ```ruby
    require "openrtm"

    class ConsoleOut < OpenRTM::DataFlowComponentBase
      SPEC = { "implementation_id" => "ConsoleOut", "type_name" => "ConsoleOut",
               "category" => "example", "max_instance" => "1" }.freeze

      def on_initialize
        @in = add_in_port("in", RTC::TimedLong)
        RTC::RTC_OK
      end

      def on_execute(_ec_id)
        puts @in.read.data while @in.new?
        RTC::RTC_OK
      end
    end

    manager = OpenRTM::Manager.init(ARGV)
    manager.module_init do |m|
      m.register_factory(ConsoleOut::SPEC, ConsoleOut)
      m.create_component("ConsoleOut")
    end
    manager.activate
    manager.run
    ```

=== "C#"

    ```csharp
    using System;
    using System.Collections.Generic;
    using OpenRTM;

    var manager = Manager.Init(args);
    manager.ModuleInit(m =>
    {
        m.RegisterFactory<ConsoleOut>(ConsoleOut.Spec);
        m.CreateComponent("ConsoleOut");
    });
    manager.Activate();
    manager.Run();

    public sealed class ConsoleOut : DataFlowComponentBase
    {
        public static readonly Dictionary<string, string> Spec = new()
        {
            ["implementation_id"] = "ConsoleOut", ["type_name"] = "ConsoleOut",
            ["category"] = "example", ["max_instance"] = "1",
        };

        private InPort<RTC.TimedLong> input = null!;

        public override ReturnCode OnInitialize()
        {
            input = AddInPort<RTC.TimedLong>("in");
            return ReturnCode.RtcOk;
        }

        public override ReturnCode OnExecute(int ecId)
        {
            while (input.IsNew && input.TryRead(out RTC.TimedLong v))
            {
                Console.WriteLine(v.data);
            }
            return ReturnCode.RtcOk;
        }
    }
    ```

Both have the lifecycle callbacks, configuration parameters, data ports of
any IDL type (push and pull, the C++ connectors and buffers) and service
ports (provided and required interfaces). Operations that pass object
references are not supported yet. Each repository's README lists the API.
