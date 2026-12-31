---
title: openMVG を Android でビルドしてみた
created_at: 2026-12-31
tags:
- Android
- OpenMVG
- C++
- Kotlin
---
どうもこんにちわ。  
`Google Store 表参道`で`Pixel Tag (忘れ物防止タグ)`を買いました。

![pixel_tag](https://oekakityou.negitoro.dev/resize/2d7de599-fcb3-4927-8dad-7ca1d39e15a8.jpg)

で、表参道で買うとおしゃれな買い物袋がもらえるわけですが、この袋は四種類くらいあり！ます。  
https://k-tai.watch.impress.co.jp/docs/column/minna/2138397.html

まえ行ったときは一番小さいやつだったんですが、どうやら一番大きい袋にはジオラマが入ってるらしい！  
せっかく買うならついでに欲しいところですが、`Pixel Tag`の箱は小さいので貰うのは厳しそうか・・・？

![shopping_bag](https://oekakityou.negitoro.dev/resize/3811b9d6-c8e6-4029-b657-353154398e90.jpg)

![shopping_bag](https://oekakityou.negitoro.dev/resize/f94ea897-d2a7-491c-97dc-9e0cdab2072f.jpg)

まあ言うだけならタダやし、大きい袋もらえないか打診してみるか～って思って言ってみたら一番大きい袋をゲットできた。やった～  
なんならおまけも付けてくれた！！

# 本題
今回は`Android`で動く`openMVG`をビルドしてみる話です。見た感じ`Android`向けにビルド出来るっぽい、、、が、イマイチ情報がなく、今回はめっちゃ`AI`に聞きまくって作ってみる。  

なので、`AI`嫌いな人は見ない方がいいかもしれません（？）

`Issue`を探してみると昔のビルド成功記録が残ってる、、、今もできるかな

# openMVG とは
https://github.com/openmvg/openmvg

建物でも、乗り物でも、食べ物でも何でもいいのですが、いろんな角度から写真を撮りまくって`openMVG`に渡すと、`3Dモデル`（に近いものを）作ってくれる`C++`コードです。  
正確には`3Dモデル`ではなく`ポイントクラウド`と呼ばれるもので、実際に`3Dモデル`にするには`openMVG`以外のツールも使う必要があります。

それはそれとして、今回は面白そうなので`Android`向けに`openMVG`をビルドしてみることにしました。

どんな感じになるかというと、  
たとえば`openMVG`が提供してるサンプル写真を`openMVG`に渡すと（お城の画像です）  
https://github.com/openMVG/ImageDataset_SceauxCastle/

こんな感じに点の集まりが生成されます！  
点を視覚化するために`androidx WebGPU`でいい感じに作りました。ぼんやりお城が見えてくると思います。`openMVG`すごい！！

![openmvg_point_cloud](https://oekakityou.negitoro.dev/resize/85790b8a-ccaf-41fe-a9ae-34d9a65167fd.png)

![openmvg_point_cloud](https://oekakityou.negitoro.dev/resize/56872e8e-cb27-43d2-925d-b893f08df467.png)

ぼんやりしか見えないのは私が`androidx WebGPU`で適当に作ったせいで、`openMVG`のせいではないです！`Blender`とかで見ればきれいです！  
（もち`WebGPU`のせいでもない、わたしが手を抜いたせい、点を大きくするのはちょっと頑張らないとだった）

## openMVG の構成
たぶん三層構成くらいになってると思います。

三層目が  
`C++`で書かれた実装です。写真からポイントクラウドをつくる実装？。ライブラリとして使えるようになってて、二層目で呼び出されます。  

二層目は  
三層目のライブラリを呼び出す`main 関数`がある`C++`コードです。ライブラリをコマンドラインから呼び出せないので、コマンドラインから呼び出せるように`main 関数`があります。

最後の一層目が、  
その`main 関数`があるコンパイル済みのバイナリを呼び出す`python`スクリプトです。というのも、二層目の処理が何段階かに分かれてて、その数だけ`main 関数`があり、それらをまとめて一回で呼び出せるようにするためだと思います。

パソコンで使う分には普通にコンパイルして、`python`スクリプトを実行すればよいと思うのですが、今回は`Android`で動かしたいです。  
なので、`Android`で使うには、三層目の`C++`をライブラリとしてコンパイルして、`Android`アプリから`JNI`で呼び出せるように`main 関数`相当の処理をコピーすればよさそうです。

例えば`python`スクリプトがこれで  
https://github.com/openMVG/openMVG/blob/develop/src/software/SfM/SfM_SequentialPipeline.py.in

このスクリプトが呼び出す`main 関数`の`C++`コードがこれです。  
以下の例は`ImageListing`ですが、ほかの`ComputeFeatures`や`PairGenerator`もあります。  
https://github.com/openMVG/openMVG/blob/develop/src/software/SfM/main_SfMInit_ImageListing.cpp

# Android で openMVG を動かすまで
難しいのは`openMVG`をビルドするのと、`openMVG`と`Android`をつなぐ`JNI`だと思います。

- 頑張って`openMVG`を`Android`向けにビルドする
- 出来た`openMVG`のライブラリを`Android`アプリにコピーしてくる
- ↑のライブラリを`#include`したりして、それぞれの`main 関数`がやってくれたことを`JNI`から呼び出せるように書く。

ちなみにネタバレになりますが、`JNI`の部分は普通にコピペで何とかなりました。  
`C++`とか一ミリも書いたことないですが、`openMVG`が丁寧に（？）実装してくれてる（？）のでコピペで動くし、`セグフォ`とかも起きませんでした。よかったぜ！  
（`C++`なんて書いたことないのでコピペで動いた以上の感想が出てこなくてハテナだらけ）

# 環境
`16KB ページサイズ`を乗り越えるために最新の`NDK`を使います。  
のと、`C++`のコンパイルはなんか`Linux`の方が成功しそうな気が何となくする、のと、どうせ`Windows`に`C++`の環境用意しても使わないので`WSL`でやって終わったら消しちゃお。

| なまえ         | あたい                                                                            |
|----------------|-----------------------------------------------------------------------------------|
| OS             | `C++`のコンパイルはなんとなく`WSL`でやる。`Android Studio`は`Windows`で動かします |
| Android NDK    | r30                                                                               |
| CMake          | 4.2.3                                                                             |
| 端末           | `Pixel 11 Pro Fold` / `Xperia 1 VIII` どっちも`Android 17`                        |
| Android Studio | Android Studio Rabbit 3 2026.2.3 Patch 1                                          |

# openMVG を Android 向けにビルドする
`Issue`とかを探しても古くて不安！！マジで動くんか～？

ビルド手順です。多分`Linux`向けのを参考に`Android`に直せばいいのか？  
https://github.com/openMVG/openMVG/blob/develop/BUILD.md

ライブラリとして`openMVG`を使う方法もあります。今回の用途ですね。  
https://github.com/openMVG/openMVG/blob/develop/BUILD.md#using-openmvg-as-a-third-party-library-dependency-with-cmake

## 準備する
`WSL`を用意しました。必要なライブラリを入れます。  
`apt`も`apt-get`も同じ？らしいって10年前くらいに聞いたのでずっと`apt`派です。

一行ごとに実行してください。`clang`とかを入れるために`build-essential`を入れました。  
てっきりあると思ってたけど`build-essential`の中に`CMake`なかったので別途入れました。

```shell
sudo apt update
sudo apt upgrade
sudo apt install libpng-dev libjpeg-dev libtiff-dev libxxf86vm1 libxxf86vm-dev libxi-dev libxrandr-dev
sudo apt install build-essential cmake
```

つぎに`Android NDK`を入れます。  
利用規約に同意しないとダウンロードリンクが表示されないんで、ブラウザで同意して`ダウンロード`ボタンのリンクを`wget`に投げてくだしあ。  
よく知らんけど`/opt`に置いてる。どこでもいい説がある。`/opt`だと`su`がいる。

```shell
cd /opt
sudo wget ここにAndroidNDK Linux版のダウンロードリンク
sudo unzip android-ndk-r30-linux.zip
sudo unzip android-ndk-r30-linux.zip
```

## openMVG をビルドする準備
`git clone`して、ビルド用ディレクトリに移動。

```shell
cd ~
git clone --recursive https://github.com/openMVG/openMVG.git
mkdir openMVG_Build && cd openMVG_Build
```

## 面倒なので端折ってこのコマンドでビルドできる
何回も試行錯誤をした結果これで`cmake`と`make install`が成功するはずです。  
`Android`の`ARM 64-bit`向けにビルドしています。

`openMVG_Build`フォルダ内に移動しているはずなので、以下を実行。  
のと、`/home/takusan23/`の箇所は皆さんの`Linux`マシンのホームディレクトリの名前に変えてください。  
ホームディレクトリに`git clone`したのは変わらないので、`/home/ここの名前/`をそれぞれ変えればいいはずです。分からない場合は`cd ~`したあと`pwd`を叩くか`AI`に聞いてください（雑）

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DCMAKE_SYSTEM_NAME=Android -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_USE_RERUN=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/openMVG/src/third_party/eigen" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/openMVG/src/third_party/lemon" -DCMAKE_INSTALL_PREFIX:STRING="/home/takusan23/openMVG_Build/openMVG_install" -DCMAKE_C_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" -DCMAKE_CXX_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" -DCMAKE_EXE_LINKER_FLAGS="-llog" -DCMAKE_SHARED_LINKER_FLAGS="-llog" ../openMVG/src/
```

![cmake_terminal_log](https://oekakityou.negitoro.dev/original/3d4af5ed-3058-4e63-8df5-0005760da5a4.png)

`cmake`が成功すると最後の方がこうなるはず、

```shell
-- CEREAL: (internal)
-- EIGEN: 3.4.0 (internal)
-- CERES: 1.13.0 (internal)
-- LIBTIFF:  (internal)
-- LIBPNG:  (internal)
-- LIBJPEG (internal)
-- CLP:  (internal)
-- COINUTILS:  (internal)
-- OSI:  (internal)
-- LEMON: 1.3 (internal)


-- Configuring done (71.0s)
-- Generating done (0.4s)
-- Build files have been written to: /home/takusan23/openMVG_Build
```

そしたら`make install`を実行します。

![make_install_terminal_log](https://oekakityou.negitoro.dev/resize/1524a941-de9c-413e-b615-9425e8f3fb7b.png)

成功すると、`/home/takusan23/openMVG_Build/openMVG_install`にコンパイルされたライブラリ`.a`と、  
`C++`でライブラリを呼び出すのに必要な`ヘッダーファイル`が生成されます。

![openMVG_install_folder](https://oekakityou.negitoro.dev/original/8fed842f-8184-42c3-9224-2b7959d7bf85.png)

・・・・・え？ここまで来た方法を知りたいって？

# 暇な人向け プロローグ
前述の`cmake`コマンドで成功するはずなので、このセクションは読まなくていいです

## cmake エラー1

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE ../openMVG/src/
```

```shell
-- Found OpenMP: TRUE (found version "5.1")
CMake Error at cmakeFindModules/FindEigen.cmake:53 (MESSAGE):
  You are attempting to build without Eigen.  Please use cmake variable
  -DEIGEN_INCLUDE_DIR_HINTS:STRING="PATH" or EIGEN_INCLUDE_DIR_HINTS env.
  variable to a valid Eigen path.  Or install last Eigen version.
Call Stack (most recent call first):
  CMakeLists.txt:297 (find_package)
```

らしい。

~~Eigen をダウンロードして指定した。third-party に eigen 既にあるんだけどなぜかエラーになっている...~~  
追記→`-DEIGEN_DIR="/home/takusan23/openMVG/src/third_party/eigen"`みたいに`openMVG`の中にコピーがあるので、これをフルパスで指定すれば自分でダウンロードしなくていいです。

```shell
cd ~
wget https://gitlab.com/libeigen/eigen/-/archive/5.0.0/eigen-5.0.0.zip
unzip eigen-5.0.0.zip

cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-5.0.0" ../openMVG/src/
```

## cmake エラー2

```shell
CMake Error at dependencies/osi_clp/CMakeLists.txt:6 (CMAKE_MINIMUM_REQUIRED):
  Compatibility with CMake < 3.5 has been removed from CMake.

  Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax
  to tell CMake that the project requires at least <min> but has been updated
  to work with policies introduced by <max> or earlier.

  Or, add -DCMAKE_POLICY_VERSION_MINIMUM=3.5 to try configuring anyway.
```


`-DCMAKE_POLICY_VERSION_MINIMUM=3.5`を足せばいいらしい。すいません apt から入れちゃって

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-5.0.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 ../openMVG/src/
```

## cmake エラー3
メモ：
https://github.com/openMVG/openMVG/issues/2326

~~分からんので入れることにした...のと、なんかサーバー落ちてて internet archive しかなくね？~~  
これも`eigen`と同じかも。`-DLEMON_DIR="/home/takusan23/openMVG/src/third_party/lemon"`みたくフルパスで指定すればダウンロードすることなく行ける。  

```shell
CMake Error at cmakeFindModules/FindLemon.cmake:53 (MESSAGE):
  You are attempting to build without Lemon.  Please use cmake variable
  -DLEMON_INCLUDE_DIR_HINTS:STRING="PATH" or LEMON_INCLUDE_DIR_HINTS env.
  variable to a valid Lemon path.  Or install last Lemon version.
Call Stack (most recent call first):
  CMakeLists.txt:396 (find_package)
```

```shell
cd ~
wget https://web.archive.org/web/20260806051841/https://lemon.cs.elte.hu/pub/sources/lemon-1.3.1.zip
unzip lemon-1.3.1.zip
```

これを引数に渡す

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-5.0.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" ../openMVG/src/
```

## cmake エラー4
同様に`openMVG/src/third_party/eigen`をフルパスで指定すれば通るはず。もしダウンロードするならバージョンを合わせること。

```shell
CMake Error at third_party/ceres-solver/CMakeLists.txt:176 (message):
  -- Ceres requires Eigen version >= 3.1.0 in order that Eigen/SparseCore be
  available, detected version of Eigen is: ..
```

バージョンが高すぎた？ 3.4.0 を入れてみた

https://gitlab.com/libeigen/eigen/-/releases


```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-3.4.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" ../openMVG/src/
```

今のところ通ってる...

```shell
-- CEREAL: (internal)
-- EIGEN: 3.4.0 (internal)
-- CERES: 1.13.0 (internal)
-- LIBTIFF:  (internal)
-- LIBPNG:  (internal)
-- LIBJPEG (internal)
-- CLP:  (internal)
-- COINUTILS:  (internal)
-- OSI:  (internal)
-- LEMON:  (external)


-- Configuring done (56.2s)
-- Generating done (0.2s)
-- Build files have been written to: /home/takusan23/openMVG
```

## cmake ライブラリとして使いたいから...

https://github.com/openMVG/openMVG/blob/develop/BUILD.md#using-openmvg-as-a-third-party-library-dependency-with-cmake

`cmake`をこうやって直せば行けるか？

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-3.4.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" -DCMAKE_INSTALL_PREFIX:STRING="/home/takusan23/openmvg_build/openMVG_install"  ../openMVG/src/
```

これで`make`してみる！

## make install エラー1

```shell
[  1%] Building CXX object dependencies/osi_clp/CoinUtils/src/CMakeFiles/lib_CoinUtils.dir/CoinMessageHandler.cpp.o
/home/takusan23/openMVG/src/dependencies/osi_clp/CoinUtils/src/CoinMessageHandler.cpp:834:26: error: format string is not a string literal (potentially insecure) [-Werror,-Wformat-security]
  834 |             sprintf(messageOut_,format_+2);
      |                                 ^~~~~~~~~
/home/takusan23/openMVG/src/dependencies/osi_clp/CoinUtils/src/CoinMessageHandler.cpp:834:26: note: treat the string as an argument to avoid this
  834 |             sprintf(messageOut_,format_+2);
      |                                 ^
      |                                 "%s",
1 error generated.
make[2]: *** [dependencies/osi_clp/CoinUtils/src/CMakeFiles/lib_CoinUtils.dir/build.make:275: dependencies/osi_clp/CoinUtils/src/CMakeFiles/lib_CoinUtils.dir/CoinMessageHandler.cpp.o] Error 1
make[1]: *** [CMakeFiles/Makefile2:1556: dependencies/osi_clp/CoinUtils/src/CMakeFiles/lib_CoinUtils.dir/all] Error 2
make: *** [Makefile:136: all] Error 2
```

人様が書いたコードでこけた！わからない！  
コードを書き換えたくないので`-Wno-format-security`を付けてコンパイルするしかないかも。
そして`openmvg_build`のディレクトリを作り直す必要もあり。

```shell
rm -rf ~/openmvg_build
mkdir -p ~/openmvg_build/openMVG_install
cd ~/openmvg_build
```

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-3.4.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" -DCMAKE_INSTALL_PREFIX:STRING="/home/takusan23/openmvg_build/openMVG_install" -DCMAKE_CXX_FLAGS="-Wno-format-security" ../openMVG/src/
```

あとは`cmake`と`make install`をやり直す。マジで動く気がしないんだけど

## make install エラー2

```shell
-- arrow_cpp configure command succeeded.  See also /home/takusan23/openmvg_build/_deps/rerun_sdk-build/arrow/src/arrow_cpp-stamp/arrow_cpp-configure-*.log
[ 17%] Performing build step for 'arrow_cpp'
CMake Error at /home/takusan23/openmvg_build/_deps/rerun_sdk-build/arrow/src/arrow_cpp-stamp/arrow_cpp-build-RELEASE.cmake:49 (message):
  Command failed: 2

   'make'

  See also

    /home/takusan23/openmvg_build/_deps/rerun_sdk-build/arrow/src/arrow_cpp-stamp/arrow_cpp-build-*.log


make[2]: *** [_deps/rerun_sdk-build/CMakeFiles/arrow_cpp.dir/build.make:86: _deps/rerun_sdk-build/arrow/src/arrow_cpp-stamp/arrow_cpp-build] Error 1
make[1]: *** [CMakeFiles/Makefile2:1716: _deps/rerun_sdk-build/CMakeFiles/arrow_cpp.dir/all] Error 2
```

わかんね～～～～～  
`AI`に聞いて`-Wno-error=implicit-function-declaration -Wno-error=int-conversion`を足せばいいらしい？

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-3.4.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" -DCMAKE_INSTALL_PREFIX:STRING="/home/takusan23/openmvg_build/openMVG_install" -DCMAKE_CXX_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" ../openMVG/src/
```

また、ログを追うと`CXX`だけじゃなく`C`も使ってそうで、`FLAGS`の指定は`C`と`CXX`の両方にする必要がありそう。

```shell
cat /home/takusan23/openmvg_build/_deps/rerun_sdk-build/arrow/src/arrow_cpp-stamp/arrow_cpp-build-out.log

[ 33%] Building CXX object src/arrow/CMakeFiles/arrow_vendored.dir/vendored/double-conversion/string-to-double.cc.o
[ 33%] Building CXX object src/arrow/CMakeFiles/arrow_vendored.dir/vendored/double-conversion/strtod.cc.o
[ 34%] Building C object src/arrow/CMakeFiles/arrow_vendored.dir/vendored/musl/strptime.c.o
```

なのでこう！

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-3.4.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" -DCMAKE_INSTALL_PREFIX:STRING="/home/takusan23/openmvg_build/openMVG_install" -DCMAKE_C_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" -DCMAKE_CXX_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" ../openMVG/src/
```

## まだ直らない
`AI`に聞いたら、そもそも`GPU`を必要としている機能をビルドしているのが悪いらしい。  
が、ライブラリが欲しいので全部`OFF`のはずなんだよな。

https://github.com/openMVG/openMVG/issues/1820

しらべた`OpenMVG_BUILD_GUI_SOFTWARES`を`OFF`にする必要が？

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_EXAMPLES=OFF -DOpenMVG_BUILD_TESTS=OFF -DOpenMVG_BUILD_GUI_SOFTWARES=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-3.4.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" -DCMAKE_INSTALL_PREFIX:STRING="/home/takusan23/openmvg_build/openMVG_install" -DCMAKE_C_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" -DCMAKE_CXX_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" ../openMVG/src/
```

## まだ直らない
知らんけど`OptimizeForArchitecture`を消したほうがいいらしい、変わらなかったけど

https://github.com/openMVG/openMVG/issues/1300#issuecomment-399571637

## まだまだ直らない
`-DCMAKE_SYSTEM_NAME=iOS`を足してたので真似してみる。変わらなかったけど。  
そもそも`BUILD_SOFTWARES`を`OFF`にするだけでライブラリのみをビルドしてくれるとか何とかのはず、、、

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DCMAKE_SYSTEM_NAME=Android -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_BUILD_TESTS=OFF -DOpenMVG_BUILD_GUI_SOFTWARES=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-3.4.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" -DCMAKE_INSTALL_PREFIX:STRING="/home/takusan23/openmvg_build/openMVG_install" -DCMAKE_C_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" -DCMAKE_CXX_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" ../openMVG/src/
```

## RERUN を OFF にする
わかった、`-DOpenMVG_USE_RERUN=OFF`これだ。  
`CMakeLists.txt`を斜め読みした、`BUILD.md`には書いてない！けど、`OpenMVG_BUILD_SOFTWARES`を切るだけじゃライブラリだけ生成するモードにならない？

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DCMAKE_SYSTEM_NAME=Android -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_USE_RERUN=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-3.4.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" -DCMAKE_INSTALL_PREFIX:STRING="/home/takusan23/openmvg_build/openMVG_install" -DCMAKE_C_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" -DCMAKE_CXX_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" ../openMVG/src/
```

## make install エラー3
ちな`94%`のところで失敗、つらい

```shell
[ 94%] Linking CXX executable ../../Android-aarch64-RELEASE/openMVG_sample_multiview_robustEssential_spherical
ld.lld: error: undefined symbol: __android_log_write
>>> referenced by logging.h:204 (/home/takusan23/openMVG/src/third_party/ceres-solver/internal/ceres/miniglog/glog/logging.h:204)
>>>               sfm_data_BA_ceres.cpp.o:(MessageLogger::~MessageLogger()) in archive ../../Android-aarch64-RELEASE/libopenMVG_sfm.a
>>> referenced by logging.h:208 (/home/takusan23/openMVG/src/third_party/ceres-solver/internal/ceres/miniglog/glog/logging.h:208)
>>>               sfm_data_BA_ceres.cpp.o:(MessageLogger::~MessageLogger()) in archive ../../Android-aarch64-RELEASE/libopenMVG_sfm.a
clang++: error: linker command failed with exit code 1 (use -v to see invocation)
make[2]: *** [openMVG_Samples/multiview_robust_essential_spherical/CMakeFiles/openMVG_sample_multiview_robustEssential_spherical.dir/build.make:130: Android-aarch64-RELEASE/openMVG_sample_multiview_robustEssential_spherical] Error 1
make[1]: *** [CMakeFiles/Makefile2:3362: openMVG_Samples/multiview_robust_essential_spherical/CMakeFiles/openMVG_sample_multiview_robustEssential_spherical.dir/all] Error 2
make: *** [Makefile:136: all] Error 2
```

`-DCMAKE_EXE_LINKER_FLAGS="-llog" -DCMAKE_SHARED_LINKER_FLAGS="-llog"`を足すとよいらしい！

```shell
cmake -DCMAKE_TOOLCHAIN_FILE=/opt/android-ndk-r30/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 -DCMAKE_SYSTEM_NAME=Android -DOpenMVG_BUILD_SOFTWARES=OFF -DOpenMVG_USE_RERUN=OFF -DCMAKE_BUILD_TYPE=RELEASE -DEIGEN_DIR="/home/takusan23/eigen-3.4.0" -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DLEMON_DIR="/home/takusan23/lemon-1.3.1" -DCMAKE_INSTALL_PREFIX:STRING="/home/takusan23/openmvg_build/openMVG_install" -DCMAKE_C_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" -DCMAKE_CXX_FLAGS="-Wno-format-security -Wno-error=implicit-function-declaration -Wno-error=int-conversion" -DCMAKE_EXE_LINKER_FLAGS="-llog" -DCMAKE_SHARED_LINKER_FLAGS="-llog" ../openMVG/src/
```

## make install 成功!!!!!!!!!!!!
まあ動くかは別の問題なんですけどね初見さん→動きました（ネタバレ）

```shell
[ 97%] Built target openMVG_sample_main_features_repeatability_dataset
[ 97%] Building CXX object openMVG_Samples/features_affine_demo/CMakeFiles/openMVG_sample_features_affine.dir/features_affine_demo.cpp.o
[ 97%] Linking CXX executable ../../Android-aarch64-RELEASE/openMVG_sample_features_affine
[ 97%] Built target openMVG_sample_features_affine
[ 97%] Building CXX object openMVG_Samples/features_kvld_filter/CMakeFiles/openMVG_sample_features_kvld.dir/kvld_filter.cpp.o
[ 97%] Linking CXX executable ../../Android-aarch64-RELEASE/openMVG_sample_features_kvld
[ 97%] Built target openMVG_sample_features_kvld
[ 98%] Building CXX object openMVG_Samples/features_siftPutativeMatches/CMakeFiles/openMVG_sample_features_siftPutative.dir/siftmatch.cpp.o
[ 98%] Linking CXX executable ../../Android-aarch64-RELEASE/openMVG_sample_features_siftPutative
[ 98%] Built target openMVG_sample_features_siftPutative
[ 98%] Building CXX object openMVG_Samples/features_image_matching/CMakeFiles/openMVG_sample_image_matching.dir/describe_and_match.cpp.o
[ 99%] Linking CXX executable ../../Android-aarch64-RELEASE/openMVG_sample_image_matching
[ 99%] Built target openMVG_sample_image_matching
[ 99%] Building CXX object openMVG_Samples/features_image_matching_gmsfilter/CMakeFiles/openMVG_sample_image_matching_gmsfilter.dir/describe_and_match_gmsfilter.cpp.o
[ 99%] Linking CXX executable ../../Android-aarch64-RELEASE/openMVG_sample_image_matching_gmsfilter
[ 99%] Built target openMVG_sample_image_matching_gmsfilter
[ 99%] Building CXX object openMVG_Samples/geodesy_show_exif_gps_position/CMakeFiles/openMVG_sample_geodesy_show_exif_gps_position.dir/show_exif_gps_position_demo.cpp.o
[ 99%] Linking CXX executable ../../Android-aarch64-RELEASE/openMVG_sample_geodesy_show_exif_gps_position
[ 99%] Built target openMVG_sample_geodesy_show_exif_gps_position
[ 99%] Building CXX object openMVG_Samples/image_spherical_to_pinholes/CMakeFiles/openMVG_sample_pano_converter.dir/main_pano_converter.cpp.o
[ 99%] Linking CXX executable ../../Android-aarch64-RELEASE/openMVG_sample_pano_converter
[ 99%] Built target openMVG_sample_pano_converter
[ 99%] Building CXX object openMVG_Samples/image_spherical_to_cubic/CMakeFiles/openMVG_sample_pano_spherical_to_cubic.dir/main_pano_spherical_to_cubic.cpp.o
[100%] Linking CXX executable ../../Android-aarch64-RELEASE/openMVG_sample_pano_spherical_to_cubic
[100%] Built target openMVG_sample_pano_spherical_to_cubic
takusan23@DESKTOP-7R8RB7F:~/openmvg_build$
```

最終的に成功した`cmake`の設定が先述の通りになります！

# Android アプリ側
やることは頑張って`openMVG`のライブラリを呼び出す`C++`を書くのと、最低限の`UI`を作ることです

## Android Studio にビルドした openMVG を取り込む
適当な`Jetpack Compose`アプリを作ってください。`Compose`で書くと思うので。  
`Android Studio`のプロジェクト作成時に`C++`テンプレートもありますが、既存のプロジェクトに`C++`コードを追加するボタンが`Android Studio`には存在するので、`Jetpack Compose`のやつを選べばいいです。

（つまるところ、あとから`C++`コードを追加するのはボタン数回だけど、あとから`Jetpack Compose`の依存関係を追加するのはちょっとめんどい！）

プロジェクトを開いて、ツールバーの`File`から`Add C++ to Module`を押して、ダイアログもそのまま進めてください。

![android_studio_add_cpp](https://oekakityou.negitoro.dev/resize/b7f19aa9-7f36-4a22-adf1-72a1730aa0c0.png)

`CMakeLists.txt`とかが自動生成されているはず！

### プロジェクトにコピーする
`WSL`でビルドした場合、普通に`エクスプローラー`から`WSL`のドライブ？にアクセスできるので、  
`openMVG`の`ライブラリ .a`と、`ヘッダーファイル .h`をプロジェクトにコピーしてきます。

ファイル構成は`src`の中に`jniLibs`フォルダを作り、その中に`arm64-v8a`フォルダと`include`フォルダを作って入れてます。これで動いてる。  
前者が`CPU アーキテクチャ`毎にビルドしたライブラリを置く場所で、とりあえず`ARM 64 ビット`を置く場所を作りました。後者が`ヘッダーファイル`置き場です。  
ほんとは`x86-64 アーキテクチャ`向けにビルドして同様に`x86_64`フォルダに入れないと、`Chromebook`みたいな端末で動かないと思うのですが、、、まあ後でやります。

![android_studio_jnilibs_file_tree](https://oekakityou.negitoro.dev/resize/23052a3e-d64c-4f97-92d6-611065c63a31.png)

私と同じく`WSL`（`Linux`）でビルドした場合は、ホームディレクトリの`openMvg_Build`の中の`openMvg_install`にライブラリとヘッダーファイルがあるハズです。  
ライブラリは`arm64-v8a`フォルダに、ヘッダーファイルは`include`フォルダへコピーします。

![copy_library](https://oekakityou.negitoro.dev/resize/7925b161-f857-41af-a05b-9343956e06a0.png)

`Android Studio`で見るとこう

![android_studio_jnilibs_file_tree_copied](https://oekakityou.negitoro.dev/resize/41acabf4-11b7-4442-84d1-e9e39421ae27.png)

### CMakeLists.txt を書く
`C++`**分からん過ぎて**`AI`に聞いた。どうやらリンクする？ライブラリの数が多いので配列的なのを使うといいらしい。  
というわけで、`CMakeLists.txt`を書き足しました。`OpenMP`も必要らしいですがこれでいいらしいです。

```cmake
# --- openMVG ---
# .a をリンクする
set(OPENMVG_LIB_NAMES
        libopenMVG_sfm.a
        libopenMVG_multiview.a
        libopenMVG_robust_estimation.a
        libopenMVG_matching_image_collection.a
        libopenMVG_matching.a
        libopenMVG_linearProgramming.a
        libopenMVG_lInftyComputerVision.a
        libopenMVG_geometry.a
        libopenMVG_features.a
        libopenMVG_image.a
        libopenMVG_numeric.a
        libopenMVG_fast.a
        libopenMVG_kvld.a
        libopenMVG_exif.a
        libopenMVG_easyexif.a
        libopenMVG_stlplus.a
        libopenMVG_system.a
        libopenMVG_ceres.a
        liblib_OsiClpSolver.a
        liblib_Osi.a
        liblib_clp.a
        liblib_CoinUtils.a
        libvlsift.a
        libopenMVG_png.a
        libopenMVG_jpeg.a
        libopenMVG_tiff.a
        libopenMVG_zlib.a
)
set(OPENMVG_FULL_PATHS)
foreach(lib ${OPENMVG_LIB_NAMES})
    list(APPEND OPENMVG_FULL_PATHS "${CMAKE_SOURCE_DIR}/../jniLibs/${ANDROID_ABI}/${lib}")
endforeach()
target_link_libraries(${CMAKE_PROJECT_NAME} ${OPENMVG_FULL_PATHS})

# ヘッダーファイルを探せるように
include_directories(${CMAKE_SOURCE_DIR}/../jniLibs/include)

# openMVG は OpenMP を使うらしい
find_package(OpenMP REQUIRED)
if(OpenMP_FOUND)
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fopenmp -static-openmp")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fopenmp -static-openmp")
endif()
```

正しく動くと、`.cpp`から`#include`できるようになる！  
のと`Android Studio`で`C++`を編集するとめっちゃ重くなるのはおま環なのか・・？

![include_ok](https://oekakityou.negitoro.dev/resize/6853c449-c254-425c-b5fc-52944789cda9.png)

### python スクリプトが呼び出していた main 関数相当の処理をコピペしてくる
先述の通り、`openMVG`で`ポイントクラウド`を作るためにいくつかの`main 関数`を（コンパイルして`.exe`にしたものを）`python`が呼び出しています。  
これらの処理を`Android`上で動かすために、`Java`から呼び出せる形で各`main 関数`をコピーしてきます。これが大変と思います。

複数の画像から`ポイントクラウド`を作る`python`スクリプトを見ました。  
https://github.com/openMVG/openMVG/blob/develop/src/software/SfM/SfM_SequentialPipeline.py.in

以下の`main 関数`をコンパイルしたものを以下の順番で呼び出してるっぽいです。これらの処理を`Android`の`Java`側から`JNI`でそれぞれ呼び出せるようにすればよさそうです。

| コマンドラインで呼び出してるやつ  | 実際の`.cpp`コード            |
|-----------------------------------|-------------------------------|
| openMVG_main_SfMInit_ImageListing | main_SfMInit_ImageListing.cpp |
| openMVG_main_ComputeFeatures      | main_ComputeFeatures.cpp      |
| openMVG_main_PairGenerator        | main_PairGenerator.cpp        |
| openMVG_main_ComputeMatches       | main_ComputeMatches.cpp       |
| openMVG_main_GeometricFilter      | main_GeometricFilter.cpp      |
| openMVG_main_SfM                  | main_SfM.cpp                  |

本当はもう一個あるのですが、ポイントクラウドは最後の`main_SfM.cpp`で出来るので！

### 頑張ってライブラリを呼び出しているコードをコピーする
それぞれのコンパイルした`main 関数`を呼び出している箇所のスクリプトを見て、必要そうなコマンドライン引数を予想します。  
今回はコマンドラインではなく`JNI`関数の引数として取るので！、コマンドライン引数をパースしている箇所も読み飛ばす必要があります。

のと、面倒なので`MainActivity`に全部書くことにします、、、

まずは`main_SfMInit_ImageListing.cpp`相当の処理を書きます。  
引数はこれで、あと`System.loadLibrary("")`を呼び出すのを忘れてたのでやります。

`UI`は最後にかきます、、  
ファイルパスも`Android`の`ScopedStorage`のせいで`getExternalFilesDir()`を使うわけですがそれも後述します。

```kotlin
class MainActivity : ComponentActivity() {

    // 省略...

    external fun openMvg_SfMInit_ImageListing(inputDir: String, matchDir: String, cameraFileParams: String)

    init {
        System.loadLibrary("androidopenmvgandviewer") // cpp フォルダにある .cpp と同じにする、といいはず
    }
}
```

このままだと`C++`側が存在しなくて赤くなってるので、`Alt+Enter`で表示されるメニューから生成します。

![create_cpp_function](https://oekakityou.negitoro.dev/resize/1ba0efa0-fed9-4b81-9143-86a2576f7f30.png)

![created_cpp_function](https://oekakityou.negitoro.dev/resize/41974248-e8f8-4109-818e-a6baa47a6169.png)

あとは本家の`main 関数`を参照しながら作ります。  
https://github.com/openMVG/openMVG/blob/develop/src/software/SfM/main_SfMInit_ImageListing.cpp

#### コピー例
面倒なので、`if`でやってるバリデーションとかは消しました  
使わなそうなところは消しちゃう

のと、全部の例も最後の`GitHub`リンクで見れるようにします！ここ  
https://github.com/takusan23/AndroidOpenMvgAndViewer/blob/master/app/src/main/cpp/androidopenmvgandviewer.cpp

```cpp
#include "openMVG/cameras/cameras.hpp"
#include "openMVG/exif/exif_IO_EasyExif.hpp"
#include "openMVG/exif/sensor_width_database/ParseDatabase.hpp"
#include "openMVG/geodesy/geodesy.hpp"
#include "openMVG/image/image_io.hpp"
#include "openMVG/numeric/eigen_alias_definition.hpp"
#include "openMVG/sfm/sfm_data.hpp"
#include "openMVG/sfm/sfm_data_io.hpp"
#include "openMVG/sfm/sfm_data_utils.hpp"
#include "openMVG/sfm/sfm_view.hpp"
#include "openMVG/sfm/sfm_view_priors.hpp"
#include "openMVG/system/loggerprogress.hpp"
#include "openMVG/types.hpp"

#include "openMVG/third_party/cmdLine/cmdLine.h"
#include "openMVG/third_party/stlplus3/filesystemSimplified/file_system.hpp"

#include <fstream>
#include <memory>
#include <string>
#include <utility>

using namespace openMVG;
using namespace openMVG::cameras;
using namespace openMVG::exif;
using namespace openMVG::geodesy;
using namespace openMVG::image;
using namespace openMVG::sfm;

/// Check that Kmatrix is a string like "f;0;ppx;0;f;ppy;0;0;1"
/// With f,ppx,ppy as valid numerical value
bool
checkIntrinsicStringValidity(const std::string &Kmatrix, double &focal, double &ppx, double &ppy) {
    std::vector<std::string> vec_str;
    stl::split(Kmatrix, ';', vec_str);
    if (vec_str.size() != 9) {
        OPENMVG_LOG_ERROR << "\n Missing ';' character";
        return false;
    }
    // Check that all K matrix value are valid numbers
    for (size_t i = 0; i < vec_str.size(); ++i) {
        double readvalue = 0.0;
        std::stringstream ss;
        ss.str(vec_str[i]);
        if (!(ss >> readvalue)) {
            OPENMVG_LOG_ERROR << "\n Used an invalid not a number character";
            return false;
        }
        if (i == 0) focal = readvalue;
        if (i == 2) ppx = readvalue;
        if (i == 5) ppy = readvalue;
    }
    return true;
}

bool getGPS
        (
                const std::string &filename,
                const int &GPS_to_XYZ_method,
                Vec3 &pose_center
        ) {
    Exif_IO_EasyExif exifReader;
    // Try to parse EXIF metada & check existence of EXIF data
    if (exifReader.open(filename) && exifReader.doesHaveExifInfo()) {
        // Check existence of GPS coordinates
        double latitude, longitude, altitude;
        if (exifReader.GPSLatitude(&latitude) &&
            exifReader.GPSLongitude(&longitude) &&
            exifReader.GPSAltitude(&altitude)) {
            // Add ECEF or UTM XYZ position to the GPS position array
            switch (GPS_to_XYZ_method) {
                case 1:
                    pose_center = lla_to_utm(latitude, longitude, altitude);
                    break;
                case 0:
                default:
                    pose_center = lla_to_ecef(latitude, longitude, altitude);
                    break;
            }
            return true;
        }
    }
    return false;
}


/// Check string of prior weights
std::pair<bool, Vec3> checkPriorWeightsString
        (
                const std::string &sWeights
        ) {
    std::pair<bool, Vec3> val(true, Vec3::Zero());
    std::vector<std::string> vec_str;
    stl::split(sWeights, ';', vec_str);
    if (vec_str.size() != 3) {
        OPENMVG_LOG_ERROR << "Missing ';' character in prior weights";
        val.first = false;
    }
    // Check that all weight values are valid numbers
    for (size_t i = 0; i < vec_str.size(); ++i) {
        double readvalue = 0.0;
        std::stringstream ss;
        ss.str(vec_str[i]);
        if (!(ss >> readvalue)) {
            OPENMVG_LOG_ERROR << "Used an invalid not a number character in local frame origin";
            val.first = false;
        }
        val.second[i] = readvalue;
    }
    return val;
}

extern "C"
JNIEXPORT void JNICALL
Java_io_github_takusan23_androidopenmvgandviewer_MainActivity_openMvg_1SfMInit_1ImageListing(
        JNIEnv *env, jobject thiz, jstring input_dir, jstring matches_dir,
        jstring camera_file_params) {
    const char *input_dir_c = env->GetStringUTFChars(input_dir, nullptr);
    const char *matches_dir_c = env->GetStringUTFChars(matches_dir, nullptr);
    const char *camera_file_params_c = env->GetStringUTFChars(camera_file_params, nullptr);

    std::string sKmatrix;
    std::pair<bool, Vec3> prior_w_info(false, Vec3());
    std::string sPriorWeights = "1.0;1.0;1.0";
    double width = -1, height = -1, focal = -1, ppx = -1, ppy = -1;
    bool b_Group_camera_model = true;
    int i_GPS_XYZ_method = 0;
    int i_User_camera_model = PINHOLE_CAMERA_RADIAL3;
    double focal_pixels = -1.0;
    const bool b_Use_pose_prior = false;

    const EINTRINSIC e_User_camera_model = EINTRINSIC(i_User_camera_model);

    if (!stlplus::folder_exists(input_dir_c)) {
        OPENMVG_LOG_ERROR << "The input directory doesn't exist";
        return;
    }

    if (!stlplus::folder_exists(matches_dir_c)) {
        if (!stlplus::folder_create(matches_dir_c)) {
            OPENMVG_LOG_ERROR << "Cannot create output directory";
            return;
        }
    }

    if (sKmatrix.size() > 0 &&
        !checkIntrinsicStringValidity(sKmatrix, focal, ppx, ppy)) {
        OPENMVG_LOG_ERROR << "Invalid K matrix input";
        return;
    }

    if (sKmatrix.size() > 0 && focal_pixels != -1.0) {
        OPENMVG_LOG_ERROR << "Cannot combine -f and -k options";
        return;
    }

    std::vector<Datasheet> vec_database;
    if (true) {
        if (!parseDatabase(camera_file_params_c, vec_database)) {
            OPENMVG_LOG_ERROR
            << "Invalid input database: " << camera_file_params_c
            << ", please specify a valid file.";
            return;
        }
    }

    // Check if prior weights are given
    if (b_Use_pose_prior) {
        prior_w_info = checkPriorWeightsString(sPriorWeights);
    }

    std::vector<std::string> vec_image = stlplus::folder_files(input_dir_c);
    std::sort(vec_image.begin(), vec_image.end());

    // Configure an empty scene with Views and their corresponding cameras
    SfM_Data sfm_data;
    sfm_data.s_root_path = input_dir_c; // Setup main image root_path
    Views &views = sfm_data.views;
    Intrinsics &intrinsics = sfm_data.intrinsics;

    system::LoggerProgress my_progress_bar(vec_image.size(), "- Listing images -");
    std::ostringstream error_report_stream;
    for (std::vector<std::string>::const_iterator iter_image = vec_image.begin();
         iter_image != vec_image.end();
         ++iter_image, ++my_progress_bar) {
        // Read meta data to fill camera parameter (w,h,focal,ppx,ppy) fields.
        width = height = ppx = ppy = focal = -1.0;

        const std::string sImageFilename = stlplus::create_filespec(input_dir_c, *iter_image);
        const std::string sImFilenamePart = stlplus::filename_part(sImageFilename);

        // Test if the image format is supported:
        if (openMVG::image::GetFormat(sImageFilename.c_str()) == openMVG::image::Unknown) {
            error_report_stream
                    << sImFilenamePart << ": Unkown image file format." << "\n";
            continue; // image cannot be opened
        }

        if (sImFilenamePart.find("mask.png") != std::string::npos
            || sImFilenamePart.find("_mask.png") != std::string::npos) {
            error_report_stream
                    << sImFilenamePart << " is a mask image" << "\n";
            continue;
        }

        ImageHeader imgHeader;
        if (!openMVG::image::ReadImageHeader(sImageFilename.c_str(), &imgHeader))
            continue; // image cannot be read

        width = imgHeader.width;
        height = imgHeader.height;
        ppx = width / 2.0;
        ppy = height / 2.0;


        // Consider the case where the focal is provided manually
        if (sKmatrix.size() > 0) // Known user calibration K matrix
        {
            if (!checkIntrinsicStringValidity(sKmatrix, focal, ppx, ppy))
                focal = -1.0;
        } else // User provided focal length value
        if (focal_pixels != -1)
            focal = focal_pixels;

        // If not manually provided or wrongly provided
        if (focal == -1) {
            Exif_IO_EasyExif exifReader;
            exifReader.open(sImageFilename);

            const bool bHaveValidExifMetadata =
                    exifReader.doesHaveExifInfo()
                    && !exifReader.getModel().empty()
                    && !exifReader.getBrand().empty();

            if (bHaveValidExifMetadata) // If image contains meta data
            {
                // Handle case where focal length is equal to 0
                if (exifReader.getFocal() == 0.0f) {
                    error_report_stream
                            << stlplus::basename_part(sImageFilename)
                            << ": Focal length is missing." << "\n";
                    focal = -1.0;
                } else
                    // Create the image entry in the list file
                {
                    const std::string sCamModel =
                            exifReader.getBrand() + " " + exifReader.getModel();

                    Datasheet datasheet;
                    if (getInfo(sCamModel, vec_database, datasheet)) {
                        // The camera model was found in the database so we can compute it's approximated focal length
                        const double ccdw = datasheet.sensorSize_;
                        focal = std::max(width, height) * exifReader.getFocal() / ccdw;
                    } else {
                        error_report_stream
                                << stlplus::basename_part(sImageFilename)
                                << "\" model \"" << sCamModel << "\" doesn't exist in the database"
                                << "\n"
                                << "Please consider add your camera model and sensor width in the database."
                                << "\n";
                    }
                }
            }
        }
        // Build intrinsic parameter related to the view
        std::shared_ptr<IntrinsicBase> intrinsic;

        if (focal > 0 && ppx > 0 && ppy > 0 && width > 0 && height > 0) {
            // Create the desired camera type
            switch (e_User_camera_model) {
                case PINHOLE_CAMERA:
                    intrinsic = std::make_shared<Pinhole_Intrinsic>
                            (width, height, focal, ppx, ppy);
                    break;
                case PINHOLE_CAMERA_RADIAL1:
                    intrinsic = std::make_shared<Pinhole_Intrinsic_Radial_K1>
                            (width, height, focal, ppx, ppy,
                             0.0); // setup no distortion as initial guess
                    break;
                case PINHOLE_CAMERA_RADIAL3:
                    intrinsic = std::make_shared<Pinhole_Intrinsic_Radial_K3>
                            (width, height, focal, ppx, ppy, 0.0, 0.0,
                             0.0);  // setup no distortion as initial guess
                    break;
                case PINHOLE_CAMERA_BROWN:
                    intrinsic = std::make_shared<Pinhole_Intrinsic_Brown_T2>
                            (width, height, focal, ppx, ppy, 0.0, 0.0, 0.0, 0.0,
                             0.0); // setup no distortion as initial guess
                    break;
                case PINHOLE_CAMERA_FISHEYE:
                    intrinsic = std::make_shared<Pinhole_Intrinsic_Fisheye>
                            (width, height, focal, ppx, ppy, 0.0, 0.0, 0.0,
                             0.0); // setup no distortion as initial guess
                    break;
                case CAMERA_SPHERICAL:
                    intrinsic = std::make_shared<Intrinsic_Spherical>
                            (width, height);
                    break;
                default:
                    OPENMVG_LOG_ERROR
                    << "Error: unknown camera model: " << (int) e_User_camera_model;
                    return;
            }
        }

        // Build the view corresponding to the image
        Vec3 pose_center;
        if (getGPS(sImageFilename, i_GPS_XYZ_method, pose_center) && b_Use_pose_prior) {
            ViewPriors v(*iter_image, views.size(), views.size(), views.size(), width, height);

            // Add intrinsic related to the image (if any)
            if (!intrinsic) {
                //Since the view have invalid intrinsic data
                // (export the view, with an invalid intrinsic field value)
                v.id_intrinsic = UndefinedIndexT;
            } else {
                // Add the defined intrinsic to the sfm_container
                intrinsics[v.id_intrinsic] = intrinsic;
            }

            v.b_use_pose_center_ = true;
            v.pose_center_ = pose_center;
            // prior weights
            if (prior_w_info.first == true) {
                v.center_weight_ = prior_w_info.second;
            }

            // Add the view to the sfm_container
            views[v.id_view] = std::make_shared<ViewPriors>(v);
        } else {
            View v(*iter_image, views.size(), views.size(), views.size(), width, height);

            // Add intrinsic related to the image (if any)
            if (!intrinsic) {
                //Since the view have invalid intrinsic data
                // (export the view, with an invalid intrinsic field value)
                v.id_intrinsic = UndefinedIndexT;
            } else {
                // Add the defined intrinsic to the sfm_container
                intrinsics[v.id_intrinsic] = intrinsic;
            }

            // Add the view to the sfm_container
            views[v.id_view] = std::make_shared<View>(v);
        }
    }

    // Display saved warning & error messages if any.
    if (!error_report_stream.str().empty()) {
        OPENMVG_LOG_WARNING
        << "Warning & Error messages:\n"
        << error_report_stream.str();
    }

    // Group camera that share common properties if desired (leads to more faster & stable BA).
    if (b_Group_camera_model) {
        GroupSharedIntrinsics(sfm_data);
    }

    // Store SfM_Data views & intrinsic data
    if (!Save(
            sfm_data,
            stlplus::create_filespec(matches_dir_c, "sfm_data.json").c_str(),
            ESfM_Data(VIEWS | INTRINSICS))) {
        return;
    }

    OPENMVG_LOG_INFO
    << "SfMInit_ImageListing report:\n"
    << "listed #File(s): " << vec_image.size() << "\n"
    << "usable #File(s) listed in sfm_data: " << sfm_data.GetViews().size() << "\n"
    << "usable #Intrinsic(s) listed in sfm_data: " << sfm_data.GetIntrinsics().size();

    env->ReleaseStringUTFChars(input_dir, input_dir_c);
    env->ReleaseStringUTFChars(matches_dir, matches_dir_c);
    env->ReleaseStringUTFChars(camera_file_params, camera_file_params_c);
}
```

#### Unknown type name 'Vec3'
なんか私が`ヘッダーファイル`をコピーするときに間違えたのか、`#include`の時のパスが本家とずれてしまった、、本家すいません  
例えばこの辺

```cpp
#include <Eigen/Dense>
#include <Eigen/SparseCore>
#include <Eigen/StdVector>
```

を

```cpp
#include <eigen3/Eigen/Dense>
#include <eigen3/Eigen/SparseCore>
#include <eigen3/Eigen/StdVector>
```

にしないとだめだった。コピーしてきたヘッダーファイルを書き換えなきゃで・・  
こことかも。

```cpp
#include "third_party/stlplus3/filesystemSimplified/file_system.hpp"
```

を

```cpp
#include "openMVG/third_party/stlplus3/filesystemSimplified/file_system.hpp"
```

とにかくなんか通らなかったら多分`ヘッダーファイル`の中の`#include`のパスがミスってる、コピーしたけど私の環境ではパスが異なるようだった、、、

```cpp
#include "cereal/cereal.hpp"
#include "cereal/details/util.hpp"
```

```cpp
#include "openMVG_dependencies/cereal/include/cereal/cereal.hpp"
#include "openMVG_dependencies/cereal/include/cereal/details/util.hpp"
```

まじで`Android Studio`が重い！！！

```cpp
#include <cereal/cereal.hpp>
```

↓

```cpp
#include <openMVG_dependencies/cereal/include/cereal/cereal.hpp>
```

がんばれ`Android Studio`のプロジェクト全体でテキストを置き換える機能！

![android_studio_text_replace](https://oekakityou.negitoro.dev/resize/ad1a56db-56de-441f-8e6e-eb312fa97615.png)

```cpp
#include "nonFree/sift/SIFT_describer.hpp"
```

↓

```cpp
#include "openMVG_dependencies/nonFree/sift/SIFT_describer.hpp"
```

↓

```cpp
#include <lemon/list_graph.h>
```

```cpp
#include <openMVG/third_party/lemon/lemon/list_graph.h>
```

#### Android NDK のバージョンを合わせる必要があった
分かんなくて`AI`に聞いた。

```plaintext
cmd.exe /C "cd . && C:\Users\takusan23\AppData\Local\Android\Sdk\ndk\28.2.13676358\toolchains\llvm\prebuilt\windows-x86_64\bin\clang++.exe --target=aarch64-none-linux-android24 --sysroot=C:/Users/takusan23/AppData/Local/Android/Sdk/ndk/28.2.13676358/toolchains/llvm/prebuilt/windows-x86_64/sysroot -fPIC -g -DANDROID -fdata-sections -ffunction-sections -funwind-tables -fstack-protector-strong -no-canonical-prefixes -D_FORTIFY_SOURCE=2 -Wformat -Werror=format-security   -fopenmp -static-openmp -fno-limit-debug-info  -static-libstdc++ -Wl,--build-id=sha1 -Wl,--no-rosegment -Wl,--no-undefined-version -Wl,--fatal-warnings -Wl,--no-undefined -Qunused-arguments -shared -Wl,-soname,libandroidopenmvgandviewer.so -o C:\Users\takusan23\Desktop\Dev\Android\AndroidOpenMvgAndViewer\app\build\intermediates\cxx\Debug\3g5l2f1d\obj\arm64-v8a\libandroidopenmvgandviewer.so @CMakeFiles\androidopenmvgandviewer.rsp  && cd ."

ld.lld: error: undefined symbol: std::__ndk1::__hash_memory(void const*, unsigned long)
>>> referenced by hash.h:344 (/opt/android-ndk-r30/toolchains/llvm/prebuilt/linux-x86_64/sysroot/usr/include/c++/v1/__functional/hash.h:344)
>>>               sfm_data_io_cereal.cpp.o:(cereal::OutputArchive<cereal::BinaryOutputArchive, 1u>::registerSharedPointer(void const*)) in archive C:/Users/takusan23/Desktop/Dev/Android/AndroidOpenMvgAndViewer/app/src/main/cpp/../jniLibs/arm64-v8a/libopenMVG_sfm.a
```

今回は`Android NDK r30`を使ったので、`build.gradle.kts`の`android { }`ブロックに`ndkVersion = "30.0.12345678"`を書き足します。

```kotlin
android {
    // openMVG をビルドした時に合わせる
    ndkVersion = "30.0.16248370"

    namespace = // イカ省略
}
```

#### ninja error
`AI`助けて。`ARM 32 ビット`さぼるとエラー出るらしい。`abiFilters`で`ARM 64 ビット`に絞っておくと幸せかも。  
（全部の`CPU アーキテクチャ`向けにビルドしろって話ではある）

```plaintext
ninja: error: 'C:/Users/takusan23/Desktop/Dev/Android/AndroidOpenMvgAndViewer/app/src/main/jniLibs/armeabi-v7a/libopenMVG_sfm.a', needed by 'C:/Users/takusan23/Desktop/Dev/Android/AndroidOpenMvgAndViewer/app/build/intermediates/cxx/Debug/ht5l563q/obj/armeabi-v7a/libandroidopenmvgandviewer.so', missing and no known rule to make it
```

## いい感じに UI を作る
さて`UI`を作るわけですが、必要なボタンとかはこのハズ

- 写真を選ぶボタン
- `openMVG`のカメラのスペック一覧を取り込むボタン（後述）
- 処理開始ボタン

`openMVG`では写真を撮影した時に使ったカメラ情報を渡す必要があります。  
https://github.com/openMVG/openMVG/blob/develop/src/openMVG/exif/sensor_width_database/sensor_width_camera_database.txt

どうやら、世の中にあるカメラのセンサーサイズとかをこのテキストファイルに書いてるっぽいです。  
写真についてる`EXIF`？からセンサーサイズを探して処理するっぽい。

で、で、えｄ、パソコンで`openMVG`を使う場合は、この`sensor_width_camera_database.txt`があるファイルパスを指定するだけで動くと思うのですが、  
`Android`では基本的には自由にファイルアクセスが出来ません。（権限を付与すれば別）  
なので、代わりにアプリが自由に読み書きできるフォルダに置いておく必要があります。そのためのボタン。  
写真も同様に、アプリが自由にアクセスできるフォルダへコピーします。

この自由にアクセスできるフォルダというのが、`Context#getDir`とか`Context#getExternalFilesDir`のことで、ここは言うまでもなく自分のアプリ専用なので、  
`Java`の`File()`クラスも使えるし、`C++`のファイルパスを指定した読み書きもできます。

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            AndroidOpenMvgAndViewerTheme {

                val context = LocalContext.current
                val scope = rememberCoroutineScope()

                val externalFilesDir = context.getExternalFilesDir(null)!!
                val cameraDataBaseFile = externalFilesDir.resolve(CAMERA_DATABASE_FILE_NAME)
                val inputPhotoFolder = externalFilesDir.resolve(INPUT_PHOTO_FOLDER_NAME).apply { mkdir() }
                val outputFolder = externalFilesDir.resolve(OUTPUT_FOLDER_NAME).apply { mkdir() }
                val matchesFolder = outputFolder.resolve(MATCHES_FOLDER_NAME).apply { mkdir() }
                val sfmDataJsonFile = matchesFolder.resolve(SFM_DATA_JSON_FILE_NAME)
                val pairsBinFile = matchesFolder.resolve(PAIRS_BIN_FILE_NAME)
                val putativeBinFile = matchesFolder.resolve(PUTATIVE_BIN_FILE_NAME)
                val matchesFBinFile = matchesFolder.resolve(MATCHES_F_BIN_FILE_NAME)
                val reconstructionSequentialFolder = outputFolder.resolve(RECONSTRUCTION_SEQUENTIAL_FOLDER_NAME).apply { mkdir() }

                // 写真を選んだら getExternalFilesDir へコピー
                val photoPicker = rememberLauncherForActivityResult(
                    contract = ActivityResultContracts.PickMultipleVisualMedia(),
                    onResult = { uriList ->
                        scope.launch(Dispatchers.IO) {
                            inputPhotoFolder.listFiles()?.forEach { it.delete() }
                            uriList.forEachIndexed { index, uri ->
                                context.contentResolver.openInputStream(uri)?.use { input ->
                                    inputPhotoFolder.resolve("photo_$index.jpg").outputStream().use { output ->
                                        input.copyTo(output)
                                    }
                                }
                            }
                        }
                    }
                )

                // sensor_width_camera_database.txt を選ぶ
                val filePicker = rememberLauncherForActivityResult(
                    contract = ActivityResultContracts.GetContent(),
                    onResult = { uri ->
                        uri ?: return@rememberLauncherForActivityResult
                        scope.launch(Dispatchers.IO) {
                            context.contentResolver.openInputStream(uri)?.use { input ->
                                cameraDataBaseFile.outputStream().use { output ->
                                    input.copyTo(output)
                                }
                            }
                        }
                    }
                )

                val currentFunctionName = remember { mutableStateOf<String?>(null) }
                fun process() {
                    scope.launch(Dispatchers.Default) {

                        matchesFolder.listFiles()?.forEach { it.delete() }
                        reconstructionSequentialFolder.listFiles()?.forEach { it.delete() }

                        // SfMInit_ImageListing を実行
                        currentFunctionName.value = "SfMInit_ImageListing"
                        openMvg_SfMInit_ImageListing(
                            inputDir = inputPhotoFolder.path,
                            matchesDir = matchesFolder.path,
                            cameraFileParams = cameraDataBaseFile.path
                        )

                        // ComputeFeatures を実行
                        currentFunctionName.value = "ComputeFeatures"
                        openMvg_ComputeFeatures(
                            sfmDataJson = sfmDataJsonFile.path,
                            matchesDir = matchesFolder.path
                        )

                        // PairGenerator を実行
                        currentFunctionName.value = "PairGenerator"
                        openMvg_PairGenerator(
                            sfmDataJson = sfmDataJsonFile.path,
                            pairsBin = pairsBinFile.path
                        )

                        // ComputeMatches を実行
                        currentFunctionName.value = "ComputeMatches"
                        openMvg_ComputeMatches(
                            sfmDataJson = sfmDataJsonFile.path,
                            pairsBin = pairsBinFile.path,
                            putativeBin = putativeBinFile.path
                        )

                        // GeometricFilter を実行
                        currentFunctionName.value = "GeometricFilter"
                        openMvg_GeometricFilter(
                            sfmDataJson = sfmDataJsonFile.path,
                            putativeBin = putativeBinFile.path,
                            matchesFBin = matchesFBinFile.path
                        )

                        // SfM を実行
                        currentFunctionName.value = "SfM"
                        openMvg_SfM(
                            sfmDataJson = sfmDataJsonFile.path,
                            matchesDir = matchesFolder.path,
                            outputDir = reconstructionSequentialFolder.path
                        )

                        currentFunctionName.value = null
                    }
                }

                MainScreen(
                    currentFunctionNameOrNull = currentFunctionName.value,
                    onCameraDataBaseClick = { filePicker.launch("text/plain") },
                    onOpenPhotoPicker = { photoPicker.launch(PickVisualMediaRequest(mediaType = ActivityResultContracts.PickVisualMedia.ImageOnly)) },
                    onStartProcessing = { process() }
                )
            }
        }
    }

    external fun openMvg_SfMInit_ImageListing(inputDir: String, matchesDir: String, cameraFileParams: String)

    external fun openMvg_ComputeFeatures(sfmDataJson: String, matchesDir: String)

    external fun openMvg_PairGenerator(sfmDataJson: String, pairsBin: String)

    external fun openMvg_ComputeMatches(sfmDataJson: String, pairsBin: String, putativeBin: String)

    external fun openMvg_GeometricFilter(sfmDataJson: String, putativeBin: String, matchesFBin: String)

    external fun openMvg_SfM(sfmDataJson: String, matchesDir: String, outputDir: String)

    init {
        System.loadLibrary("androidopenmvgandviewer") // cpp フォルダにある .cpp と同じにする、といいはず
    }

    companion object {
        private val INPUT_PHOTO_FOLDER_NAME = "input_photo"
        private val OUTPUT_FOLDER_NAME = "output"
        private val MATCHES_FOLDER_NAME = "matches"
        private val RECONSTRUCTION_SEQUENTIAL_FOLDER_NAME = "reconstruction_sequential"
        private val CAMERA_DATABASE_FILE_NAME = "sensor_width_camera_database.txt"
        private val SFM_DATA_JSON_FILE_NAME = "sfm_data.json"
        private val PAIRS_BIN_FILE_NAME = "pairs.bin"
        private val PUTATIVE_BIN_FILE_NAME = "putative.bin"
        private val MATCHES_F_BIN_FILE_NAME = "matches.f.bin"
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
private fun MainScreen(
    currentFunctionNameOrNull: String?,
    onCameraDataBaseClick: () -> Unit,
    onOpenPhotoPicker: () -> Unit,
    onStartProcessing: () -> Unit
) {
    Scaffold(
        topBar = {
            TopAppBar(title = { Text(stringResource(R.string.app_name)) })
        }
    ) { innerPadding ->
        Column(modifier = Modifier.padding(innerPadding)) {
            Button(onClick = onCameraDataBaseClick) {
                Text("sensor_width_camera_database.txt を選ぶ")
            }
            Button(onClick = onOpenPhotoPicker) {
                Text("写真を選ぶ （選びなおす）")
            }
            if (currentFunctionNameOrNull != null) {
                CircularProgressIndicator()
                Text("実行中 $currentFunctionNameOrNull")
            } else {
                Button(onClick = onStartProcessing) {
                    Text("処理を始める")
                }
            }
        }
    }
}
```

先述の通り、カメラのセンサーサイズとかがまとまってる`テキストファイル`をまずは選ぶ必要があります。  
ここからダウンロードできます：  
https://github.com/openMVG/openMVG/blob/master/src/openMVG/exif/sensor_width_camera_database.txt

それから、写真を選ぶ必要があります。  
今回はサンプルの写真を使うことにします。このサンプルで使われているカメラのイメージサイズとかは↑にすでに記載されているため、画像を選ぶだけでよいです。  
https://github.com/openMVG/ImageDataset_SceauxCastle

二つ終わったら、`処理を始める`を押すことが出来ます。押すと`openMVG`が`ポイントクラウド`を作ってくれます。  
保存先ですが、`/sdcard/Android/data/<アプリのパッケージ名>/files/reconstruction_sequential`の中の`cloud_and_poses.ply`がそれになります！

![reconstruction_sequential_folder](https://oekakityou.negitoro.dev/resize/b7e9aba5-070d-4585-86b1-0acb188ff9a8.png)

`X-plore`なら`Shizuku`が持つ特権？を使い`Android/data`フォルダを見ることが出来ますが、ほかのファイルマネージャーからは見えなくなってしまったので、  
`Android Studio`の`Device File Explorer`で見るといいかも？

## Blender とかで見れます！
ぼんやりお城が見えると思います。

![blender_ply_view](https://oekakityou.negitoro.dev/resize/9a21c5af-f8f1-4a65-a71e-857115fd02be.png)

# おまけ スマホでポイントクラウドを表示してみる
スマホで↑のような`ポイントクラウド`が見れると嬉しいですよね！？  
というわけで`AI`に聞いてみましたが、案外簡単に`OpenGL ES`とかで描画できそうで最後やってみます。

## 時代は WebGPU
`OpenGL ES`はエラーが分かりにくいですね！！！  
そんなあなたに`WebGPU`です！え！？それは`ブラウザ`の技術だろって？

`Android`アプリ開発で使えるように移植された`WebGPU`があります！！。前やりました。  
https://takusan.negitoro.dev/posts/android_webgpu_opengles_alternative/

今回はこれで`ポイントクラウド`を描画、もとい`3D`描画をやります。といっても↑の記事との差は`3D`なので奥行きが出たくらいなので詳しい話は↑に譲ります！！  
もう記事書くの疲れた

## WebGPU で 3D 描画してみる
ライブラリを入れてください。めんどいのでバージョンカタログに書かずにそのまま書きます。

```kotlin
implementation("androidx.webgpu:webgpu:1.0.0-alpha06")
```

次に描画している箇所です。もう全部貼ります。  
半分くらいは`AI`に聞きましたが、`WebGPU`は全然人間が書くことが出来る`API`なので半分くらいは自分でも書いてます。というか前やったし。

一点、今回は`3D`なので頂点が奥行きありになるのと、`WebGPU`の`Z座標`は`0`から`1`の範囲になります。  
これが`OpenGL ES`と異なるので、`Android`の最初からある`Matrix`クラスで`変換行列`作るわけですが、`WebGPU`で使いたい行列になりません！  
`Z座標`が`-1`から`1`なのを、`0`から`1`に変換する必要があります。それくらい。

```kotlin
/**
 * WebGPU で 3D 描画する
 *
 * @param vertexArray 描画する頂点配列
 */
@Composable
fun WebGpuRenderer(
    modifier: Modifier = Modifier,
    vertexArray: FloatArray
) {
    // 操作できるようにする
    val angleX = remember { mutableFloatStateOf(0f) }
    val angleY = remember { mutableFloatStateOf(0f) }
    val scale = remember { mutableFloatStateOf(1f) }

    AndroidExternalSurface(
        modifier = modifier
            .fillMaxSize()
            .transformable(
                state = rememberTransformableState { zoomChange, offsetChange, _ ->
                    scale.floatValue *= zoomChange
                    angleX.floatValue += offsetChange.y
                    angleY.floatValue += offsetChange.x
                }
            )
    ) {
        // This block is called when the surface is created or resized.
        onSurface { surface, width, height ->
            // Run the rendering logic on a background thread.
            withContext(Dispatchers.Default) {
                // Create and remember a WebGpuRenderer instance.
                val renderer = WebGpuRenderer(
                    width = width,
                    height = height,
                    vertexArray = vertexArray
                )
                try {
                    // Initialize the renderer with the surface
                    renderer.init(surface, width, height)
                    // Render a frame.
                    while (true) {
                        yield()
                        renderer.render(
                            angleX = angleX.floatValue,
                            angleY = angleY.floatValue,
                            angleZ = 0f,
                            scale = scale.floatValue
                        )
                    }
                } finally {
                    // Clean up resources when the surface is destroyed.
                    renderer.cleanup()
                }
            }
        }
    }
}

private class WebGpuRenderer(
    private val width: Int,
    private val height: Int,
    private val vertexArray: FloatArray
) {
    private lateinit var webGpu: WebGpu
    private lateinit var renderPipeline: GPURenderPipeline

    private lateinit var vertexBuffer: GPUBuffer
    private lateinit var transformMatrixBuffer: GPUBuffer
    private lateinit var bindGroup: GPUBindGroup

    // Inside WebGpuRenderer class
    suspend fun init(surface: Surface, width: Int, height: Int) {
        // 1. Create Instance & Device
        webGpu = createWebGpu(surface)
        val device = webGpu.device

        // 2. Setup Pipeline (compile shaders)
        initPipeline(device)

        // 3. Configure the Surface
        webGpu.webgpuSurface.configure(
            GPUSurfaceConfiguration(
                device,
                width,
                height,
                TextureFormat.RGBA8Unorm,
            )
        )
    }

    // Inside WebGpuRenderer class
    private fun initPipeline(device: GPUDevice) {

        // Create Shader Module
        val shaderModule = device.createShaderModule(
            GPUShaderModuleDescriptor(shaderSourceWGSL = GPUShaderSourceWGSL(SHADER_CODE))
        )

        // Create Render Pipeline
        renderPipeline = device.createRenderPipeline(
            GPURenderPipelineDescriptor(
                vertex = GPUVertexState(
                    module = shaderModule,
                    buffers = arrayOf(
                        GPUVertexBufferLayout(
                            arrayStride = 12,
                            attributes = arrayOf(
                                GPUVertexAttribute(
                                    shaderLocation = 0,
                                    offset = 0,
                                    format = VertexFormat.Float32x3
                                )
                            )
                        )
                    )
                ),
                fragment = GPUFragmentState(
                    module = shaderModule,
                    targets = arrayOf(GPUColorTargetState(TextureFormat.RGBA8Unorm))
                ),
                primitive = GPUPrimitiveState(PrimitiveTopology.PointList)
            )
        )

        vertexBuffer = device.createBuffer(descriptor = GPUBufferDescriptor(size = (vertexArray.size * 4).toLong(), usage = BufferUsage.Vertex or BufferUsage.CopyDst))
        transformMatrixBuffer = device.createBuffer(descriptor = GPUBufferDescriptor(size = (16 * 4).toLong(), usage = BufferUsage.Uniform or BufferUsage.CopyDst))
        device.queue.writeBuffer(vertexBuffer, 0, vertexArray.toByteBuffer())
        bindGroup = device.createBindGroup(
            descriptor = GPUBindGroupDescriptor(
                layout = renderPipeline.getBindGroupLayout(0),
                entries = arrayOf(
                    GPUBindGroupEntry(
                        binding = 0,
                        buffer = transformMatrixBuffer
                    )
                )
            )
        )
    }

    // Inside WebGpuRenderer class
    fun render(
        angleX: Float,
        angleY: Float,
        angleZ: Float,
        scale: Float
    ) {
        if (!::webGpu.isInitialized) {
            return
        }

        val gpu = webGpu

        // 変換行列を適当に用意
        val transformMatrix = FloatArray(16)
        Matrix.setIdentityM(transformMatrix, 0)

        // アスペクト比を直す
        if (width < height) {
            val scale = (height / width.toFloat())
            Matrix.scaleM(transformMatrix, 0, scale, 1f, 1f)
        } else {
            val scale = (width / height.toFloat())
            Matrix.scaleM(transformMatrix, 0, 1f, scale, 1f)
        }

        // いい感じに小さくして、呼び出し元のジェスチャーに合わせて回転させるなど
        Matrix.scaleM(transformMatrix, 0, scale, scale, scale)
        Matrix.rotateM(transformMatrix, 0, angleX, 1f, 0f, 0f)
        Matrix.rotateM(transformMatrix, 0, angleY, 0f, 1f, 0f)
        Matrix.rotateM(transformMatrix, 0, angleZ, 0f, 0f, 1f)

        // OpenGL ES と WebGPU とでは Z 座標の範囲が異なる（-1~1 と 0~1）ため、
        // ここで 4x4 行列を掛け算して WebGPU 座標として使えるように直す
        val resultMatrix = FloatArray(16)
        Matrix.multiplyMM(resultMatrix, 0, GLES_TO_WEBGPU_Z_ORDER_TRANSFORM_MATRIX, 0, transformMatrix, 0)

        // GPU に転送
        webGpu.device.queue.writeBuffer(transformMatrixBuffer, 0, resultMatrix.toByteBuffer())

        // 1. Get the next available texture from the screen
        val surfaceTexture = gpu.webgpuSurface.getCurrentTexture()

        // 2. Create a command encoder
        val commandEncoder = gpu.device.createCommandEncoder()

        // 3. Begin a render pass (clearing the screen to blue)
        val renderPass = commandEncoder.beginRenderPass(
            GPURenderPassDescriptor(
                colorAttachments = arrayOf(
                    GPURenderPassColorAttachment(
                        clearValue = GPUColor(0.0, 0.0, 0.0, 1.0),
                        view = surfaceTexture.texture.createView(),
                        loadOp = LoadOp.Clear,
                        storeOp = StoreOp.Store,
                    )
                )
            )
        )

        // 4. Draw
        renderPass.setPipeline(renderPipeline)
        renderPass.setBindGroup(0, bindGroup)
        renderPass.setVertexBuffer(0, vertexBuffer)
        renderPass.draw(vertexArray.size / 3)  // Each vertex has 3 components (x, y, z)
        renderPass.end()

        // 5. Submit and Present
        gpu.device.queue.submit(arrayOf(commandEncoder.finish()))
        gpu.webgpuSurface.present()
    }

    // Inside WebGpuRenderer class
    fun cleanup() {
        if (::webGpu.isInitialized) {
            webGpu.close()
        }
    }

    private fun FloatArray.toByteBuffer(): ByteBuffer {
        val bufferSize = this.size * Float.SIZE_BYTES
        val byteBuffer = ByteBuffer.allocateDirect(bufferSize)
            .order(ByteOrder.nativeOrder())
            .also { byteBuffer -> byteBuffer.asFloatBuffer().put(this).rewind() }
        return byteBuffer
    }

    companion object {

        private val GLES_TO_WEBGPU_Z_ORDER_TRANSFORM_MATRIX = floatArrayOf(
            1f, 0f, 0f, 0f,
            0f, 1f, 0f, 0f,
            0f, 0f, 0.5f, 0f,
            0f, 0f, 0.5f, 1f
        )

        private const val SHADER_CODE = """
@group(0) @binding(0) var<uniform> mvp: mat4x4<f32>;

@vertex fn vs(@location(0) pos: vec3<f32>) -> @builtin(position) vec4<f32> {
  return mvp * vec4<f32>(pos, 1.0);
}

@fragment fn fs(@builtin(position) fragPos: vec4<f32>) -> @location(0) vec4<f32> {
  // return vec4<f32>(fract(fragPos.xy * 0.01), 0.5, 1.0);
  return vec4f(1.0, 1.0, 1.0, 1.0);
}
        """

    }
}
```

## ply ファイルから頂点配列を得る必要がある
ところで、`openMVG`が作った`ポイントクラウド`（`3D`も出るみたいなやつ）をパースして頂点を得るための`ply`パーサーが必要です！！！  
全然知らないので`AI`に聞いたらバイナリ形式らしい。テキストじゃないからつらいよ～  
ライブラリを探すか・・・・

！？！？？！  
そういえば世の中は`大エージェント型AI`らしいです。ゴールに向かって自分でファイルを作ったりプログラムを書いたりテストを書いたりするやつ。  
どうせ`GitHub Copilot`だって補完しか使わないのでクレジットが余ってます。おねがいするか～～

![github_copilot_credit](https://oekakityou.negitoro.dev/original/9a8dec19-755b-4aa2-a4b5-8af277cf1dda.png)

すいません`AI`が動いてるところのスクショを取り忘れました、

まじですぐ終わった。しかも動いてる。  
さすが`有料のAI`だな～って。自力で書いて困ったら`Gemini`の無料のやつに投げてたけど、有料なだけあるな～

自分で書いてないコードを張るのもあれな気がして、気になれば`GitHub`見てください。  
https://github.com/takusan23/AndroidOpenMvgAndViewer/blob/master/app/src/main/java/io/github/takusan23/androidopenmvgandviewer/PlyLittleEndianParser.kt

え？`AI`で作るのはズルだって？もしないなら`ライブラリ`を探しに行ってるから結局書かないやで :-(

## 完成
上のボタンを押してダウンロードしておいた`sensor_width_camera_database.txt`を選び、次に写真を選ぶボタンで写真を選んで、処理が終わったらポイントクラウドを表示するボタンを押した結果！  
表示されました！！！いい感じ！

![point_cloud_viewer](https://oekakityou.negitoro.dev/resize/0dd3de8f-6f78-4349-953b-8dd8098f3e6f.png)

![point_cloud_viewer](https://oekakityou.negitoro.dev/resize/e372aac2-f06d-4f3c-88d7-bf5e9064d69e.png)

# そーすこーど
もし手元でビルドする場合は、ビルド済みのライブラリの`.a`ファイルは`gitignore`されています。  
なので、ソースコードとは別にビルド済みの`.a`ファイルを`GitHub Release`からダウンロードして、展開したら`/app/src/main/jniLibs/arm64-v8a`に配置してください。

https://github.com/takusan23/AndroidOpenMvgAndViewer

![android_studio_file_tree](https://oekakityou.negitoro.dev/original/47864380-7118-404e-acb4-bbd9f65d5533.png)

# おまけ 自分の写真で作りたい
`sensor_width_camera_database.txt`にカメラのセンサーサイズ？の情報を追記する必要があります。  
やり方はこの辺が役に立ちそう？  
https://github.com/openMVG/openMVG/pull/2336

いじょうです！！！！！！！