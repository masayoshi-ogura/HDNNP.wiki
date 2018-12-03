[ Installing Pyenv and Python ]  
===============================  
  
_Install Pyenv, Python on pyenv and necessary Python packages for HDNNP project_  
***
### _Reference_  
*    [Github pyenv](https://github.com/pyenv/pyenv-installer)
*    [Qiita](https://qiita.com/mogom625/items/b1b673f530a05ec6b423)  
  
### _Step-1. Install Pyenv_
  i) Reset PYTHONPATH for preventing unexpected influence of system-standard Python  
*    `$ export PYTHONPATH=`  
     => Above operation is not needed if it's already included in ~/.bashrc  
  
  ii) Launch pyenv installer from Github and update  
*    `$ curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash`  
     `$ pyenv update`  
  
  iii) Set ~/.bashrc
```html
       $ echo 'export PATH="$HOME/.pyenv/bin:$PATH"' >> ~/.bashrc
       $ echo 'eval "$(pyenv init -)"' >> ~/.bashrc
       $ echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bashrc
       $ source ~/.bashrc
       $ pyenv –v		  => Confirm pyenv version  

```  
=> Pyenv has been installed under hidden directory ~/.pyenv  
  
### _Step-2. Install Python on pyenv environment_
  i) Check installable version of Python
```html
       $ pyenv install –list
　         Available versions:
　　       2.1.3
           ...
```

  ii) Install selected version(s) of Python  
      Below example is in case of installing version 2.7.15 and 3.6.7  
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

  iii) Confirm installed version of python and active one  
       Active version is shown by <*> indicator  
```html
       $ pyenv versions
            * system (set by ~/.pyenv/version)	=> system (OS standard) version is active
              2.7.15
              3.6.7
```
  
  iv) Activate another version when necessary  
       Below example is changing active version to 3.6.7  
```html
       $ pyenv global 3.6.7
       $ pyenv versions				=> confirm active version
               system
               2.7.15
             * 3.6.7 (set by ~/.pyenv/version)
       $ pyenv which python3.6			=> confirm full path of Python 3.6.7
             ~/.pyenv/versions/3.6.7/bin/python3.6
```
  
### _Step-3. Install necessary Python packages by pip command_  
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
