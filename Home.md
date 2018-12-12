_This is a implementation of High Dimensional Neural Network Potential (HDNNP) designed to reproduce Density Function Theory (DFT) calculation effectively with high flexibility, reactivity.  
本プログラムはDensity Function Theory (DFT)計算を高い適用性、反応性を有しつつも効率良く実行させるために、High Dimensional Neural Network Potential (HDNNP)手法を適用したものである。_  
***  

## Part I: Preparing Environment (環境構築)  
1. Install Pyenv  
-- Pyenvをインストール --  
2. Install Python on Pyenv  
-- Pyenv仮想環境にPythonをインストール --  
3. Install necessary packages and Build hdnnpy  
-- 必要なパッケージをインストールしhdnnpyをビルド --  
(3-1) Install by Pipenv  => Recommended  
---- Pipenvによるインストール（推奨） ----  
(3-2) Manual install by Pip  
---- Pipによるマニュアルインストール ----  
4. Appendix (補足)  
  
* [Detail (English) =>](https://github.com/ogura-edu/HDNNP/wiki/Part-I:-Preparing-HDNNP-Environment)  
  [詳細 (日本語) =>](https://github.com/ogura-edu/HDNNP/wiki/Part-I:-Preparing-HDNNP-Environment-(Ja))  
  
## Part II: Running hdnnpy (hdnnpyの実行)  
hdnnpy has 4 running mode : Train/Predict/Param-search/Sym-func  
-- hdnnpyには４つの実行モード（Train/Predict/Param-search/Sym-func）あり --  
  
1. Train (学習)  
[Train a HDNNP to optimize energies and/or forces]  
-- [エネルギー and/or 力を最適化するHDNNPの学習] --  
Step-1. Creat XYZ file from VASP OUTCAR file  
-- VASP OUTCARファイルからXYZファイルの生成 --  
Step-2. Edit config.py  
-- config.pyの編集 --  
Step-3. Run hdnnpy train  
-- hdnnpy trainの実行 --  
  
2. Predict (Not yet)  
[Predict energies and/or forces for atomic structures using trained HDNNP]  
-- [学習されたHDNNPを使用した原子構造に対するエネルギー and/or 力の予測] --  
  
3. Param-search (Not yet)  
[Search for the best set of hyperparameters using Bayesian Optimization method]  
-- [Bayesian最適化手法を使用した最適なハイパーパラメータ群の探索] --  

4. Sym-func (Not yet)  
[Calculate symmetry functions of atomic structures]  
-- [原子構造の対称性関数の計算] --  

5. Appendix (補足)  
 
* [Detail (English) =>](https://github.com/ogura-edu/HDNNP/wiki/Part-II:-Running-hdnnpy)  
  [詳細 (日本語) =>](https://github.com/ogura-edu/HDNNP/wiki/Part-II:-Running-hdnnpy-(Ja))  


