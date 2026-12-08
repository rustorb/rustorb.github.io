# OpenRTM-aist-Python を rustorb で使う

OpenRTM-aist-Python は `omniORB` と `CORBA` を import し、`omniidl -bpython` で作ったスタブを使います。rustorb の Python マッピングは、標準の IDL to Python マッピングに omniORBpy のモジュール構成で従っています。さらにパッケージ `rustorb-omniorb-compat` が、rustorb の上で `omniORB` のモジュールを提供します。そのため OpenRTM-aist-Python は変更なしで動き、スタブだけを `rustorb-idl` で作ります。`rustorb-idl` は omniidl と同じオプションを受け付けます。

## インストール

```sh
pip install "rustorb>=0.9.0" "rustorb-omniorb-compat>=0.9.0" rustorb-idl
```

OpenRTM-aist-Python のビルドは、[RTM-Python-build-idl](https://github.com/OpenRTM/RTM-Python-build-idl) の `build_idl` コマンドでスタブを作ります。このコマンドの `omniidl` オプションで IDL コンパイラを指定できます。設定ファイルで `rustorb-idl` を指定し、`rustorb-idl` が入っている今の環境でビルドします。

```sh
pip install setuptools wheel setuptools_scm \
    "RTM-Python-build-idl@git+https://github.com/OpenRTM/RTM-Python-build-idl"
printf '[build_idl]\nomniidl = rustorb-idl\n' > rustorb-idl.cfg
git clone https://github.com/OpenRTM/OpenRTM-aist-Python.git
DIST_EXTRA_CONFIG=$PWD/rustorb-idl.cfg pip install --no-build-isolation ./OpenRTM-aist-Python
```

自分の IDL も同じようにコンパイルします：`rustorb-idl -bpython -C <出力先> -I<インクルード> Foo.idl`。

## 確認したこと

サンプル（ConsoleIn / ConsoleOut、SeqIn / SeqOut、MyServiceProvider / MyServiceConsumer）と rtshell（`rtls`、`rtcat`、`rtconf`、`rtcon`、`rtact`、`rtdeact`、`rtexit` など）が、互いに、また C++・Ruby・.NET のコンポーネントと動くこと。OpenRTM-aist-Python の現在の master には rustorb 0.9.0 以降が必要です（マネージャが `LOCATION_FORWARD` を使うため）。
