# OpenRTM-aist の Ruby 版と .NET 版

Ruby や C# のコンポーネントは、[librtmc](https://github.com/rustorb/openrtm-aist-c) を通して C++ 版 OpenRTM-aist の上で動きます。librtmc は C++ 版の上の C API で、渡すのはハンドル、文字列、CDR のバイト列だけです。CORBA の型は渡しません。コンポーネントの CORBA 側（RTObject、ポート、コネクタ、実行コンテキスト、ネーミング）は C++ 版のもので、OpenRTM-aist をビルドした ORB（omniORB または rustorb）の上で動きます。言語の側はコンポーネントのロジックを受け持ちます。データポートとサービスポートの値は、rustorb の CDR 機能（Ruby は `Rustorb::Cdr`、.NET は `Rustorb.Cdr`。rustorb 0.9.0 以降）と、`rustorb-idl -bruby` / `-bcsharp` が生成する型で変換します。設計は [docs/openrtm-ruby-dotnet.md](https://github.com/rustorb/rustorb/blob/main/docs/openrtm-ruby-dotnet.md) にあります。

| | リポジトリ | 言語の側 |
| --- | --- | --- |
| librtmc | [openrtm-aist-c](https://github.com/rustorb/openrtm-aist-c) | C（ABI 0.3）。OpenRTM-aist 2.0.2 と 2.1.0（openrtm.org のパッケージ）、現在の master に対してビルドできます |
| Ruby | [openrtm-aist-ruby](https://github.com/rustorb/openrtm-aist-ruby) | Ruby 3.1 以降、C 拡張 |
| .NET | [openrtm-aist-dotnet](https://github.com/rustorb/openrtm-aist-dotnet) | .NET 8 以降、P/Invoke |

## インストール

どちらも、インストール済みの OpenRTM-aist 2.x と、それに対してビルドした librtmc が必要です。openrtm.org の OpenRTM-aist 2.1.0 パッケージ（Ubuntu 22.04、24.04、Windows）向けにビルドした librtmc は、[librtmc のリリース](https://github.com/rustorb/openrtm-aist-c/releases)にあります。そのうえで：

=== "Ruby"

    ```sh
    OPENRTM_DIR=/opt/openrtm gem install openrtm-aist -- --with-rtmc-dir=/opt/rtmc
    ```

    [RubyGems の openrtm-aist](https://rubygems.org/gems/openrtm-aist)。C 拡張はインストール時にビルドされます。

=== ".NET"

    ```sh
    dotnet add package OpenRTM.Aist
    ```

    [NuGet の OpenRTM.Aist](https://www.nuget.org/packages/OpenRTM.Aist)。パッケージに librtmc は含まれず、インストール済みのもの（ライブラリパス上、または `RTMC_DIR`）を読み込みます。

## ソースからビルド

librtmc は、インストール済みの OpenRTM-aist に対してビルドします。

```sh
git clone https://github.com/rustorb/openrtm-aist-c.git
cmake -S openrtm-aist-c -B build-rtmc -DOpenRTM_DIR=<dir of OpenRTMConfig.cmake> \
      -DCMAKE_INSTALL_PREFIX=/opt/rtmc
cmake --build build-rtmc -j && cmake --install build-rtmc
```

次に、Ruby 側または .NET 側を、それぞれのリポジトリでビルドします。

=== "Ruby"

    ```sh
    gem install rustorb
    pip install -r tools/rustorb-idl.txt
    RTMC_DIR=/opt/rtmc OPENRTM_DIR=/opt/openrtm rake    # 拡張をビルドしてからテスト
    ```

=== ".NET"

    ```sh
    pip install -r tools/rustorb-idl.txt
    export RTMC_DIR=/opt/rtmc OPENRTM_DIR=/opt/openrtm
    dotnet build OpenRTM.Aist.sln
    dotnet test tests/OpenRTM.Aist.Tests
    ```

## コンポーネントの例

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

どちらも、ライフサイクルのコールバック、コンフィギュレーションパラメータ、任意の IDL 型のデータポート（push と pull、C++ 版のコネクタとバッファ）、サービスポート（提供インタフェースと要求インタフェース）を持ちます。オブジェクト参照を渡すオペレーションには、まだ対応していません。API の一覧は各リポジトリの README にあります。
