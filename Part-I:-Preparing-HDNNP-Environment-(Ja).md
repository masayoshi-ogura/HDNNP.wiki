[ Part I: HDNNP実行環境の構築 ]  
===============================  
  
_HDNNP実行環境構築に必要なPythonパッケージのインストール_  
***
  
### _Step-1. Pyenvのインストール_
*    参照  
    [Qiita：Pyenvのインストール](https://qiita.com/koooooo/items/b21d87ffe2b56d0c589b)  

  i) GithubからPyenvをインストールし、必要な環境変数を.bash_profileに登録  
```html  
    $ git clone https://github.com/pyenv/pyenv.git ~/.pyenv  
    $ echo 'export PYENV_ROOT="$HOME/.pyenv"'>>~/.bash_profile  
    $ echo 'export PATH="$PYENV_ROOT/bin:$PATH"'>>~/.bash_profile  
    $ echo 'eval "$(pyenv init -)"'>>~/.bash_profile  
    $ source ~/.bash_profile  
    $ pyenv –v		                    [=> PyenvにPATHが通っていることを確認]  
```  
=> 以上でPyenvが隠しディレクトリ ~/.pyenv以下にインストールされる  
  
### _Step-2. Pyenv仮想環境上にPythonのインストール_
  i) インストール可能なPythonのバージョンを確認
```html
    $ pyenv install –list  
　      Available versions:
　　    2.1.3
        ...
```

  ii) 選択したバージョンのPythonをインストール  
      下記例ではバージョン2.7.15と3.6.7の２つをインストール  
```html
    $ pyenv install 2.7.15
          Downloading Python-2.7.15.tar.xz...
        -> https://www.python.org/ftp/python/2.7.15/Python-2.7.15.tar.xz
        Installing Python-2.7.15...
        Installed Python-2.7.15 to ~/.pyenv/versions/2.7.15

    $ pyenv install 3.6.7
          Downloading Python-3.6.7.tar.xz...
        -> https://www.python.org/ftp/python/3.6.7/Python-3.6.7.tar.xz
        Installing Python-3.6.7...
        Installed Python-3.6.7 to ~/.pyenv/versions/3.6.7
```

  iii) インストールされたPythonのバージョンおよび現在アクティブなものを確認  
       現在アクティブなバージョンには<*>マークが表示される  
```html
    $ pyenv versions
         * system (set by ~/.pyenv/version)	[=> システム(OS標準)のバージョンがアクティブ]
           2.7.15
           3.6.7
```
  
  iv) 必要に応じアクティブなバージョンを切り替え  
       下記例ではバージョン3.6.7をアクティブ化  
```html
    $ pyenv global 3.6.7        [=> 3.6.7をアクティベート]
    $ pyenv versions				
           system
           2.7.15
         * 3.6.7 (set by ~/.pyenv/version)
    $ pyenv which python3.6	[=> Python 3.6.7のフルパスを確認]
```
  
### _Step-3. 必要なPythonパッケージをインストールし、hdnnpyをビルド_  
必要なパッケージのインストール方法には下記の２種類があり、そのうち(3-1)がより簡易のため推奨  

### (3-1) Pipenvによるインストール（推奨）  
 Pipfileの情報に基づいてPipenvにより自動的に必要なパッケージをインストール。  
 そのPipenv環境上でhdnnpyをビルド。  
*    参照  
    [Pipenvについて](https://pipenv-ja.readthedocs.io/ja/translate-ja/)  
    [Pipenvの環境変数](https://pipenv-ja.readthedocs.io/ja/translate-ja/advanced.html#configuration-with-environment-variables)
  
i) Pipenvのインストール  
```html
    $ pip install --upgrade pip  [=> 必要に応じPipを最新版にアップデート]
    $ pip install pipenv         [=> Pipenvをインストール]  
```  
ii) 関連ある環境変数を.bashrcに登録  
```html  
    $ echo 'export PIPENV_VENV_IN_PROJECT=1' >> ~/.bashrc  
    $ echo 'export PIPENV_MAX_DEPTH=100' >> ~/.bashrc
    $ source ~/.bashrc
```  
 => 1つ目は仮想環境の実態を作成する場所としてpipenvのルートディレクトリ直下の.venv/を指定  
    2つ目はpipenvのルートディレクトリから何階層下までを仮想環境管轄対象とするかの値として100(事実上全て)を指定  
  
