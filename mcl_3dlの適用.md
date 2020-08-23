## Install & Build
[本家](https://github.com/at-wat/mcl_3dl#install)を見てください  
ORNEのwsのsrcに入れればOK

## Launch & Param
ORNE用に準備したLaunchとParamをダウンロードします
- orne_navigation/orne_navigation_executor/launch/3d_localization.launchに[これ](https://github.com/open-rdc/orne_navigation/blob/melodic-devel/orne_navigation_executor/launch/3d_localization.launch)をダウンロード

- orne_navigation/orne_navigation_executor/param/3d_localization.yaml
は[これ](https://github.com/open-rdc/orne_navigation/blob/melodic-devel/orne_navigation_executor/param/3d_localization.yaml)

- orne_navigation_executor)/rviz_cfg/mcl_3dl.rvizはgitにpushされていないので[本家](https://github.com/at-wat/mcl_3dl/blob/master/config/mcl_3dl_demo.rviz)を参考にしてください

## Run
最新版だとpcd_mapではなくmap_pcdとなっているかもしれません
```
$ roslaunch orne_navigation 3d_localization.launch \
  use_pointcloud_map:=true pcd_map:=** "FULL" _PATH_TO_MAP** use_cad_map:=false \
  use_bag_file:=true bag_file:=**PATH_TO_bag**
```

## Movie
- mcl_3dlのテスト  
https://www.youtube.com/watch?v=CAB4ERmoJuY

- 過去のやつ  
https://www.youtube.com/watch?v=A0v1xLVfBUU&feature=youtu.be
