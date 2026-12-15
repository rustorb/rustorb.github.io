# Interface Repository

**Interface Repository**（IFR）は、IDL についての問い合わせに実行中に答えるサービスです。struct `IDL:RTC/TimedLong:1.0` が何を持っているか、インタフェースにどんな操作があり引数は何か、を返します。IFR を読むツールは、動いているシステムの型を表示したり、生成コードなしで [DII](dii-dsi.md) から操作を呼んだり、IDL に書き戻してスタブを生成したりできます。

rustorb の IFR `rustorb-ifr` は**読み取り専用**です。渡した IDL ファイルの定義を、標準の IFR のインタフェース（CORBA 3.4 Part 1 の 14 章）で、どの ORB のクライアントにも返します。IDL を使うプログラムのそばに、ホストごとに 1 つずつ立て、ツールが複数のホストの IFR を読む、という使い方を想定しています。

```
ホスト A:  rustorb-ifr ← A.ifr.json
ホスト B:  rustorb-ifr ← B.ifr.json
              ▲
              │ lookup_id、describe など
              │
まとめるツール:  DII で呼ぶ、または rustorb-ifr2idl → IDL → スタブ
```

## ホストごとに IFR を立てる

`rustorb-idl -bifr` が IDL ファイル（と、それが include するファイル）の定義をデータファイルに書き、`rustorb-ifr` がデータファイルを配ります。

```sh
cargo install rustorb-ifr                  # リリースの rustorb-ifr のアーカイブでもよい
rustorb-idl -bifr -C ifr MyService.idl     # ifr/MyService.ifr.json を書く
rustorb-ifr -load-dir ifr                  # ポート 12809 で待ち受ける
```

| オプション | 意味 |
| --- | --- |
| `-start [PORT]` | ポート（既定は **12809**） |
| `-load FILE` | データファイル（何度でも書ける） |
| `-load-dir DIR` | `DIR` の `*.ifr.json` をすべて（何度でも書ける） |
| `-ignoreport` | `-ORBendPoint` のアドレスだけで待ち受ける |