iii) HDNNPリポジトリをGit clone または Git pull  
* 未だHDNNPをcloneしていなければGit cloneを実行  
```html  
    $ git clone https://github.com/ogura-edu/HDNNP.git  
        (=> HDNNPディレクトリが生成される)  
    $ cd HDNNP  
```  
* 過去にHDNNPをclone済みであればgit pullを実行し最新版を取り込み 
```html  
    $ cd HDNNP  
    $ git pull  
```  

iv) hdnnpyをビルド  
```html  
    $ pipenv install --dev  
```  
  
v) Pipenv管理環境に移行  
Pipenv shellアクティブ化または'pipenv run'使用によりPipenv管理環境を有効化  
(v-1) Pipenv shellアクティブ化  
```html  
    [user@muse HDNNP]$ pipenv shell               [=> shellをアクティブ化]  
    (HDNNP) [user@muse HDNNP]$                    [=> 冒頭に環境名"(HDNNP)"が表示される]   
```  
=> Pipenvシェルがアクティブ化され、以降のオペレーションはシェルが終了するまでpipenv管理下となる。  
シェルがアクティブの間、コマンドプロンプトの冒頭に環境名（例："(HDNNP)"）が表示される  
カレントディレクトリはpipenvルートディレクトリ（pipfileが存在）に移動。  
```html  
    (HDNNP) [user@muse HDNNP]$ which hdnnpy       [=> hdnnpyがビルドされ存在していることを確認]  
```  
シェルを終了するには'exit'コマンドを入力  
```html  
    (HDNNP) [user@muse HDNNP]$ exit  
    exit  
    [user@muse HDNNP]$  
```  
(v-2) 'pipenv run'によるpipenv管理環境の有効化  
実行するコマンドの前に都度'pipenv run'を付加することでpipenv管理環境にて実行  
実行例：  
```html  
    [user@muse HDNNP]$ pipenv run which hdnnpy    [=> pipenv管理環境にて'which hdnnpy'を実行]  
```  
  
### (3-2) Pipによるマニュアルインストール  
 Pipコマンドにより必要なパッケージをマニュアルで１つずつインストールし、hdnnpyをビルド  
  
i) 必要なパッケージのインストール  
```html
    $ pip install --upgrade pip   [=> 必要に応じPipを最新版にアップデート]
    $ pyenv rehash                [=> shims関連の環境を更新]
    $ pip install ase             [=> Atomic Simulation Environmentのインストール]  
    $ pip install chainer         [=> 深層学習フレームワークのインストール]
    $ pip install matplotlib      [=> データグラフ化パッケージのインストール]
    $ pip install mpi4py          [=> 並列計算向けMessage Passing Interfaceのインストール]
    $ pip install numpy           [=> 数値演算パッケージのインストール]
    $ pip install pyyaml          [=> YAML対応パッケージのインストール]
    $ pip install scikit-learn    [=> Python向け機械学習ライブラリパッケージのインストール]
    $ pip install scipy           [=> 高機能数値演算パッケージのインストール]
    $ pip install tqdm            [=> プログレスバー表示ツールのインストール]
    $ pip install traitlets       [=> Pythonクラス機能強化フレームワークパッケージのインストール]
```  
  
ii) HDNNPリポジトリをGit clone または Git pull  
* 未だHDNNPをcloneしていなければGit cloneを実行  
```html  
    $ git clone https://github.com/ogura-edu/HDNNP.git  
        (=> HDNNPディレクトリが生成される)  
    $ cd HDNNP  
```  
* 過去にHDNNPをclone済みであればgit pullを実行し最新版を取り込み 
```html  
    $ cd HDNNP  
    $ git pull  
```  

iv) hdnnpyをビルド  
```html  
    $ pip install --editable  
    $ which hdnnpy         [=> hdnnpyがビルドされ存在していることを確認]  
```  
  
### 補足
1. トラブルシューティング用Knowledge Base  
(i) PYTHONPATH  
    通常PYTHONPATHにはシステムデフォルトのPythonへのパスが設定されており、新たなPythonのインストール時などに影響を及ぼす場合あり。もし想定外のバージョンのPythonが参照されたことによるエラーに遭遇した場合は、このPYTHONPATHをリセットすることでエラー回避が出来る可能性あり。  
*    `$ export PYTHONPATH=`  
  
2. Quippy  
最新版のHDNNPではquippyパッケージは不要となったが、参考のためquippyのインストール方法を記載  
[How to install quippy](https://github.com/ogura-edu/HDNNP/wiki/Reference-:-Installing-QUIP-and-quippy)  