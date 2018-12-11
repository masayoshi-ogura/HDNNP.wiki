[Part II: Running hdnnpy]   
============================  
  
## 1. Train
### _Step-1. Create XYZ file from VASP OUTCAR file_  
 i) Put or copy OUTCAR file in some directory  

 ii) in that directory, run vasp2xyz script  
*   `$ vasp2xyz [PREFIX] [OUTCAR file] [XYZ file]`  
   => 3 parameters are mandatory  
      [PREFIX] : type name like as Crystal, Dimer, Surface, etc  
      [OUTCAR file] : OUTCAR file name (input data)  
      [XYZ file] : XYZ file name (output data)  
      Example: `$ vasp2xyz Crystal ./OUTCAR GaN.xyz`  

### _Step-2. Edit settings.py_  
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

### _Step-3. Run hdnnpy train_  
* At the directory which settings.py exists, run hdnnpy training.  
   `$ hdnnpy train`  
  => output directory and files are created  
  
## 2. Predict  
 (Not yet)    
  
## 3. Param-search  
 (Not yet)  
 
## 4. Sym-func  
 (Not yet)  
  
## 5. Appendix  
### 1. Run as batch job_  
* If you want to run hadnnpy and so on as batch job, make the job script for each server and submit.  
  (Caution) Pipenv shell doesn't work well for batch job, so adding 'pipenv run' to each run command is needed in job script as follows when pipenv environmental is used.  
  
* Example of job script for MUSE (SGE job)  
```html
    #!/bin/zsh
    #$ -cwd
    #$ -V -S /bin/bash
    #$ -N HDNNP
    #$ -j yes
    #$ -q all.q
    #$ -pe x24 24

    pipenv run mpirun -np 24 hdnnpy training     [=> 'pipenv run' is added]
```  
  

