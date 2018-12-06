[ Part I: HDNNP実行環境の構築 ]  
===============================  
  
_HDNNP実行環境構築に必要なPythonパッケージのインストール_  
***
### 参照  
*    [Github pyenv](https://github.com/pyenv/pyenv-installer)
*    [Qiita](https://qiita.com/mogom625/items/b1b673f530a05ec6b423)  
  
### _Step-1. Pyenvのインストール_
  i) GithubのPyenvインストーラを起動／実行し、最新版へのアップデートも実行  
```html  
    $ curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash  
    $ pyenv update  
```  
  ii) 必要な環境変数の.bashrcへの登録
```html
    $ echo 'export PATH="$HOME/.pyenv/bin:$PATH"' >> ~/.bashrc
    $ echo 'eval "$(pyenv init -)"' >> ~/.bashrc
    $ echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bashrc
    $ source ~/.bashrc
    $ pyenv –v		                    [=> Pyenvのバージョンを確認]  
```  
=> 以上でPyenvを隠しディレクトリ ~/.pyenv以下にインストール  
  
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
  
iii) Git clone または pull HDNNP  
* Git clone  
```html  
    $ git clone https://github.com/ogura-edu/HDNNP.git  
        (=> Create HDNNP directory)  
    $ cd HDNNP  
```  
* Or git pull if it's already cloned in past 
```html  
    $ cd HDNNP  
    $ git pull  
```  

iv) Build hdnnpy  
```html  
    $ pipenv install  
    $ which hdnnpy         [=> Confirm the existence of hdnnpy]  
```  
  
### (3-2) Manual install by Pip  
 Install necessary packages one by one manually by pip command.  And build hdnnpy.  
  
i) Install necessary packages  
```html
    $ pip install --upgrade pip   [=> Update pip to latest version if needed]
    $ pyenv rehash                [=> Rehash shims environment]
    $ pip install numpy           [=> Install arithmetic package]
    $ pip install matplotlib      [=> Install data plotting package]
    $ pip install chainer         [=> Install deep learining framework package]
    $ pip install mpi4py          [=> Install message passing interface for parallel computing]
    $ pip install setuptools      [=> Install package management tools]
    $ pip install phonopy         [=> Install phonon calculation package]
    $ pip install ase             [=> Install Atomic Simulation Environment]  
    $ pip install scikit-optimize [=> Install optimization library for minimizing black-box functions ]
```  
  
ii) Git clone or pull HDNNP  
* Git clone  
```html  
    $ git clone https://github.com/ogura-edu/HDNNP.git  
        (=> Create HDNNP directory)  
    $ cd HDNNP  
```  
* Or git pull if it's already cloned in past 
```html  
    $ cd HDNNP  
    $ git pull  
```  

iii) Build hdnnpy  
```html  
    $ pip install --editable  
    $ which hdnnpy             [=> Confirm the existence of hdnnpy]  
```  
  
### _Appendix_
1. Knowledge Base for trouble shooting  
(i) PYTHONPATH  
    PYTHONPATH is PATH for default Python system and it may affect installation of Pyhton module and so on.  
    If you encounter the error which seems to be caused by referring unexpected version of Python,  
    there is a possibility to be corrected by resetting PYTHONPATH.  
*    `$ export PYTHONPATH=`  
  
2. Quippy  
The latest HDNNP doesn't require quippy but just for reference.  
[How to install quippy](https://github.com/ogura-edu/HDNNP/wiki/Reference-Installing-QUIP-and-quippy)  