# OpenRTM-aist-Java を rustorb で使う

OpenRTM-aist-Java は、標準では JDK 8、`idlj`、JDK の ORB でビルドします。rustorb のフォークは、rustorb の Java マッピング（JDK 22 以降、FFM API 経由）でのビルドを加えます。既存の JacORB 用ビルドと同じ形で、ソースは `jp.go.aist.ForRustOrb` に、ビルドは Ant のターゲットにしています。

## ビルド

[リリース](https://github.com/rustorb/rustorb/releases/latest)の `rustorb-<版>.jar` とネイティブライブラリ `rustorb-native-<版>-<プラットフォーム>`、`rustorb-idl`、JDK 22 以降、Ant が必要です。

```sh
pip install rustorb-idl
git clone -b claude/project-thread-gcvvku https://github.com/rustorb/OpenRTM-aist-Java.git
cd OpenRTM-aist-Java/jp.go.aist.rtm.RTC
ant buildAllRustOrb -Drustorb.jar=/path/to/rustorb-0.10.0.jar
```

IDL は `rustorb-idl -bjava -Wbidlj_names` でコンパイルされます。このオプションで、クラス名が `idlj` と同じになります。コンポーネントは `--enable-native-access=ALL-UNNAMED -Drustorb.ffi.library=<librustorb_ffi のパス>` を付けて実行します。

## 確認したこと

SimpleIO と SimpleService のサンプルが、互いに、また JDK の ORB で動くコンポーネントと、両方のバイトオーダーでつながること。
