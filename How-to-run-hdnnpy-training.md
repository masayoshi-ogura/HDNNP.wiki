[How to run hdnnpy training]   
============================  

### _Step-1. Preparation_  
i) Add following description into .bashrc in your home directory if it’s not yet  
*   `$ export PYTHONPATH=`  
    => Each server may have some specific PATH setting for PYTHON and it affects  
    running hdnnpy environment. So, it should be cleared at login to system.  

ii) Set Python environment on pyenv if needed  
*   `$ pyenv global 3.6.7`  
    => in case python environment should be changed to 3.6.7  

### _Step-2. Git clone or pull HDNNP repository and build executable hdnnpy script_  
 i) Git clone or pull  
*   `$ git clone https://github.com/ogura-edu/HDNNP.git`  
     => Create HDNNP directory  
   `$ cd HDNNP`  

  Or git pull if it’s already cloned in past  
*   `$ cd HDNNP`  
   `$ git pull`  

 ii) Build hdnnpy  
*   `$ pip install –editable`  
   => Build executable hdnnpy in some directory like as under ~/.pyenv/shims  
      You don’t need to know where hdnnpy exist because its PATH is set  

 iii) Confirm the completion of installation  
*   `$ which hdnnpy`  
   => Check the existence of hdnnpy for confirming installation is completed   

### _Step-3. Create xyz file from VASP OUTCAR file_  
 i) Put or copy OUTCAR file in some directory  

 ii) in that directory, run vasp2xyz script  
*   `$ vasp2xyz [PREFIX] [OUTCAR file] [XYZ file]`  
   => 3 parameters are mandatory  
      [PREFIX] : type name like as Crystal, Dimer, Surface, etc  
      [OUTCAR file] : OUTCAR file name (input data)  
      [XYZ file] : XYZ file name (output data)  
      Example: `$ vasp2xyz Crystal ./OUTCAR GaN.xyz`  

### _Step-4. Edit settings.py_  
*  Copy “settings.py” under /HDNNP/test directory to adequate directory (Or just use it).  
  Edit following part according to your running purpose and environment.  
  Values in comment line (started by “#”) is set by default. If you want to change it,  
  activate its line and modify the value.  

*   `Line 13: # stg.file.out_dir = 'output'`  
    => Default output directory name is ‘output’    

*   `Line 15: stg.dataset.xyz_file = 'data/GaN.xyz'`  
    => Modify 'data/GaN.xyz' to XYZ file folder&name which is created at above Step-3  

*   `Line 16: # stg.dataset.config = ['all']`  
    => Default ‘all’ means all of config_type included in XYZ file is (are) picked up automatically.  
      If you want to specify the config_type, activate this line and list the targeted config_type.   

*   `Line 17~56:`  
    => Modify each value according to your running purpose  

### _Step-5. Run hdnnpy training_  
* At the directory which settings.py exists, run hdnnpy training.  
   `$ hdnnpy training`  
  => output directory and files are created  

### _Appendix. Run vasp2xyz / hdnnpy by job script_  
* If you want to run vasp2xyz and/or hadnnpy as batch job, make the job script for each server and submit.  

* Example of job script for MUSE (SGE job)  
      `#!/bin/csh`  
      `#$ -cwd`  
      `#$ -V -S /bin/bash`  
      `#$ -N HDNNP-test`  
      `#$ -q all.q`  
      `#$ -pe smp 4`  
      `export PYTHONPATH=`      [ -> This is not needed if it's included in /.bashrc ]  
      `hdnnpy training`  
