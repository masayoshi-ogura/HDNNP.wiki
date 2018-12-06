[Reference] Installing QUIP and quippy  
======================================

_Latest HDNNP doesn't rquire quippy but just for reference_
***
### _Reference_  
*    [Github](https://libatoms.github.io/QUIP/install.html)  
  
### _Step-1. Preparation_  
i) Change Python version if necessary  
```html
   $ export PYTHONPATH=        [=> Reset PYTHONPATH for preventing unexpected influence]
   $ pyenv global 3.6.7        [=> in case target version is changed to 3.6.7]  
```  

ii) Pip install numpy and ase in case they haven't been installed yet  
```html  
   $ pip install numpy
   $ pip install ase
```  

### _Step-2. Get code from Github and build_
```html
    $ git clone --recursive https://github.com/libAtoms/QUIP.git
    $ export QUIP_ARCH=linux_x86_64_gfortran
    $ export QUIPPY_INSTALL_OPTS=--user
    $ cd QUIP                             [=> After moving to QUIP directory, make config]
    $ make config
     => Answer to each questions about settings. Usually, default settings <just return> is OK.  
    $ make
     => Start build
```  
  
### _Step-3. Install Quippy_
*    `$ make install-quippy`  
  => Install quippy  

### _Step-4. Confirm installatoin of quippy_  
```html  
   $ python
   >>> import quippy     [=> import quippy without error]  
```


