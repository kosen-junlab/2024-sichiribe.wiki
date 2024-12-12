# GUI アプリのビルド方法

私は、このプロジェクトの引き継ぎを考えて、プログラムを GUI化 及び Exe化（アプリ化）することを目指した。  

GUIを構築するためのフレームワークには比較的ネイティブアプリに近いデザインに出力される **PySide** を用いた。

次にExe化のためのライブラリだが、最初は非常に有名な、**[Pyintaller](https://pyinstaller.org/en/stable/)** を使用しよう考えた。しかしこれは、Pythonのファイルをただバンドル化しただけで、以下のような欠点があった。

- 実行速度が遅い
- アプリサイズが肥大化する
- ウイルスアプリと認識される可能性がある

そのため、今回は **[Nuitka](https://nuitka.net)** というライブラリを用いることにした。  
このライブラリは、Pythonファイルを一度C言語でコンパイルし直すため、オーバーヘッドが少なく、実行速度が早いという特徴がある。唯一の欠点はビルドに時間がかかるというぐらいだ。

## アプリサイズの圧縮

アプリ化にあたって、サイズを可能な限り小さくすることを試みた。 なぜなら、すべてのライブラリを含んだアプリバイナリのサイズが 2GB ほどになったからだ。

### PySide6 について

サイズが大きいライブラリの一つが、GUI用のライブラリの **PySide6** だった。必要な機能だけを含む **PySide6_Essentials** に切り替えることで、サイズが 約1/2 になった。もしも、GUIのアプリをアップデートする際に、 **PySide6_Essentials** では足りない場合は、フルバージョンをインストールし直してほしい。

### Tensorflow について

アプリサイズの圧縮において一番の問題は **Tensorflow** だった。ライブラリのフルサイズが1GBを超える。アプリ内では推論機能のみを用い、学習は行わないため、どうにか不要な機能を取り除きたい。  

まず、使用する学習済モデルを `.keras` から `.tflite` 形式に変換し、`tensorflow lite` を用いることで、モデルサイズを1/3ほどに圧縮できた。

しかし、問題はライブラリ自体が 1GB を超えることだった。軽量（数MB）で推論機能のみが含まれる **tflite-runtime** は、エッジデバイス向けに linux 向け（x86_64のみ）のビルドしか配布されていない。その他のプラットフォーム用には自分でビルドする必要があった。  

しかし、クロスプラットフォームでアプリを用意するにあたって、複数アーキテクチャでビルドし直すのは手間なので **ONNX** を使用することにした。 **tflite-runtime** よりはサイズが大きい（数十MB）ので、もしも **tflite-runtime** を用いたい場合は自分でビルドしてほしい。ちなみにモデルサイズは同程度である。

**tflite-runtime** のビルドについて、詳しくは [こちら](https://github.com/EbinaKai/Sichiribe/wiki/How-to-build-tflite%E2%80%90runtime) を参照のこと。

## アプリのビルド

次にアプリのビルドに移る。ビルドする前に、プログラムが必要なすべての依存関係と学習済みモデルを認識し、実行可能かどうかを確認すること。  

Nuitkaを使ってビルドするには以下のライブラリが必要なのでインストールする。  

```bash
pip install nuitka zstandard imageio
```

プラットフォームによって必要な引数が若干違うので、各自の環境に合わせて実行すること。

### MacOS

```zsh
cp -f app.py Sichiribe.py
export LDFLAGS="-L/opt/homebrew/opt/gettext/lib -lintl"
export CPPFLAGS="-I/opt/homebrew/opt/gettext/include"
python -m nuitka \
    --remove-output \
    --enable-plugins=pyside6 \
    --include-module=matplotlib.backends.backend_qt5agg \
    --nofollow-import-to=tensorflow \
    --include-data-dir=./model=model \
    --include-data-dir=./gui/images=gui/images \
    --macos-create-app-bundle \
    --macos-app-name=Sichiribe \
    --macos-app-icon=res/Sichiribe_icon.png \
    --macos-app-protected-resource="NSCameraUsageDescription:Camera access" \
    Sichiribe.py
rm Sichiribe.py
```

> [!NOTE]
> ビルド時に `gettext` ライブラリへのリンクが見つからないとか言われたから homebrew でインストールしたパスを環境変数として追加した。  
> 私の環境固有のものかもしれないが、一応載せておく。

### Windows

```powershell
cp -f app.py Sichiribe.py
python -m nuitka \
    --onefile \
    --standalone \
    --show-progress \
    --product-name=Sichiribe \
    --enable-plugins=pyside6 \
    --include-module=matplotlib.backends.backend_qt5agg \
    --nofollow-import-to=tensorflow \
    --include-data-dir=./model=model \
    --include-data-dir=./gui/images=gui/images/splash_image.png \
    --windows-icon-from-ico=res/Sichiribe_icon.png \
    Sichiribe.py
rm Sichiribe.py
```

### Linux

```bash
cp -f app.py Sichiribe.py
python -m nuitka \
    --onefile \
    --standalone \
    --show-progress \
    --product-name=Sichiribe \
    --enable-plugins=pyside6 \
    --include-module=matplotlib.backends.backend_qt5agg \
    --nofollow-import-to=tensorflow \
    --include-data-dir=./model=model \
    --include-data-dir=./gui/images=gui/images/splash_image.png \
    --linux-icon=res/Sichiribe_icon.png \
    Sichiribe.py
rm Sichiribe.py
```

以上。
