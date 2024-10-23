# tflite-runtime のビルド方法

詳しいことは [公式サイト](https://www.tensorflow.org/lite/guide/build_cmake_pip?hl=ja) を参照してほしい。

今回のビルド環境を以下に示す。

```bash
Hardware:

    Hardware Overview:

      Model Name: MacBook Pro
      Model Identifier: MacBookPro18,3
      Model Number: Z15J00224J/A
      Chip: Apple M1 Pro
      Total Number of Cores: 8 (6 performance and 2 efficiency)
      Memory: 16 GB
      System Firmware Version: 10151.101.3
      OS Loader Version: 10151.101.3
      Activation Lock Status: Enabled
```

**Tensorflow** 公式リポジトリからソースコードを持ってきて、ビルドを実行する。

ビルドには [**Bazel**](https://bazel.build/install?hl=ja) が必要なので事前にインストールすること。

```bash
cd ~
git clone https://github.com/tensorflow/tensorflow tensorflow-src
cd tensorflow-src

# ビルド環境を作成
python -m venv env 
source ./env/bin/activate
pip install --upgrade pip
pip install numpy wheel pybind11

# MacOS用にビルドを実行
CUSTOM_BAZEL_FLAGS=--macos_cpus=arm64 \
tensorflow/lite/tools/pip_package/build_pip_package_with_bazel.sh

# ビルド済みwhlパッケージを確認
ls ~/tensorflow-src/tensorflow/lite/tools/pip_package/gen/tflite_pip/python3/dist/*.whl
```

最終的に `*.whl` ファイルが生成されていればビルド成功だ。  
そのwhlパッケージをプロジェクトフォルダの直下に `externals` とかのフォルダを作成してその中にコピーする。`tflite-runtime.whl`などとリネームすると良い。プロジェクト環境にインストールするには以下のコマンドを実行する。

[venv で作成した仮想環境](https://github.com/EbinaKai/Sichiribe/wiki/How-to-Install#%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB) を有効化していること。

```python
mkdir lib
cp ~/tensorflow-src/tensorflow/lite/tools/pip_package/gen/tflite_pip/python3/dist/*.whl lib
pip install lib/*
```

以上。