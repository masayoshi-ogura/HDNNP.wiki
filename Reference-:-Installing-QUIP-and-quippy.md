[Reference] Installing QUIP and quippy  
======================================

_Latest HDNNP doesn't rquire quippy but just for reference_
***
### _Reference_  
*    [Github: QUIP install](https://libatoms.github.io/QUIP/install.html)  
  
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
        Initialized empty Git repository in /home/okugawa/QUIP/.git/
        remote: Enumerating objects: 1018, done.
        remote: Counting objects: 100% (1018/1018), done.
        -- (skip) --
        Resolving deltas: 100% (8336/8336), done.
        Submodule path 'src/fox': checked out '1eef7392bb08e9e53f2ec420faef32cd744854b9'
  
    $ export QUIP_ARCH=linux_x86_64_gfortran
    $ export QUIPPY_INSTALL_OPTS=--user
    $ cd QUIP                             [=> After moving to QUIP directory, make config]
    $ make config
     [=> Answer to each questions about settings. Usually, just return (using default) is OK]  
        BUILD OPTIONS
        =============
        Please enter the linking options for LAPACK and BLAS libraries:
           Default: -llapack -lblas
        Please enter any other extra linking options:
           Default: none
        Would you like to use makedep? [y/n]
           Default: y
        -- (skip) --
        Please enter directories where LMTO_TBE libraries are kept:
           Default: no LMTO_TBE present
 
    $ make                    [=> Start build]  
        Using QUIP_ARCH=linux_x86_64_gfortran, MODULES=libAtoms Potentials Utils Programs .. 
        cp Makefile.fox src/fox/Makefile.QUIP
        make -C src/fox -I/home/<user>/QUIP -I/home/<user>/QUIP/arch ...
        make[1]: Entering directory `/home/<user>/QUIP/src/fox'
        if [ -e arch.make ]; then make distclean; fi  && rm -rf objs.linux_x86_64_gfortran && ...
        make[2]: Entering directory `/home/<user>/QUIP/src/fox'
        if test -d wkml; then (cd wkml; make VPATH=/wkml clean) fi
        -- (skip) --
        make[1]: Leaving directory `/home/<user>/QUIP/build/linux_x86_64_gfortran'
        rm /home/<user>/QUIP/build/linux_x86_64_gfortran/Makefile
```  
  
### _Step-3. Install Quippy_
```html  
    $ make install-quippy     [=> Install quippy]  
        Using QUIP_ARCH=linux_x86_64_gfortran, MODULES=libAtoms Potentials Utils Programs ...
        rm -f /home/<user>/QUIP/build/linux_x86_64_gfortran/Makefile
        cp /home/<user>/QUIP/src/libAtoms/Makefile ...
        make -C /home/<user>/QUIP/build/linux_x86_64_gfortran ...
        make[1]: Entering directory `/home/<user>/QUIP/build/linux_x86_64_gfortran'
        -- (skip) --
        customize UnixCCompiler
        make[1]: Leaving directory `/home/<user>/QUIP/quippy'
```  
  
### _Step-4. Confirm installatoin of quippy_  
```html  
   $ python
   >>> import quippy     [=> import quippy without error]  
```


