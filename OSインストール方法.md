## BIOSの設定
RAID on -> AHCI にしておく  
BootはLegacyを選択する

## GPUドライバのインストール
`nvidia-390`をつかった．これはaptでインストールできる．

```
apt install nvidia-390
```

## NVIDIA Dockerのインストール
[NVIDIA Docker](https://github.com/NVIDIA/nvidia-docker)をインストールした．ドライバがインストールされた状態でREADMEに従えばインストールできる．

## CUDAとCuPy，Chainerのインストール
CUDAをインストールする

```
$nvidia-docker run -it nvidia/cuda:9.1-cudnn7-devel-ubuntu16.04
```

