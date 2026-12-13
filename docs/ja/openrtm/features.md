# 機能と状況

このページでは、rustorb が OpenRTM-aist に加えるもの、その作り、確かめたこと、まだ足りないことをまとめます（rustorb 0.9.0、2026 年 12 月時点）。

## 全体の形

```mermaid
flowchart TB
  subgraph orbs["ORB の選択肢（プロセスごとに 1 つ）"]
    direction LR
    omni["omniORB / omniORBpy / JDK の ORB<br/>（標準、変更なし）"]
    rorb["rustorb<br/>（選択肢のひとつ）"]
  end
  cpp["OpenRTM-aist（C++）"] --> orbs
  py["OpenRTM-aist-Python"] --> orbs
  java["OpenRTM-aist-Java"] --> orbs
  rtmc["librtmc<br/>（C API、CORBA の型なし）"] --> cpp
  rb["Ruby のコンポーネント"] --> rtmc
  cs[".NET（C#）のコンポーネント"] --> rtmc
```

- **C++・Python・Java**：rustorb はビルド時に選びます。OpenRTM-aist がすでに対応している ORB と並ぶ選択肢です。標準のビルドは変わりません。違う ORB のコンポーネントどうしも、いつもどおり GIOP でつながります。
- **Ruby・.NET**：新しく使えるようになる言語です。コンポーネントは librtmc を通して C++ 版 OpenRTM-aist の中で動きます。そのため、コネクタ、バッファ、実行コンテキスト、マネージャなどは C++ 版の動きそのままです。ORB は、C++ 版をビルドした ORB（omniORB または rustorb）です。rustorb は値と CDR の変換にだけ使います。

## 言語ごとの機能

| | C++ | Python | Java | Ruby | .NET |
| --- | --- | --- | --- | --- | --- |
| 方法 | `-DCORBA=rustorb` | 変更なし。rustorb の omniORBpy 互換モジュールで動かす | `ant buildAllRustOrb`（JDK 22 以降） | librtmc | librtmc |
| コンポーネントの下の ORB | rustorb | rustorb | rustorb | omniORB または rustorb（C++ 側） | omniORB または rustorb（C++ 側） |
| ライフサイクル、実行コンテキスト、マネージャ | ✓ | ✓ | ✓ | ✓ | ✓ |
| コンフィギュレーションパラメータ | ✓ | ✓ | ✓ | ✓ | ✓ |
| データポート（push / pull、`corba_cdr`） | ✓ | ✓ | ✓ | ✓ | ✓ |
| データポート（`shared_memory`） | ✓ | — | — | ✓ | ✓ |
| サービスポート（提供 / 要求） | ✓ | ✓ | ✓ | ✓ | ✓ |
| オブジェクト参照を渡すサービスのオペレーション | ✓ | ✓ | ✓ | 未対応 | 未対応 |
| マスター / スレーブマネージャ、`corbaloc` | ✓ | ✓ | — | ✓ | ✓ |
| rtshell（`rtls`、`rtcon`、`rtconf`、`rtact` など） | ✓ | ✓（rustorb の上で動作） | — | ✓ | ✓ |

✓：確認済み。—：まだ確認していません。

### Ruby と .NET

- データポートとサービスポートで任意の IDL 型が使えます。型は `rustorb-idl -bruby` / `-bcsharp` で生成します。`BasicDataType.idl`、`ExtendedDataTypes.idl`、`InterfaceDataTypes.idl` のデータ型は同梱しています。
- サービスポートは librtmc の中で DSI（提供側）と DII（要求側）を使います。そのため、新しいインタフェースに C++ のコードは要りません。Ruby または C# 向けに IDL をコンパイルするだけです。ユーザー例外、システム例外、oneway のオペレーションも動きます。
- Ruby：OpenRTM からの呼び出しは OpenRTM 自身のスレッドで届き、Ruby のディスパッチャスレッドに渡します。1 kHz を指定した実行コンテキストで、Ruby の `on_execute` は毎秒およそ 909 回呼ばれました。同じマシンで、librtmc の上の C のコンポーネントと同じ速さです。
- .NET：`LibraryImport` と関数ポインタを使い、リフレクションによるマーシャリングはしません。

