# Anacondaで仮想環境を作成し，PytorchのGPUバージョンをインストールする方法
今回，前提となる環境はOSがUbuntu20.04, GPUがNVIDIA GEFORCE RTX 2080Tiです．  
windowsもおおまかな手順は同様です．

## Anaconda
### Anacondaを使用すべき理由
1. **仮想環境の管理**: Anacondaは仮想環境を簡単に作成し、管理するためのツールです。PyTorchのGPUバージョンをインストールする際、異なるプロジェクトやライブラリ間で依存関係が異なることがあります。Anacondaを使用することで、プロジェクトごとに独立した仮想環境を作成し、依存関係の衝突を回避できます。

2. **簡単なパッケージ管理**: Anacondaはパッケージ管理をシンプルにします。PyTorchのGPUバージョンを含む必要なライブラリやツールを簡単にインストールでき、バージョン間の競合を最小限に抑えることができます。

3. **クロスプラットフォーム対応**: AnacondaはWindows、macOS、Linuxなど、さまざまなプラットフォームで動作します。このため、異なるオペレーティングシステムを使用するチームメンバーや共同開発者との協力がスムーズに行えます。

4. **環境のエクスポートと共有**: Anacondaは仮想環境をエクスポートし、他のユーザーと共有するための簡単な手段を提供します。PyTorchのGPUバージョンを含む特定の環境を他の開発者と共有する場合、環境ファイルを共有することで、再現性を確保しやすくなります。

5. **豊富なコミュニティとドキュメンテーション**: Anacondaは広範なコミュニティと豊富なドキュメンテーションを持っており、問題が発生した場合にサポートを受けるためのリソースが豊富にあります。

## Anacondaのインストール
[Anaconda](https://www.anaconda.com/download)に移動し，Get Additional Installersをクリックし移動する．  
Linuxの64-Bit (x86) Installer (1015.6 MB)をクリックしインストーラをダウンロードする．  
ダウンロードが完了したら端末を開き以下を実行する  
.shの名前は各自でダウンロードしたものにする．  

```
cd Downloads
bash Anaconda3-2023.07-1-Linux-x86_64.sh
```
インストールが完了したら新しく端末を立ち上げ，Anacondaによりpythonの仮想環境を作成します．  
pythonのバージョンは3.8とします．  
myenvは各自の好きな名前にしてください．

```
conda create --name myenv python=3.8
```
作成した仮想環境を有効化します．
```
conda activate myenv
```
## Pytorch
### Pytorchのインストール
[Pytorch](https://pytorch.org/)に移動し，下図のようにオプションを選択する．
[[https://github.com/KaiheiOkada/deep-learning/img/pytorch.png|alt=octocat]]