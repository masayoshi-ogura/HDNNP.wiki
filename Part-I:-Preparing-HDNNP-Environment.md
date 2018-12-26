[ Part I: Preparing HDNNP Environment ]  
===============================  
  
_Install necessary Python packages for preparing HDNNP environment_  
***
  
### _Step-1. Install Pyenv_  
*    Reference  
    [Qiita: How to install Pyenv](https://qiita.com/koooooo/items/b21d87ffe2b56d0c589b)  
  
  i) Install Pyenv from Github and set related environmental variables in .bash_profile  
```html  
    $ git clone https://github.com/pyenv/pyenv.git ~/.pyenv  
    $ echo 'export PYENV_ROOT="$HOME/.pyenv"'>>~/.bash_profile  
    $ echo 'export PATH="$PYENV_ROOT/bin:$PATH"'>>~/.bash_profile  
    $ echo 'eval "$(pyenv init -)"'>>~/.bash_profile  
    $ source ~/.bash_profile  
    $ pyenv –v		                    [=> Confirm PATH to pyenv is active]  
```  
=> Pyenv has been installed under hidden directory ~/.pyenv  
  
### _Step-2. Install Python on pyenv_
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
         * system (set by ~/.pyenv/version)	[=> system (OS standard) version is active]
           2.7.15
           3.6.7
```
  
  iv) Activate another version when necessary  
       Below example is changing active version to 3.6.7  
```html
    $ pyenv global 3.6.7        [=> Activate 3.6.7]
    $ pyenv versions				
           system
           2.7.15
         * 3.6.7 (set by ~/.pyenv/version)
    $ pyenv which python3.6	[=> confirm full path of Python 3.6.7]
```
  
### _Step-3. Install necessary Python packages and build hdnnpy_  
There are 2 way of installing necessary Python packages. (3-1) is simpler and recommended way.  

### (3-1) Install by Pipenv  [Recommended]  
 Install necessary packages automatically by pipenv according to pipfile.  
 And build hdnnpy on pipenv environment.  
*    Reference  
    [About Pipenv](https://pipenv-ja.readthedocs.io/ja/translate-ja/)  
    [Environmental parameter of Pipenv](https://pipenv-ja.readthedocs.io/ja/translate-ja/advanced.html#configuration-with-environment-variables)
  
i) Install Pipenv  
```html
    $ pip install --upgrade pip  [=> Update pip to latest version if needed]
    $ pip install pipenv         [=> Install Pipenv]  
```  
ii) Set related environmental variables in .bashrc  
```html  
    $ echo 'export PIPENV_VENV_IN_PROJECT=1' >> ~/.bashrc  
    $ echo 'export PIPENV_MAX_DEPTH=100' >> ~/.bashrc
    $ source ~/.bashrc
```  
 => 1st one sets the buid location of actual environment under /(pipenv root directory)/.venv/  
    2nd one sets the number of layer which is controled by pipenv to "100" (= ~all layer)  
  
iii) Git clone or pull HDNNP  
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
    $ pipenv install --dev 
```  
  
v) Activate Pipenv control  
Activate Pipenv control by activating Pipenv shell or using 'pipenv run'  
  
(v-1) Activate Pipenv shell  
```html  
    [user@muse HDNNP]$ pipenv shell             [=> Activate shell]  
    (HDNNP) [user@muse HDNNP]$                  [=> "(HDNNP)" in top is environmental name]   
```  
=> Pipenv shell is activated and following operation is controled by pipenv until terminating shell.  
 During shell is activated, environmental name is shown in front of command prompt like as "(HDNNP)".  
 Current directory is moved to pipenv root directory (which includes pipfile).  
```html  
    (HDNNP) [user@muse HDNNP]$ which hdnnpy     [=> Confirm the existence of hdnnpy]  
```  
When you want to terminate pipenv shell mode, type 'exit'  
```html  
    (HDNNP) [user@muse HDNNP]$ exit  
    exit  
    [user@muse HDNNP]$
```  
  
(v-2) Use 'pipenv run'  
Use Pipenv control by adding 'pipenv run' in front of each command like as  
```html  
    [user@muse HDNNP]$ pipenv run which hdnnpy    [=> run 'which hdnnpy' under pipenv control]  
```  
  
### (3-2) Manual install by Pip  
 Install necessary packages one by one manually by pip command.  And build hdnnpy.  
  
i) Install necessary packages  
```html
    $ pip install --upgrade pip   [=> Update pip to latest version if needed]
    $ pyenv rehash                [=> Rehash shims environment]
    $ pip install ase             [=> Install Atomic Simulation Environment]  
    $ pip install chainer         [=> Install deep learining framework package]
    $ pip install matplotlib      [=> Install data plotting package]
    $ pip install mpi4py          [=> Install message passing interface for parallel computing]
    $ pip install numpy           [=> Install arithmetic package]
    $ pip install pyyaml          [=> Install YAML handling package]
    $ pip install scikit-learn    [=> Install machine learning library package for Python]
    $ pip install scipy           [=> Install advanced arithmetic package]
    $ pip install tqdm            [=> Install displaying progress-bar tool]
    $ pip install traitlets       [=> Install Python class empowered framework package]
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
[How to install quippy](https://github.com/ogura-edu/HDNNP/wiki/Reference-:-Installing-QUIP-and-quippy)  



  
