[Part II: hdnnpyの実行方法]   
============================  
### _hdnnpyには３つの実行モード（Train/Predict/Convert）あり_  
  
## 1. 学習 (Train)  
_[エネルギー and/or 力を最適化するHDNNPの学習]_    
### _Step-1. 事前処理：XYZファイルの準備_  
HDNNP trainingアプリケーションは.xyzファイルフォーマットのみサポート。そのため下記のVASP出力のOUTCARファイルから.xyzフォーマットファイルへの変換ツールを使用して.xyzファイルを準備、もしくは何らかのDFT計算プログラムの出力ファイルから変換した.xyzファイルを準備。  
  
i) OUTCARファイルを任意のディレクトリにコピー（又はそのまま使用）  
  
ii) そのディレクトリにてoutcar2xyzスクリプトを実行  
*   `$ outcar2xyz [PREFIX] [OUTCAR file] [XYZ file]`  
   => 3つのパラメータが必須  
      [PREFIX] : 任意のタイプ名（例：Crystal, Dimer, Surface, etc）  
      [OUTCAR file] : OUTCARファイル名（入力データ）  
      [XYZ file] : XYZファイル名（出力データ）  
      実行例: `$ outcar2xyz Crystal ./OUTCAR GaN.xyz`  
  
### _Step-2. training_config.pyを編集_  
*  /HDNNP/examplesディレクトリ下の“training_config.py”ファイルを任意のディレクトリにコピー（又はそのまま使用）し、hdnnpyの使用目的や実行環境に合わせてパラメータを編集。少なくとも下記のパラメータは明記必要、その他のパラメータはオプションでデフォルトを使用可。  

```html
   * c.DatasetConfig.parameters  
      =>対象関数の特定の記述子集合体に使用されるパラメータセット。  
        Dict{key:List[Tuple(parameters)]}として設定され、type1 [Rc], type2 [Rc, eta, Rs], type4 [Rc, eta, lambda, zeta]の形式  
         例) ={'type1':[(5.0,),], 'type2':[(5.0, 0.01, 2.0),], 'type4':[(5.0, 0.01, -1, 1),]}

   * c.ModelConfig.layers
      =>NNP構造とアクティベート関数のタイプを、List[Tuple(Int(# of nodes), Str(activation function))]として設定
        アクティベート関数の最終レイヤーは"identity"でなければならない.
         例) =[(90, 'tanh'), (90, 'tanh'), (1, 'identity'),]

   * c.TrainingConfig.data_file
      =>Step-1で用意したxyzフォーマットデータファイルへのパス 
         例) ='./data/GaN.xyz'  

   * c.TrainingConfig.batch_size
      =>各バッチ内のデータ数
         例) =100

   * c.TrainingConfig.epoch
      =>学習ループ数の上限値
         例) =100

   * c.TrainingConfig.order
      =>descriptor & property集合体の計算およびHDNNP学習に使用する微分オーダ 
         0: 原子間ポテンシャルのエネルギー, 1: 原子間ポテンシャルの力
         例) =1

   * c.TrainingConfig.loss_function
      =>損失関数の名前とパラメータを、Tuple(Str(name), Dict{parameters})として設定
         例) =('mix', {'mixing_beta': 0.5})
                *mixing_betaは損失の重みをbetaで決定し、(1-beta)*Energy_loss + beta*Force_lossで算出

   * c.TrainingConfig.interval
      =>metrics値を確認するために使用する学習間隔の長さ
         ex.) =10

   * c.TrainingConfig.patients
      =>`chainer.training.triggers.EarlyStoppingTrigger`をpatientにするカウント数
         ex.) =5
```  
  
### _Step-3. hdnnpy trainを実行_  
* Step-2で作成したtraining_config.pyが存在するディレクトリにてhdnnpy trainを実行  
   `$ hdnnpy train`  
  => 学習が終了すると"output"ディレクトリが生成される  
  
## 2. Predict (予測) 
_[学習されたHDNNPを使用した原子構造に対するエネルギー and/or 力の予測]_  
### _Step-1. prediction_config.pyを編集_  
*  /HDNNP/examplesディレクトリ下の“prediction_config.py”ファイルを任意のディレクトリにコピー（又はそのまま使用）し、hdnnpyの使用目的や実行環境に合わせてパラメータを編集。少なくとも下記のパラメータは明記必要、その他のパラメータはオプションでデフォルトを使用可。  

```html
   * c.PredictionConfig.data_file
      =>HDNNP predictionに使用するxyzフォーマットデータファイルへのパス 
         例) ='./data/GaN.xyz'  

   * c.PredictionConfig.order 
      =>descriptor & property集合体の計算およびHDNNP予測に使用する微分オーダ 
         0: 原子間ポテンシャルのエネルギー, 1: 原子間ポテンシャルの力
         ex.) =0
```    
### _Step-2. hdnnpy predictを実行_  
* Step-1で作成したprediction_config.pyが存在するディレクトリにてhdnnpy predictを実行  
   `$ hdnnpy predict`  
  
## 3. Convert (変換) 
_[Trainの出力ファイルを特定フォーマットのファイルに変換]_  
* 現在はHDNNP-LAMMPS用ポテンシャルファイルとしての"lammps"フォーマットのみサポート  
### _Step-1. hdnnpy convertを実行_  
* Trainの出力ディレクトリが存在するディレクトリにてhdnnpy convertを実行。Configファイルは非参照。  
   `$ hdnnpy convert`  
  
## 4. 補足  
### 1. バッチジョブによる実行  
* hadnnpyなどをバッチジョブで実行したい場合は、各サーバに応じたジョブスクリプトを作成し投入。  
  (注意) Pipenv環境を使用している場合、Pipenv shellはバッチジョブでは無効のため、下記例のようにジョブスクリプトにおける各実行コマンドの前に'pipenv run'を付加する必要がある。  

* MUSEにおける24コア並列計算用のSGEジョブスクリプトの例  
```html  
    #!/bin/zsh
    #$ -cwd
    #$ -V -S /bin/bash
    #$ -N HDNNP
    #$ -j yes
    #$ -q all.q
    #$ -pe x24 24

    pipenv run mpirun -np 24 hdnnpy training     [=> 実行コマンドの前に'pipenv run'を付加]  
```  