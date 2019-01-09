[Part II: Running hdnnpy]   
============================  
### _hdnnpy has 3 running mode : Train & Predict & Convert_  
  
## 1. Train  
_[Train a HDNNP to optimize energies and/or forces]_  
### _Step-1. Pre-processing: Prepare XYZ file_  
HDNNP training application supports only .xyz file format. Prepare .xyz file by using following conversion tool from OUTCAR file of VASP to .xyz format file, or any .xyz file converted from output file of some DFT calculation program.  
  
 i) Put or copy OUTCAR file in some directory  

 ii) in that directory, run outcar2xyz script  
*   `$ outcar2xyz [PREFIX] [OUTCAR file] [XYZ file]`  
   => 3 parameters are mandatory  
      [PREFIX] : type name like as Crystal, Dimer, Surface, etc  
      [OUTCAR file] : OUTCAR file name (input data)  
      [XYZ file] : XYZ file name (output data)  
      Example: `$ outcar2xyz Crystal ./OUTCAR GaN.xyz`  

### _Step-2. Edit training_config.py_  
*  Copy “training_config.py” under /HDNNP/examples directory to adequate directory (Or just use it).  
  Edit necessary configuration according to your running purpose and environment. At least, following configuration should be given. Other configuration are optional and can be used default.  
  
```html
   * c.DatasetConfig.parameters  
      =>Parameters are used for the specified descriptor dataset of symmetry functions.  
        Set as Dict{key:List[Tuple(parameters)]} by type1 [Rc], type2 [Rc, eta, Rs], type4 [Rc, eta, lambda, zeta]
         ex.) ={'type1':[(5.0,),], 'type2':[(5.0, 0.01, 2.0),], 'type4':[(5.0, 0.01, -1, 1),]}

   * c.ModelConfig.layers
      =>Structure of a neural network constituting HDNNP. Set as List[Tuple(Int(# of nodes), Str(activation function))].
        Activation function of the last layer must be "identity".
         ex.) =[(90, 'tanh'), (90, 'tanh'), (1, 'identity'),]

   * c.TrainingConfig.data_file
      =>Path to a xyz format data file prepared by above Step-1. 
         ex.) ='./data/GaN.xyz'  

   * c.TrainingConfig.batch_size
      =>Number of data within each batch
         ex.) =100

   * c.TrainingConfig.epoch
      =>Maximum number of training loops
         ex.) =100

   * c.TrainingConfig.order
      =>Order of differentiation used for calculation of descriptor & property datasets and HDNNP training. 
         0: energy, 1: force, for interatomic potential
         ex.) =1

   * c.TrainingConfig.loss_function
      =>Name of loss function and parameters of it. Set as Tuple(Str(name), Dict{parameters}).
         ex.) =('mix', {'mixing_beta': 0.5})
                *mixing_beta determines the loss weight by beta : (1-beta)*Energy_loss + beta*Force_loss

   * c.TrainingConfig.interval
      =>Length of interval of training epochs used for checking metrics value
         ex.) =10

   * c.TrainingConfig.patients
      =>Counts to let `chainer.training.triggers.EarlyStoppingTrigger` be patient
         ex.) =5
```  
  
### _Step-3. Run hdnnpy train_  
* At the directory which training_config.py exists, run hdnnpy train.  
   `$ hdnnpy train`  
  => After finishing training, "output" directory is created  
  
## 2. Predict  
_[Predict energies and/or forces for atomic structures using trained HDNNP]_  
### _Step-1. Edit prediction_config.py_  
*  Copy “prediction_config.py” under /HDNNP/examples directory to adequate directory (Or just use it).  
  Edit necessary configuration according to your running purpose and environment. At least, following configuration should be given. Other configuration are optional and can be used default.  
  
```html
   * c.PredictionConfig.data_file
      =>Path to xyz format data file used for HDNNP prediction. 
         ex.) ='./data/GaN.xyz'  

   * c.PredictionConfig.order 
      =>Order of differentiation used for calculation of descriptor & property datasets and HDNNP prediction. 
         0: energy, 1: force, for interatomic potential
         ex.) =0
```  
  
### _Step-2. Run hdnnpy predict_  
* At the directory which prediction_config.py exists, run hdnnpy predict.  
   `$ hdnnpy predict`  
  
## 3. Convert  
_[Convert output file of training to specific format file]_  
* Currently, only "lammps" format as the potential file for HDNNP-LAMMPS program is supported.  
### _Step-1. Run hdnnpy convert_  
* At the directory which includes training output directory, run hdnnpy convert.  Config file is not referred.  
   `$ hdnnpy convert`  
  
## 4. Appendix  
### 1. Run as batch job_  
* If you want to run hadnnpy and so on as batch job, make the job script for each server and submit.  
  (Caution) Pipenv shell doesn't work well for batch job, so adding 'pipenv run' to each run command is needed in job script as follows when pipenv environmental is used.  
  
* Example of job script for 24 core parallel computing on MUSE (SGE job)  
```html
    #!/bin/zsh
    #$ -cwd
    #$ -V -S /bin/bash
    #$ -N HDNNP
    #$ -j yes
    #$ -q all.q
    #$ -pe x24 24

    pipenv run mpirun -np 24 hdnnpy train     [=> 'pipenv run' is added]
```  
  

