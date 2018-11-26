１．PYTHON仮想環境pyenvおよびPYTHONのインストール方法

（１）pyenvのインストール
　下記WEBを参考にユーザディレクトリにpyenvをインストール
　　https://github.com/pyenv/pyenv-installer
　　https://qiita.com/mogom625/items/b1b673f530a05ec6b423

　i)システム標準搭載のPYTHONにリンクされないようにPATH外し
　　$ export PYTHONPATH=

  ii)GitHubからpyenvインストーラ起動＆update
　　$ curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash
　　$ pyenv update

　iii)bashrcに設定書込みおよび実行
　　$ echo 'export PATH="$HOME/.pyenv/bin:$PATH"' >> ~/.bashrc
　　$ echo 'eval "$(pyenv init -)"' >> ~/.bashrc
　　$ echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bashrc
　　$ source ~/.bashrc	-> bashrcの実行
　　$ pyenv –v		-> インストールされたpyenvのバージョン確認
　　pyenv 1.2.8
　　-> 以上でpyenvがユーザ下の隠しディレクトリ/.pyenv以下にインストールされる。

（２）pyenv上にPYTHONをインストール
　i)インストールできるPYTHONのバージョン確認
　　$ pyenv install –list
　　　Available versions:
　　　2.1.3
　　　．．．

　ii)選択したバージョンのPYTHONをインストール（下記例では2.7.15および3.6.7）
　　$ pyenv install 2.7.15
　　Downloading Python-2.7.15.tar.xz...
　　-> https://www.python.org/ftp/python/2.7.15/Python-2.7.15.tar.xz
　　Installing Python-2.7.15...
　　Installed Python-2.7.15 to <ユーザ>/.pyenv/versions/2.7.15

　　$ pyenv install 3.6.7
　　Downloading Python-3.6.7.tar.xz...
　　-> https://www.python.org/ftp/python/3.6.7/Python-3.6.7.tar.xz
　　Installing Python-3.6.7...
　　Installed Python-3.6.7 to <ユーザ>/.pyenv/versions/3.6.7
　　
　　-> 以上でPYTHON 2.7.15および3.6.7が/.pyenvの下にインストールされる。

　iii)インストールされているPYTHONバージョンおよびアクティブのものを確認
　　　（アクティブなものに「*」が付く）
　　$ pyenv versions
　　* system (set by <ユーザ>/.pyenv/version)	-> system：OS標準のPYTHON
　　　2.7.15
　　　3.6.7

　iv)PYTHON仮想環境の切り替え（下記例ではバージョン3.6.7に切り替え）
　　$ pyenv global 3.6.7	　-> globalコマンドでバージョン3.6.7への切り替え指示
　　$ pyenv versions	　-> インストール済みおよびアクティブなバージョン確認
　　　system
　　　2.7.15
　　* 3.6.7 (set by <ユーザ>/.pyenv/version)
　　$ pyenv which python3.6　-> python3.6.7のロケーション（フルパス）確認
　　<ユーザ>/.pyenv/versions/3.6.7/bin/python3.6

２．pipコマンドによる各パッケージのインストール
　　$ pyenv rehash　　　　-> shims更新に伴う情報更新

　　$ pip install --upgrade pip　　-> pipを最新版にアップデート(必要に応じ)
　　Collecting pip
　　Using cached https://files.pythonhosted.org/packages/...
　　Installing collected packages: pip
　　Found existing installation: pip 10.0.1
　　　Uninstalling pip-10.0.1:
　　 　Successfully uninstalled pip-10.0.1
　　Successfully installed pip-18.1

　　$ pip install numpy		-> numpyのインストール
　　Collecting numpy
　　　Downloading https://files.pythonhosted.org/packages/...
　　　　100% |████████████████████████████████| 13.9MB 5.6MB/s
　　Installing collected packages: numpy
　　Successfully installed numpy-1.15.4

