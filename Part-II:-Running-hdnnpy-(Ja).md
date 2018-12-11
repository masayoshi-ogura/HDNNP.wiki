[Part II: hdnnpyの実行方法]   
============================  
  
## 1. 学習 (Train)  
### _Step-1. VASP OUTCARファイルからXYZファイルを作成_  
 i) OUTCARファイルを任意のディレクトリにコピー（又はそのまま使用）  

 ii) そのディレクトリにてvasp2xyzスクリプトを実行  
*   `$ vasp2xyz [PREFIX] [OUTCAR file] [XYZ file]`  
   => 3つのパラメータが必須  
      [PREFIX] : 任意のタイプ名（例：Crystal, Dimer, Surface, etc）  
      [OUTCAR file] : OUTCARファイル名（入力データ）  
      [XYZ file] : XYZファイル名（出力データ）  
      実行例: `$ vasp2xyz Crystal ./OUTCAR GaN.xyz`  
  
### _Step-2. settings.pyを編集_  
*  /HDNNP/testディレクトリ下の“settings.py”ファイルを任意のディレクトリにコピー（又はそのまま使用）し  
  hdnnpyの使用目的や実行環境に合わせてパラメータを編集。なおコメント行（"#"で始まる行）はデフォルトの値が  
  使用されるが、目的に応じて値を変更したい場合はその行を編集しアクティベート（"#"を削除）  

*   `Line 13: # stg.file.out_dir = 'output'`  
    => デフォルトの結果出力ディレクトリ名は‘output’    

*   `Line 15: stg.dataset.xyz_file = 'data/GaN.xyz'`  
    => 'data/GaN.xyz'を上記Step-3で作成したXYZファイル名（含むディレクトリ）に変更  

*   `Line 16: # stg.dataset.config = ['all']`  
    => デフォルト設定の‘all’は、XYZファイルに含まれる全てのconfig_typeを自動抽出。もし特定の  
      config_typeのみを対象としたい場合はこの行をアクティベートし、allの代わりに対象のconfig_typeを記述   

*   `Line 17~56:`  
    => 使用目的に応じ適宜値を変更  

### _Step-3. hdnnpy trainを実行_  
* Step-4で作成したsettings.pyが存在するディレクトリにてhdnnpy trainingを実行  
   `$ hdnnpy train`  
  => 実行すると各種出力ファイルが生成される  
  
## 2. Predict  
 (準備中)  
  
## 3. Param-search  
 (準備中)  
  
## 4. Sym-func  
 (準備中)  
  
## 5. 補足.  
### 1. バッチジョブによる実行  
* hadnnpyなどをバッチジョブで実行したい場合は、各サーバに応じたジョブスクリプトを作成し投入。  
  (注意) Pipenv環境を使用している場合、Pipenv shellはバッチジョブでは無効のため、下記例のようにジョブスクリプトにおける各実行コマンドの前に'pipenv run'を付加する必要がある。  

* MUSEにおけるSGEジョブスクリプトの例  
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