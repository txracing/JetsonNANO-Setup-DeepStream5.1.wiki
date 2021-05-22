Welcome to the JetsonNANO-Setup-DeepStream5.1 wiki!

# 前提条件
[リリースノート](https://docs.nvidia.com/metropolis/deepstream/DeepStream_5.1_Release_Notes.pdf)

## Jetpack4.5.1

# コンテナでの実行ではない場合

## 作業手順
### 必要なパッケージのインストール
```
sudo apt install \
libssl1.0.0 \
libgstreamer1.0-0 \
gstreamer1.0-tools \
gstreamer1.0-plugins-good \
gstreamer1.0-plugins-bad \
gstreamer1.0-plugins-ugly \
gstreamer1.0-libav \
libgstrtspserver-1.0-0 \
libjansson4=2.11-1
```

### kafkaのインストール
```
git clone https://github.com/edenhill/librdkafka.git
cd librdkafka
git reset --hard 7101c2310341ab3f4675fc565f64f0967e135a6a
./configure
make
sudo make install
sudo mkdir -p /opt/nvidia/deepstream/deepstream-5.1/lib
sudo cp /usr/local/lib/librdkafka* /opt/nvidia/deepstream/deepstream-5.1/lib
```

### Deepstream SDKのインストール(aptサーバーからインストールする場合)  
  
下記のファイルを書き換えて参照先のサーバーの設定を変更する  
`sudo vi /etc/apt/sources.list.d/nvidia-l4t-apt-source.list`  
下記の記述のように変更し保存する  
`deb https://repo.download.nvidia.com/jetson/common r32.5 main`  
aptサーバーからインストール
```
sudo apt update
sudo apt install deepstream-5.1
```

導入したバージョンとヘルプを確認すること
```
deepstream-app -v
deepstream-app -help
```
導入したPATHを確認する  
`which deepstream-app`  
aptサーバーからの導入した場合は下記のPATHにSDKがインストールされています  
`/opt/nvidia/deepstream/deepstream-5.1/`


## サンプルアプリ

# コンテナを使用する場合

## 作業手順

## サンプルアプリ
