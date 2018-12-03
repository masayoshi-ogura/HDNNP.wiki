[hdnnpy trainingの実行方法]   
============================  

### _Step-1. 準備_  
i) 下記記述をホームディレクトリ直下にある.bashrcに追記（既に記述済みであればスキップ）  
*   `$ export PYTHONPATH=`  
    => システムによって標準のPYTHONPATH設定が異なる可能性があり、hdnnpy構築への影響を  
　　　　避けるためログイン時にPYTHONPATHをクリアする  
  
ii) 仮想環境上のPythonバージョンを必要に応じ切り替える  
*   `$ pyenv global 3.6.7`  
    => バージョン3.6.7に切り替える場合の例  

### _Step-2. HDNNP repositoryをGit clone(or pull)し、hdnnpy実行スクリプトをビルド_  
 i) Git clone 又は pull  
*   `$ git clone https://github.com/ogura-edu/HDNNP.git`  
     => HDNNPディレクトリが生成される  
   `$ cd HDNNP`  

  既に過去にHDNNP repositoryをgit clone済みであればgit pullで最新に更新  
*   `$ cd HDNNP`  
   `$ git pull`  

 ii) hdnnpyをビルド  
*   `$ pip install –editable`  
   => hdnnpy実行スクリプトが ~/.pyenv/shimsなどのディレクトリ下に生成される  
      hdnnpyへのPATH設定は自動的に行われるため、hdnnpyの詳細場所確認は不要  

 iii) hdnnpyが生成されたことを確認  
*   `$ which hdnnpy`  
   => hdnnpyが存在しwhichで見つかる(PATHが通っている)ことを確認   

### _Step-3. VASP OUTCARファイルからXYZファイルを作成_  
 i) OUTCARファイルを任意のディレクトリにコピー（又はそのまま使用）  

 ii) そのディレクトリにてvasp2xyzスクリプトを実行  
*   `$ vasp2xyz [PREFIX] [OUTCAR file] [XYZ file]`  
   => 3つのパラメータが必須  
      [PREFIX] : 任意のタイプ名（例：Crystal, Dimer, Surface, etc）  
      [OUTCAR file] : OUTCARファイル名（入力データ）  
      [XYZ file] : XYZファイル名（出力データ）  
      実行例: `$ vasp2xyz Crystal ./OUTCAR GaN.xyz`  

### _Step-4. settings.pyを編集_  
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

### _Step-5. hdnnpy trainingを実行_  
* Step-4で作成したsettings.pyが存在するディレクトリにてhdnnpy trainingを実行  
   `$ hdnnpy training`  
  => 実行すると各種出力ファイルが生成される  

### _補足. ジョブスクリプトによるvasp2xyzやhdnnpyの実行_  
* vasp2xyzやhadnnpyをバッチジョブで実行したい場合は、各サーバに応じたジョブスクリプトを作成し投入  

* MUSEにおけるSGEジョブスクリプトの例  
```html
    #!/bin/csh    
    #$ -cwd    
    #$ -V -S /bin/bash    
    #$ -N HDNNP-test    
    #$ -q all.q  
    #$ -pe smp 4  
    export PYTHONPATH=     [ -> この記述が既に~/.bashrcに記載済みである場合は不要 ]  
    hdnnpy training  
```  
