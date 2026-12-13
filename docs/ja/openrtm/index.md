# OpenRTM-aist

[OpenRTM-aist](https://openrtm.org/) は産総研のロボットミドルウェアで、CORBA の上に作られています。C++ 版・Python 版・Java 版は、標準ではそれぞれ omniORB、omniORBpy、JDK の ORB で動きます。rustorb は、OpenRTM-aist がすでに対応している ORB と並ぶ**選択肢のひとつ**になれます。標準の構成はそのままで、どの ORB を使うコンポーネントどうしでも GIOP でつながります。

さらに rustorb は、OpenRTM-aist を **Ruby と .NET** でも使えるようにします。C++ 版 OpenRTM-aist の上に、ORB に依存しない薄い C API [librtmc](https://github.com/rustorb/openrtm-aist-c) を重ねる形です。

| 言語 | 方法 | 状況 |
| --- | --- | --- |
| [C++](cpp.md) | OpenRTM-aist を `-DCORBA=rustorb` でビルド（rustorb の従来型 C++ マッピング） | ビルドと動作を確認（フォーク） |
| [Python](python.md) | OpenRTM-aist-Python を rustorb の Python マッピングと omniORBpy 互換モジュールで動かし、スタブは `rustorb-idl` で作る | 動作を確認（OpenRTM-aist-Python は変更なし） |
| [Java](java.md) | OpenRTM-aist-Java を rustorb の Java マッピング（JDK 22 以降）で動かす | ビルドと動作を確認（フォーク） |
| [Ruby と .NET](ruby-dotnet.md) | Ruby や C# のコンポーネントを librtmc 経由で、omniORB 版または rustorb 版の C++ OpenRTM-aist の上で動かす | 動作を確認。gem `openrtm-aist`、NuGet `OpenRTM.Aist` 0.1.0 |

OpenRTM-aist 本体への変更は、今のところ rustorb のフォークにあり、本家にはまだ提案していません。ここに書いたことは、プロセスをまたいで確かめています。C++・Python・Ruby・.NET のコンポーネントが互いのデータポートとサービスポートをつなぎ、rtshell で操作できることを、omniORB 版と rustorb 版の OpenRTM-aist の両方で確認しました（[相互接続テスト](https://github.com/rustorb/openrtm-aist-c/tree/main/interop)）。
