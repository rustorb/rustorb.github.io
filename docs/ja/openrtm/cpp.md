# OpenRTM-aist（C++）を rustorb で使う

OpenRTM-aist の CMake ビルドは、もともと ORB を選べます（`-DCORBA=omniORB|TAO|...`）。rustorb のフォークは、ここに `-DCORBA=rustorb` を加えます。OpenRTM-aist は従来型の OMG IDL to C++ マッピング（`_var` 型と `_ptr` 型）を使います。rustorb は 0.9.0 から、これを C ABI の上の層として提供しています（`#include <rustorb/classic/CORBA.h>`、IDL は `rustorb-idl -bcxx` でコンパイル）。設計は [docs/openrtm-cpp.md](https://github.com/rustorb/rustorb/blob/main/docs/openrtm-cpp.md) にあります。

## ビルド

rustorb の C++ パッケージ（[リリース](https://github.com/rustorb/rustorb/releases/latest)の `rustorb-native-<版>-<プラットフォーム>`、またはソースからビルドして `cmake --install` したもの）、`rustorb-idl`、CMake、C++17 のコンパイラが必要です。

```sh
pip install rustorb-idl
git clone -b claude/project-thread-y1kz0m https://github.com/rustorb/OpenRTM-aist.git
cmake -S OpenRTM-aist -B build -DCORBA=rustorb -DORB_ROOT=/opt/rustorb \
      -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/opt/openrtm
cmake --build build -j
cmake --install build
```

`ORB_ROOT` は rustorb のインストール先です。ライブラリ、`rtcd2`、`openrtmNames`、サンプルがビルドされます。コンポーネントの書き方は、ほかの ORB のときと同じです。インストールした `find_package(OpenRTM)` が rustorb 用のフラグを渡します。

## 確認したこと

サンプル（ConsoleIn / ConsoleOut、SeqIn / SeqOut、MyServiceProvider / MyServiceConsumer）がプロセスをまたいで、互いに、また omniORB 版のコンポーネントとつながること。`corbaloc` でのマスター・スレーブマネージャ。`corba_cdr` と `shared_memory` でのデータポート（push と pull）。ネームサーバーは `openrtmNames`、omniNames、`rustorb-names` のどれでも使えます。
