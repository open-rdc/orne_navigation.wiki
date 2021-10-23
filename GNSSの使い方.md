# 環境の構築  
ここではu_blox社のGNSSでRTK測位を行う方法、及びROSとの通信を行う方法説明します
1. 使用しているPCにudev ruleを追加、初期化をする
```
$ rosrun orne_setup create_udev_rules
$ sudo service udev restart
```
2. GNSSの受信機をPCに接続する  
この時、以下のコマンドをした際にGNSSと表示されていればOKです
```
$ ls /dev/sensors
```

3. RTKLIBのインストール  
	1. [RtkLIBのパッケージ](https://github.com/tomojitakasu/RTKLIB.git)からライブラリを
インストール
	```
	$ git clone https://github.com/tomojitakasu/RTKLIB.git
	```
	2. 最新版のブランチに変更
	```
	$ git checkout rtklib_2.4.3
	```
	3. ソースが存在する場所に移動(今回はホームにRTKLIBを入れているものとします)しコンパイル
	```
	$ cd ~/RTKLIB/app/rtkrcv/gcc
	$ make
	```

4. rtklib_ros_bridgeのインストール
RTKLIB取得した測位情報をROSのトピックとして配信するパッケージをインストールします
```
$ git clone https://github.com/open-rdc/rtklib_ros_bridge.git
```

# 実行方法
1. RTkLIBの実行
```
$ cd ~/RTKLIB/app/rtkrcv/gcc
$ ./rtkrcv
```
-o のオプシションをつけると、設定ファイルを使用して測位することができます。

2. bridgeの起動
```
$ rosrun rtklib_ros_bridge rtklib_ros_bridge.launch
```
これで測位の情報が配信されているはずです。

## トピックの中身について
基本的にはsensor_msgs/NavSatFix型ですが、
position_covariance_typeの部分はRTK測位時の測位解となっています
- 3: fix解
- 2: float解
- 1: 単独測位解
# RTK測位について
* ZED-F9Pを用いたRTK測位  
[Utilize-RTK-GNSS-mobile-stations-with-ROS](https://github.com/open-rdc/orne-box/wiki/Utilize-RTK-GNSS-mobile-stations-with-ROS)  
こちらにUblox社製のGNSS受信モジュール,ZED-F9Pを用いたRTK-GNSSについて紹介，説明をしています．
