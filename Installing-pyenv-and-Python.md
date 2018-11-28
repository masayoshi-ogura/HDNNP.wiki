[ Installing Pyenv and Python ] 
1. Install Pyenv
    Reference
       https://github.com/pyenv/pyenv-installer
       https://qiita.com/mogom625/items/b1b673f530a05ec6b423

  i) Reset PYTHONPATH for avoiding unexpected impact by system-standard Python
       $ export PYTHONPATH=
       => Above operation is not needed if it's already included in ~/.bashrc

  ii) Launch pyenv installer from Github and update
       $ curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash
       $ pyenv update

  iii) Set ~/.bashrc
       $ echo 'export PATH="$HOME/.pyenv/bin:$PATH"' >> ~/.bashrc
       $ echo 'eval "$(pyenv init -)"' >> ~/.bashrc
       $ echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bashrc
       $ source ~/.bashrc
       $ pyenv –v		  => Confirm pyenv version 
             pyenv 1.2.8
       => Pyenv has been installed under hidden directory ~/.pyenv

2. Install Python on pyenv environment
  i) Check installable version of Python
       $ pyenv install –list
　         Available versions:
　　       2.1.3
           ...

  ii) Install selected version(s) of Python
      Below example is in case of installing version 2.7.15 and 3.6.7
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

  iii) Confirm installed version of python and active one
       Active version is shown by <*> indicator
       $ pyenv versions
            * system (set by ~/.pyenv/version)	=> system (OS standard) version is active
              2.7.15
              3.6.7

  iv) Activate another version when necessary
       Below example is changing active version to 3.6.7
       $ pyenv global 3.6.7
       $ pyenv versions				=> confirm active version
               system
               2.7.15
             * 3.6.7 (set by ~/.pyenv/version)
       $ pyenv which python3.6			=> confirm full path of Python 3.6.7
             ~/.pyenv/versions/3.6.7/bin/python3.6

3. Install necessary packages by pip command
  i) Rehash shims environment
       $ pyenv rehash

  ii) Update pip if pip is not latest version
       $ pip install --upgrade pip
            Collecting pip
            Using cached https://files.pythonhosted.org/packages/...
            Installing collected packages: pip
            Found existing installation: pip 10.0.1
               Uninstalling pip-10.0.1:
               Successfully uninstalled pip-10.0.1
            Successfully installed pip-18.1

  iii) Insatll numpy
       $ pip install numpy
     　　Collecting numpy
　　     　Downloading https://files.pythonhosted.org/packages/...
　　　     　100% |████████████████████████████████| 13.9MB 5.6MB/s
　　     Installing collected packages: numpy
　　     Successfully installed numpy-1.15.4

  iv) Install matplotlib
       $ pip install matplotlib
     　　Collecting matplotlib
　     　　Downloading https://files.pythonhosted.org/packages/...
　　     　　100% |████████████████████████████████| 12.9MB 5.7MB/s
　　     Collecting python-dateutil>=2.1 (from matplotlib)
　　     Using cached https://files.pythonhosted.org/packages/...
         -- (skip) --
     　　Installing collected packages: six, python-dateutil, pyparsing, cycler, kiwisolver, matplotlib
　     　Successfully installed cycler-0.10.0 kiwisolver-1.0.1 matplotlib-3.0.2 pyparsing-2.3.0 ...

  v) Install chainer
       $ pip install chainer
     　　Collecting chainer
　     　　Downloading https://files.pythonhosted.org/packages/...
　　     　　100% |████████████████████████████████| 512kB 10.3MB/s
　     　Collecting filelock (from chainer)
　　     　Downloading https://files.pythonhosted.org/packages/...
         -- (skip) --
     　　Installing collected packages: filelock, protobuf, chainer
　     　　Running setup.py install for chainer ... done
　　     Successfully installed chainer-5.0.0 filelock-3.0.10 protobuf-3.6.1

  vi) Install mpi4py
       $ pip install mpi4py
     　　Collecting mpi4py
　     　　Downloading https://files.pythonhosted.org/packages/...
　　      　100% |████████████████████████████████| 1.4MB 19.9MB/s
　     　Installing collected packages: mpi4py
　　     Running setup.py install for mpi4py ... done
　　     Successfully installed mpi4py-3.0.0

  vii) Install setuptools
       $ pip install setuptools
     　　Requirement already satisfied: setuptools in ./.pyenv/versions/3.6.7/lib/...

  viii) Install phonopy
       $ pip install phonopy
            Collecting phonopy
                Downloading https://files.pythonhosted.org/packages/...
                 100% |████████████████████████████████| 6.6MB 11.4MB/s
            Requirement already satisfied: numpy in ./.pyenv/versions/3.6.7/lib/...
            Collecting PyYAML (from phonopy)
            -- (skip) --
            Installing collected packages: PyYAML, h5py, phonopy
               Running setup.py install for PyYAML ... done
               Running setup.py install for phonopy ... done
            Successfully installed PyYAML-3.13 h5py-2.8.0 phonopy-1.13.2.107

  ix) Install ase
       $ pip install ase
            Collecting ase
                Downloading https://files.pythonhosted.org/packages/...
                 100% |████████████████████████████████| 1.8MB 10.6MB/s
            Collecting scipy (from ase)
                Downloading https://files.pythonhosted.org/packages/...
                 100% |████████████████████████████████| 31.2MB 3.7MB/s
            -- (skip) --
            Collecting MarkupSafe>=0.23 (from Jinja2>=2.10->flask->ase)
                Downloading https://files.pythonhosted.org/packages/...
            Installing collected packages: scipy, click, Werkzeug, MarkupSafe, Jinja2, itsdangerous, flask, ase
            Successfully installed Jinja2-2.10 MarkupSafe-1.1.0 Werkzeug-0.14.1 ase-3.17.0 click-7.0 ...

  x) Install scikit-optimize
　　$ pip install scikit-optimize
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

