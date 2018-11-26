[Reference] Installing QUIP and quippy 
# Latest HDNNP doesn't rquire quippy but just for reference
Reference: https://libatoms.github.io/QUIP/install.html

1. Preparation
 Change pyenv to necessary Python version
   $ export PYTHONPATH=
   $ pyenv global 3.6.7          -> in case target is 3.6.7

 Pip install numpy and ase in case they haven't been installed yet
   $ pip install numpy
   $ pip install ase

2. Get code from Github and build
   $ git clone --recursive https://github.com/libAtoms/QUIP.git
   Initialized empty Git repository in /home/okugawa/QUIP/.git/
   remote: Enumerating objects: 1018, done.
   remote: Counting objects: 100% (1018/1018), done.
   remote: Compressing objects: 100% (294/294), done.
   remote: Total 78100 (delta 865), reused 820 (delta 696), pack-reused 77082
   Receiving objects: 100% (78100/78100), 108.17 MiB | 2.44 MiB/s, done.
   Resolving deltas: 100% (66361/66361), done.
   -- (skip) --
   Receiving objects: 100% (13663/13663), 10.05 MiB | 135 KiB/s, done.
   Resolving deltas: 100% (8336/8336), done.
   Submodule path 'src/fox': checked out '1eef7392bb08e9e53f2ec420faef32cd744854b9'

   $ export QUIP_ARCH=linux_x86_64_gfortran
   $ export QUIPPY_INSTALL_OPTS=--user
   $ cd QUIP                                                          -> move to QUIP directory
   $ make config
   -> Answer to each questions about settings. Usually, default settings <just return> is OK.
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

   $ make
   -> Start build  
   Using QUIP_ARCH=linux_x86_64_gfortran, MODULES=libAtoms Potentials Utils Programs .. 
   cp Makefile.fox src/fox/Makefile.QUIP
   make -C src/fox -I/home/<user>/QUIP -I/home/<user>/QUIP/arch ...
   make[1]: Entering directory `/home/<user>/QUIP/src/fox'
   if [ -e arch.make ]; then make distclean; fi  && rm -rf objs.linux_x86_64_gfortran && ...
   make[2]: Entering directory `/home/<user>/QUIP/src/fox'
   if test -d wkml; then (cd wkml; make VPATH=/wkml clean) fi
   make[3]: Entering directory `/home/okugawa/QUIP/src/fox/wkml'
   rm -f *.  *. libFoX_wkml.
   -- (skip) --
   make[1]: Leaving directory `/home/<user>/QUIP/build/linux_x86_64_gfortran'
   rm /home/<user>/QUIP/build/linux_x86_64_gfortran/Makefile

   $ make install-quippy
   -> Install quippy
   Using QUIP_ARCH=linux_x86_64_gfortran, MODULES=libAtoms Potentials Utils Programs ...
   rm -f /home/<user>/QUIP/build/linux_x86_64_gfortran/Makefile
   cp /home/<user>/QUIP/src/libAtoms/Makefile ...
   make -C /home/<user>/QUIP/build/linux_x86_64_gfortran ...
   make[1]: Entering directory `/home/<user>/QUIP/build/linux_x86_64_gfortran'
   -- (skip) --
   customize UnixCCompiler
   make[1]: Leaving directory `/home/<user>/QUIP/quippy'

   $ python
   >>> import quippy     -> import quippy without error