IFR の参照は `corbaloc::host:12809/InterfaceRepository` です。状態はデータファイルだけなので、定義を変えるときはファイルを差し替えて起動し直します。同じリポジトリ ID を 2 つのファイルが違う形で定義していると起動しません。IFR を変える操作は `NO_IMPLEMENT` になります。Rust のツールチェインがなければ、[GitHub Release](https://github.com/rustorb/rustorb/releases/latest) のビルド済みのファイル（`rustorb-ifr-<版>-<環境>`。`rustorb-native` の `bin/` にも入っています）を使ってください。

## IFR を読む

IFR のスタブは標準のマッピングが決めている場所にあります。Python では `CORBA` です。

```python title="read_ifr.py"
import sys
from rustorb import CORBA

orb = CORBA.ORB_init(sys.argv)
repo = orb.string_to_object(
    "corbaloc::localhost:12809/InterfaceRepository")._narrow(CORBA.Repository)

# struct をリポジトリ ID で引き、メンバーを出す
tc = repo.lookup_id("IDL:RTC/TimedLong:1.0")._narrow(CORBA.IDLType)._get_type()
for i in range(tc.member_count()):
    print(tc.member_name(i), tc.member_type(i).kind())

# インタフェースの操作と引数
itf = repo.lookup_id("IDL:SimpleService/MyService:1.0")._narrow(CORBA.InterfaceDef)
for op in itf.describe_interface().operations:
    print(op.name, [(p.name, p.mode) for p in op.parameters])
```

`contents`、`lookup`（スコープ付きの名前で引く）、`lookup_name`、`describe`、各定義の TypeCode も同じように使えます。omniORB、omniORBpy、JacORB のクライアントからも読めます。

## オブジェクト自身のインタフェース

ORB に初期参照 `InterfaceRepository` を渡したサーバは、`_get_interface()` にオブジェクトの `InterfaceDef` を返します。

```sh
python server.py -ORBInitRef InterfaceRepository=corbaloc::localhost:12809/InterfaceRepository
```

```python
itf = obj._get_interface()          # CORBA.InterfaceDef
```

初期参照がないとき、IFR にそのオブジェクトの定義がないときは `INTF_REPOS` になります。omniORB と JacORB のサーバも、`rustorb-ifr` を IFR にすれば同じように答えます。

## DII で呼ぶ {#call-through-the-dii}

`ORB.create_operation_list` は `OperationDef` から [DII](dii-dsi.md) の引数の一覧を作ります。クライアントは、参照と IFR だけで操作を呼べます。

```python
op = itf.lookup("echo")._narrow(CORBA.OperationDef)
args = orb.create_operation_list(op)                 # in / out / inout と TypeCode
args.item(0).argument = CORBA.Any(args.item(0).argument.typecode(), "hello")
req = obj._create_request(None, "echo", args, None)
req.set_return_type(op._get_result())
req.invoke()
print(req.return_value().value())                    # hello
```

## IDL に書き戻す: rustorb-ifr2idl

`rustorb-idl` パッケージの `rustorb-ifr2idl` は、1 つ以上の IFR（またはデータファイル）を読んで IDL を書きます。そこから、いつもどおり `rustorb-idl` でスタブを作ります。

```sh
pip install "rustorb-idl[ifr]"
rustorb-ifr2idl -o idl corbaloc::hostA:12809/InterfaceRepository \
                       corbaloc::hostB:12809/InterfaceRepository
rustorb-idl -bpython -C gen -I idl idl/*.idl
```

`-o DIR` は最上位の module ごとに 1 ファイル、`--single FILE` は 1 ファイルに書きます。`--id` と `--module` で一部の定義（と、それが使う定義）だけを出し、`-b BACKEND` で IDL をそのまま `rustorb-idl` に渡します。ホストのあいだで同じリポジトリ ID の定義が食い違っていれば、どこが違うかを出して何も書きません。コメント、`#include` の構成、アノテーション、定数式は IFR に入らないので戻りません。詳しくは [docs/ifr2idl.md](https://github.com/rustorb/rustorb-idl/blob/main/docs/ifr2idl.md) を見てください。

## OpenRTM-aist のポート

RTC のポートは、型をすでにリポジトリ ID で示しています。データポートの `dataport.data_type`（`IDL:RTC/TimedLong:1.0`）と、サービスポートのインタフェースの IOR です。ツールはそれをロボットの IFR の `lookup_id` に渡すので、RTC の ORB は IFR を知らなくて構いません。[examples/ifr](https://github.com/rustorb/rustorb/tree/main/examples/ifr) には、それぞれが `rustorb-ifr` を持つ 2 台のロボットと、ロボットの IDL を持たないまとめ役のツールがあります。ツールはポートの型を表示し、サービスポートを DII で呼び、2 台の IDL をまとめます。

## ほかの言語

| | Rust | C++ | Java |
| --- | --- | --- | --- |
| IFR のスタブ | `rustorb_ifr::client` | `$(rustorb-idl --idl-dir)/InterfaceRepository.idl` から生成する | `org.omg.CORBA` |
| オブジェクトのインタフェース | `obj.get_interface()`、`rustorb_ifr::client::interface_of(&obj)` | `obj->_get_interface()` | `obj._get_interface_def()` |
| 引数の一覧 | `rustorb_ifr::client::create_operation_list(&orb, &op)` | `orb->create_operation_list(op)` | `orb.create_operation_list(op)` |
| プログラムの中で IFR を動かす | `InterfaceRepository::start(&orb, model)` | | |

.NET は名前空間 `Corba` に（`obj._get_interface()`、`orb.create_operation_list(op)`）、Ruby は `CORBA` にスタブがあります。C には IFR のスタブはありません。

詳しくは [interface-repository.md](https://github.com/rustorb/rustorb/blob/main/docs/interface-repository.md)（設計ドキュメント）にあります。