　　$ pip install matplotlib	-> matplotlibのインストール
　　Collecting matplotlib
　　　Downloading https://files.pythonhosted.org/packages/...
　　　　100% |████████████████████████████████| 12.9MB 5.7MB/s
　　Collecting python-dateutil>=2.1 (from matplotlib)
　　Using cached https://files.pythonhosted.org/packages/...
　　Collecting pyparsing!=2.0.4,!=2.1.2,!=2.1.6,>=2.0.1 (from matplotlib)
　　Using cached https://files.pythonhosted.org/packages/...
　　-（途中省略）-
　　Installing collected packages: six, python-dateutil, pyparsing, cycler, kiwisolver, matplotlib
　　Successfully installed cycler-0.10.0 kiwisolver-1.0.1 matplotlib-3.0.2 pyparsing-2.3.0 ...

　　$ pip install chainer	-> chainerのインストール
　　Collecting chainer
　　　Downloading https://files.pythonhosted.org/packages/...
　　　　100% |████████████████████████████████| 512kB 10.3MB/s
　　Collecting filelock (from chainer)
　　　Downloading https://files.pythonhosted.org/packages/...
　　-（途中省略）-
　　Installing collected packages: filelock, protobuf, chainer
　　　Running setup.py install for chainer ... done
　　Successfully installed chainer-5.0.0 filelock-3.0.10 protobuf-3.6.1

　　$ pip install mpi4py　	-> mpi4pyのインストール
　　Collecting mpi4py
　　　Downloading https://files.pythonhosted.org/packages/...
　　 　100% |████████████████████████████████| 1.4MB 19.9MB/s
　　Installing collected packages: mpi4py
　　Running setup.py install for mpi4py ... done
　　Successfully installed mpi4py-3.0.0

　　$ pip install setuptools　　　-> setuptoolsのインストール
　　Requirement already satisfied: setuptools in ./.pyenv/versions/3.6.7/lib/...

　　$ pip install phonopy	-> phonopyのインストール
　　Collecting phonopy
　　　Downloading https://files.pythonhosted.org/packages/...
　　　 100% |████████████████████████████████| 6.6MB 11.4MB/s
　　Requirement already satisfied: numpy in ./.pyenv/versions/3.6.7/lib/...
　　Collecting PyYAML (from phonopy)
　　-（途中省略）-
　　Installing collected packages: PyYAML, h5py, phonopy
　　　Running setup.py install for PyYAML ... done
　　　Running setup.py install for phonopy ... done
　　Successfully installed PyYAML-3.13 h5py-2.8.0 phonopy-1.13.2.107

　　$ pip install ase		-> aseのインストール
　　Collecting ase
　　　Downloading https://files.pythonhosted.org/packages/...
　　　 100% |████████████████████████████████| 1.8MB 10.6MB/s
　　Collecting scipy (from ase)
　　　Downloading https://files.pythonhosted.org/packages/...
　　 　100% |████████████████████████████████| 31.2MB 3.7MB/s
　　-（途中省略）-
　　Collecting MarkupSafe>=0.23 (from Jinja2>=2.10->flask->ase)
　　　Downloading https://files.pythonhosted.org/packages/...
　　Installing collected packages: scipy, click, Werkzeug, MarkupSafe, Jinja2, itsdangerous, flask, ase
　　Successfully installed Jinja2-2.10 MarkupSafe-1.1.0 Werkzeug-0.14.1 ase-3.17.0 click-7.0 ...

　　$ pip install scikit-optimize	-> scikit-optimizeのインストール
　　Collecting scikit-optimize
　　　Downloading https://files.pythonhosted.org/packages/...
　　   100% |████████████████████████████████| 81kB 7.6MB/s
　　Requirement already satisfied: numpy in ./.pyenv/versions/3.6.7/lib/...
　　Requirement already satisfied: scipy>=0.14.0 in ./.pyenv/versions/3.6.7/lib/...
　　Collecting scikit-learn>=0.19.1 (from scikit-optimize)
　　　Downloading https://files.pythonhosted.org/packages/...
　　　 100% |████████████████████████████████| 5.3MB 8.3MB/s
　　Installing collected packages: scikit-learn, scikit-optimize
　　Successfully installed scikit-learn-0.20.0 scikit-optimize-0.5.2
