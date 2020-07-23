## 2020年7月22日時点
*  **ORNE-α**  
![orne_alpha_system](https://user-images.githubusercontent.com/25315656/87918714-c7e64300-cab1-11ea-88e7-b7ff253fb046.png)
* **ORNE-β**  
![orne_beta_system](https://user-images.githubusercontent.com/25315656/87918368-4abace00-cab1-11ea-9ba9-926100f46f78.png)

* **ORNE-γ**  
![orne_gamma_system](https://user-images.githubusercontent.com/25315656/87918008-c36d5a80-cab0-11ea-9cca-1ef3b2cdb907.png)  

* **詳細**  
  * ORNE-αとORNE-βに搭載されているキャパシタは、電源が遮断された際の誘導電流対策でつけられています。モータードライバの製品マニュアルにキャパシタの選定方法に関して記載されているので、これを参考にすると良いと思います。[参考元](http://t-frog.com/products/motor_driver/)  
  * 現在は**UFG1H102MHM**という**50V1000μF**の低ESRキャパシタが搭載されています。
  * リレー回路やβに搭載されているDCDC回路は既製品ではありません。これらの回路に関するドキュメントはここにまとめられています。[ORNE設計仕様など](https://github.com/open-rdc/orne_navigation/wiki/ORNE%E8%A8%AD%E8%A8%88%E4%BB%95%E6%A7%98%E3%81%AA%E3%81%A9)  
  * DCDC回路は電源基板からではURGに十分な電力を供給できない可能性があったため搭載されました。 [#381](https://github.com/open-rdc/orne_navigation/issues/381)
  * リレー回路は1つのモータから出る3本の端子を，緊急停止スイッチが押された際にモータドライバの端子から切り離し，3本の端子を短絡させてロボットを非常停止させる回路です。モータ内部の導線類を回生エネルギーから保護するために端子間にセメント抵抗などを挿入し，回生エネルギーを熱に変換してモータ外部で消費させています．


