# インストール方法

ここではプロジェクトコードのインストール方法を説明する。将来の研究室の学生が見てもわかるようにできるだけ細かく説明する。アプリ版を使用したい場合は、[リリース](https://github.com/kosen-junlab/2024-sichiribe/releases/tag/v0.1.8) からダウンロードしてほしい。

## 前提条件

- [Git](https://git-scm.com) がインストール済み
- Python の バージョン 3.9 以上、 3.12 以下 がインストールされていること。

## インストール

```bash
# ソースコードのダウンロード
git clone https://github.com/EbinaKai/sichiribe.git
cd sichiribe

# venv で仮想環境を作成
python3 -m venv env

# 仮想環境の有効化
source ./env/bin/activate

# ライブラリのインストール
python3 -m pip install --upgrade pip
pip install -r requirements.txt
```

## 計算ライブラリ について

このプロジェクトでは、7セグメントディスプレイの数字の推論処理の部分にニューラルネットワークを用いているため、計算ライブラリとして [**Tensorflow**](https://www.tensorflow.org/?hl=ja) または [**ONNX**](https://onnx.ai) をインストールする必要がある。

多くのプラットフォームに対応している **ONNX**  を推奨する。このライブラリは、再学習などはできないが、サイズが小さい。

**Tensorflow** はサイズが 1GB ほどある。軽量版の **Tensorflow Lite (tflite-runtime)** というライブラリが、Edgeデバイス用として Linux の `x86_64` アーキテクチャ用にだけ、公式からのビルドが提供されている。もし使用している場合は **tflite-runtime** をインストールしても動作する。

> [!TIP]
> もしも対応していないプラットフォームで **Tensorflow Lite** を使いたい場合は、自分でビルドするという方法もある。
> 詳細は [こちら](https://github.com/EbinaKai/Sichiribe/wiki/How-to-build-tflite%E2%80%90runtime) を参考にしてほしい。

### ONNX をインストールする場合

デフォルトでインストールされている（ [requirementes.txt](https://github.com/EbinaKai/Sichiribe/blob/main/requirements.txt) に記載されている）ので、追加でインストールする必要はない。アンインストールした場合は以下のコマンドで再インストールできる。

```bash
pip install onnxruntime
```

### フルバージョンの Tensorflow をインストールする場合

```bash
pip install tensorflow==2.17.0
```

> [!NOTE]
> MacOSで Python 3.11 以前のバージョンを使用している場合、Metal API を利用した GPU アクセラレーションには追加のライブラリが必要になる。
> もしもモデルの学習を考えているならば、以下のライブラリを追加でインストールすると良い。なくても動く。
> ```
> pip install tensorflow-metal
> ```

### Tensorflow Lite をインストールする場合

```bash
pip install tflite-runtime
```

## モデルの用意

先ほどダウンロードしたソースコードには学習済モデルは含まれていないので、追加でダウンロードして適切なディレクトリ（`./model`）に設置する必要がある。

**ONNX** と **Tensorflow** 、軽量版の **Tensorflow Lite** では使われるモデルが異なる（**ONNX** は `.onnx` で、**Tensorflow** は `.keras` 、 **Tensorflow Lite** は `.tflite`）。そのため、先程インストールしたライブラリに合わせてダウンロードするモデルを選択する必要がある。

> [!TIP]
> 厳密には Tensorflow は Tensorflow-Lite を含むので動かすことは可能だが、精度が落ちる事があるため `.keras` モデルを使用している。  

### **ONNX** を使用する場合

```bash
mkdir -p model
curl -L -o model/model_100x100.onnx https://github.com/EbinaKai/Sichiribe/releases/download/v0.1.6/model_100x100.onnx
```

### フルバージョンの Tensorflow を使用する場合

```bash
mkdir -p model
curl -L -o model/model_100x100.keras https://github.com/EbinaKai/Sichiribe/releases/download/v0.1.1/model_100x100.keras
```

### Tensorflow Lite を使用する場合

```bash
mkdir -p model
curl -L -o model/model_100x100.tflite https://github.com/EbinaKai/Sichiribe/releases/download/v0.1.2/model_100x100.tflite
```

以上。