## 確かめたこと

- **プロセスと言語をまたいだ接続**（[相互接続テスト](https://github.com/rustorb/openrtm-aist-c/tree/main/interop)、CI で実行）：Ruby と .NET のコンポーネントを C++・Python のコンポーネントと双方向につなぎ、3 つのシナリオ（`TimedLong` の SimpleIO、シーケンスの SeqIO、サービス呼び出しの SimpleService）と rtshell の操作を確かめます。omniORB 版の OpenRTM-aist で 40 項目中 40 項目、rustorb 版でも 40 項目中 40 項目が通ります。
- **C++ を rustorb で**：OpenRTM-aist のサンプルがプロセスをまたいで、omniORB 版のコンポーネントともつながること。マスター・スレーブマネージャ。リトルエンディアンとビッグエンディアン。
- **Java を rustorb で**：SimpleIO と SimpleService が、JDK の ORB のコンポーネントと両方のバイトオーダーでつながること。
- **librtmc**：OpenRTM-aist 2.0.2、2.1.0（openrtm.org のパッケージ）、現在の master に対して、omniORB 4.2（Ubuntu 22.04）、omniORB 4.3（Ubuntu 24.04）、rustorb の上で。テストは Ubuntu 22.04 と 24.04 で実行し、Windows（Visual Studio 2022、2.1.0 のインストーラ）ではビルドを確認しています。
- **Ruby** 3.1 と 3.3、**.NET** 8（Linux）。

## OpenRTM-aist への変更の大きさ

| | 場所 | 大きさ |
| --- | --- | --- |
| C++ | フォーク [rustorb/OpenRTM-aist](https://github.com/rustorb/OpenRTM-aist) | 15 ファイル、+262 / −16 行。CMake での `rustorb` の選択、既存の ORB 固有コード（CDR ストリーム、IOR ユーティリティ、マネージャ）の横に置いた `ORB_IS_RUSTORB` の分岐、CMake のパッケージ設定 |
| Python | 変更は不要。[RTM-Python-build-idl](https://github.com/OpenRTM/RTM-Python-build-idl) のビルドオプションで指定 | 任意：IDL コンパイラを選ぶ環境変数（+6 行）と README の説明 |
| Java | フォーク [rustorb/OpenRTM-aist-Java](https://github.com/rustorb/OpenRTM-aist-Java) | 10 ファイル、+601 / −36 行。`jp.go.aist.ForRustOrb`（`ForJacOrb` と同じ形）、Ant のターゲット、IOR のプロファイルをそれ自身のバイトオーダーで読む修正 |
| Ruby、.NET | 新しいリポジトリ。OpenRTM-aist は変更なし | librtmc は C++ で約 3200 行、Ruby 版は約 2600 行、.NET 版は約 2400 行 |

これらの変更は、まだどれも OpenRTM-aist の本家に提案していません。

## 未対応のことと既知の制限

- Ruby と .NET：オブジェクト参照を渡すサービスのオペレーション。
- Ruby の gem（`openrtm-aist`）と NuGet パッケージ（`OpenRTM.Aist`）には、librtmc と OpenRTM-aist は含まれません。先にインストールしてください。openrtm.org のパッケージ（Ubuntu、Windows）向けにビルドした librtmc は、librtmc のリリースに付けています。
- OpenRTM-aist 2.0.2 と 2.1.0 自体の問題：ビッグエンディアンの push コネクタと、`shared_memory` での pull は動きません。また、マネージャに CORBA サーバントが必要です。現在の master では動きます。librtmc のテストは、リリース版ではこれらを外しています。
- Windows：librtmc はビルドできます。Ruby と .NET は Windows では未確認です。
