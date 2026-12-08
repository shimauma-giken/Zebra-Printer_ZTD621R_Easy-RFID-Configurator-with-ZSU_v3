# RFIDプリンタの調整・設定ガイド(ZD621R)

</br>

<!--
_backgroundColor: black
_color: white
-->
![bg brightness:0.3](https://www.devprojournal.com/wp-content/uploads/2017/09/Zebra-Logo.jpg)




## 0. 目次
<hr>

1. 準備
2. 設定ファイルの作成
3. サプライの装填
4. ラベルセンサーの調整
5. 基本設定（印刷）
6. 基本設定（RFID）
7. テスト印刷・エンコード
8. 印刷品質の調整
9.  その他の設定（通信、用紙オプション）
10. 推奨設定（Syslog、RFID Log）

</br>

## 1. 準備

本手順で必要なマテリアルは下記の通り。

|マテリアル|詳細|備考|
|-|-|-|
| RFIDプリンタ| 最新ファームウェア推奨 | Silverlineラベル利用時は</br>ZD621R 1000mwモデルを使用すること。
| RFIDラベル   |ID: 3.0"</br> OD: 8.0"
| インクリボン | ID: 1.0" (300m or 450m) |[ZD621 スペック](https://www.zebra.com/jp/ja/products/spec-sheets/printers/industrial/zt400-series.html)</br>[ZD621 技術仕様](https://www.zebra.com/content/dam/zebra_dam/en/tech-specs/ZD621-tech-specs-en-us.pdf)
| USB ケーブル | PC<-->Printer 接続用
| Windows PC   |下記ソフトウェアがインストール済みであること。</br>- [Zebra Setup Utilities for Windows](https://www.zebra.com/us/en/support-downloads/software/printer-software/printer-setup-utilities.html)</br>- [Zebra Designer 3 Professional](https://www.zebra.com/jp/ja/support-downloads/software/printer-software/zebra-designer-3-downloads.html)
| 清掃キット | 不織布+ IPA 99%以上



</br>


## 2. 設定ファイルの作成
<hr>

1. 設定用ファイルをダウンロードする。
   [<>Code] > [Local] > [Download ZIP]
   
   https://github.com/shimauma-giken/Zebra-Printer-ZT-Series-Easy-Pinter-Configurator-with-USB
   <br>

3. ZIPを解凍する。

### 「参考」 設定ファイルの構成

   | ファイル名    | 用途 |
   |-|-|
   | DEL_STAMP.ZPL	| USBメモリタイムスタンプ削除用	| 
   | PRT_TEST.ZPL	| 印刷テスト用（印刷のみ）	| 
   | RFID_RO1.zpl	| 印刷テスト用（RFID Read）	| 
   | RFID_RW1.ZPL	| 印刷テスト用（RFID Write）	| 
   | SET_CALB.ZPL	| 設定用（用紙キャリブレーション）	| 
   | SET_DTBR.ZPL	| 設定用（感熱、黒マーク）	| 
   | SET_DTGP.ZPL	| 設定用（感熱、ギャップ）	| 
   | SET_TTBR.ZPL	| 設定用（熱転写、黒マーク）	| 
   | SET_TTGP.ZPL	| 設定用（熱転写、ギャップ）	| 

</br>

### 「参考」ラベルとセンサー

##### 連続紙・レシート
  <img  src="./images/media_continous.png">
  </br>

  ##### ギャップ・ノッチ
  <img height="300" src="./images/media_gap-notch.png">
  </br>

  ##### 黒マーク
  <img src="./images/media_black-mark.png">
  </br>
    </br>




## 4. サプライの装填（リボン）

**プリンタの作業。** 

**※ 感熱印刷の場合は不要な手順**

<img height="350" src="./images/media-load_ribbon01.png"> <img height="350" src="./images/media-load_ribbon02.png">
</br>

下記点に注意しながら、リボンを装填する。
- インク面に注意
- リボンの取り付け方向
- リボンの通り道（PHDの下を通るように）
  
詳細な手順はユーザーズガイドを参考にすること。  
[熱転写ロール リボンの装着](https://docs.zebra.com/jp/ja/printers/desktop/zd421-and-zd621-desktop-printers-user-guide/c-zd620-420-setup/c-zd200t-ug-loading-thermal-transfer-roll-ribbon.html)

</br></br>


## 4. サプライの装填（ラベル）
<hr>

![bg right:40% 80%](https://docs.zebra.com/content/dam/techpubs/media/printers/industrial/ZD621-421/g-options_tear_side_view.svg/jcr:content/renditions/original)

下記点に注意しながら、リボンを装填する。
- ラベルは外巻きを推奨
- ラベルの通り道（リボン・PHDの下を通るように）

詳細な手順は下記リンクを参考にすること。  
[プリンタへの用紙の挿入](https://docs.zebra.com/jp/ja/printers/industrial/ZD621-zt421-industrial-printer-user-guide/c-zt4x1-setup/c-zt4x1-load-the-media/t-zt4x1-inserting-the-media-into-the-printer.html)

</br>


## 4. サプライの装填（ラベル）

### ◆ サプライの装填（ラベル）
**プリンタの作業。**

</br>

1. <img height=200 src="./images/ZD_load-supplies01.png"> カバーを開く
2. <img height=200 src="./images/ZD_load-supplies02.png"> メディア幅の調整とロード
3. <img height=200 src="./images/ZD_load-supplies03.png"> メディアをドローする 
4. <img height=200 src="./images/ZD_load-supplies04.png"> メディアをガイドに通す
</br>

※ 詳細は下記リンクを参照  
[用紙のセット](https://docs.zebra.com/jp/ja/printers/desktop/zd421-and-zd621-desktop-printers-user-guide/c-zd620-420-setup/guid-293b74c5-3de0-4bc1-8ae9-8118915c5e31-ja/t-zd620-420-loading-media.html)

</br></br>


## 5. ラベルセンサーの調整

ラベルには様々な形状や大きさのものがある。ラベルセンサーをラベルの形状、タイプに合わせて、**適切にポジショニング**すること。
<br>


- ラベルセンサーはLED点灯位置を頼りに設定すること。
- 詳細な手順は下記リンクを参考にすること。   
[用紙センサー位置の調整](https://docs.zebra.com/jp/ja/printers/industrial/ZD621-zt421-industrial-printer-user-guide/c-zt4x1-configuration/t-zt4x1-adjusting-the-sensor-position.html)

ラベルセンサーをラベル形状、タイプに合わせて、ポジショニングすること。
<br>

<img height=300 src="./images/ZD_load-supplies05.png"> 

|図| ラベルタイプ| センサ位置|
|-|-|-|
|A| ギャップ   |・センサー位置をギャップ位置に合わせる。</br>・**受光センサー範囲内**に設定すること。
|B| 黒マーク   |・センサー位置をブラックマーク位置に合わせる。

<br>

#### 補足：ギャップセンサー位置
ラベル間が最も狭くなる位置が望ましい。
   ![bg](./images/Label-Sensor-01.png)


</br></br>

## 6. 基本設定（印刷）
<hr>

<img src="././images/ZSU-Send-File-01.png" width="50%">


1. プリンタとPCをUSBケーブルで接続。
1. Zebra Setup Utilities for Windows（以降ZSU） を使用して適切な設定ファイルを送付する。
   ```
   ZSU > [プリンタツールを開く] > [設定] > [ファイルを送る] > "任意のファイルを選択" > [送信]
   ```


   | ファイル名    | 用途 |
   |-|-|
   | SET_DTBR.ZPL	| 設定用（感熱、黒マーク）	| 
   | SET_DTGP.ZPL	| 設定用（感熱、ギャップ）	| 
   | SET_TTBR.ZPL	| 設定用（熱転写、黒マーク）	| 
   | SET_TTGP.ZPL	| 設定用（熱転写、ギャップ）	| 

   <br>

1. 用紙キャリブレーションが完了するまで待つ。
1. キャリブレーションの正常性を確認する。

<br>

**※ 用紙キャリブレーションができない場合はマニュアルキャリブレーションを実施すること。**  
[参考：Youtube: ZD411/ZD421/ZD611/ZD621 Manual Media Calibration](https://www.youtube.com/watch?v=zREewFiTSjs)
</br>
</br>


## 7. 基本設定（RFID）

<img src="./images/menu-rfid-calibration.png" width="50%">

1. 用紙キャリブレーションが完了していることを確認。
2. プリンタ液晶 > [RFID] > [RFID Calibrate] を選択。
3. RFID キャリブレーションが完了するまで待つ。
4. エラーが発生していないことを確認する。

### RFID キャリブレーションが失敗するときは。。。。
1. 用紙キャリブレーションが適切か
1. 用紙設定が適切か
1. RFIDキャリブレーション中に用紙詰まりが発生していないか


<a href="https://docs.zebra.com/jp/ja/printers/industrial/ZD621-zt421-industrial-printer-user-guide/c-zt4x1-configuration/r-changing-printer-settings/r-zt4x1-user-menus/r-zt4x1-rfid-menu.html" target="_blank">参考：RFID メニュー</a>


</br>

## 10. テスト印刷・エンコード

1. Zebra Setup Utilities for Windows（以降ZSU） を使用して適切な設定ファイルを送付する。
   ZSU > [プリンタツールを開く] > [設定] > [ファイルを送る] > "下記表のファイルを選択" > [送信]
1. Void やエラーが発生しないことを確認する。

  - コマンドで正常性を確認する方法
    ```
    ## 正常な場合 ##
    ! U1 getvar "rfid.log.entries"
    "<start>
    Dec-08-2026 23:59:53,R,F2,T1,05,00000000,E28011700000020A2C6759AE
                                    ^^^^^^^^
    Dec-09-2026 00:00:15,R,F2,T1,05,00000000,E28011700000020A2C67132E
    Dec-09-2026 00:02:21,R,F2,T1,05,00000000,E28011700000020A2C6713CE
    <end>

    ## VOIDが発生してる場合 ##
    ! U1 getvar "rfid.log.entries"
    "<start>
    Dec-09-2026 00:14:20,W,F2,T1,00,02000400,123456789012345678901234
    Dec-09-2026 00:14:21,W,F2,T1,00,02000400,123456789012345678901234
    Dec-09-2026 00:14:23,W,F2,T1,00,02000400,123456789012345678901234
    <end>
    ```


<br>



## テスト用ファイル
| ファイル名    | 用途 |
|-|-|
| PRT_TEST.ZPL	| 印刷テスト用（印刷のみ）	| 
| RFID_RO1.zpl	| 印刷テスト用（RFID Read）	| 
| RFID_RW1.ZPL	| 印刷テスト用（RFID Write）	| 

※ テストファイルはZebra Designer 3 Pro/Developerで作成してもOK。





</br>

## VOID発生原因 TOP5
<hr>

1. 不適切な用紙調整、用紙ジャム
   - ラベルセンサーの位置
   - 用紙設定
2. 用紙・RFIDキャリブレーションの未実施
3. 不適切なSKU
   - 電波出力
4. Win ドライバによる設定上書き
</br>

## VOID発生時の確認ポイント
<hr>

1. SKU
2. Firmware
3. 用紙センサー、設定、キャリブレーション
4. ラベルジャム、ラベル詰まり
5. 印字ヘッド周囲の汚れ


</br>

## VOID発生時の切り分け時に便利なコマンド

1. RFID キャリブレーション
   ```zpl
    ^XA^HR^XZ
    ```
    - 用紙調整、ラベルジャム、詰まり
    - 電波強度
  

2. RFID ログ
   ```shell
   ! U1 setvar "rfid.log.enabled" "yes"
   ! U1 getvar "rfid.log.entries"
   ```
   - VOIDのエラーコード

3. RFID 設定一覧
   ```
   ! U1 getvar "rfid"
   ```


</br>

## 8. 印刷品質の調整
<img src="././images/ZSU-Wizard-Print-Quality-01.png" width="50%">


印刷対象のラベルに応じて、適切な設定をする。

- ラベルサイズ
- 印字濃度
- 印字速度
- ラベル用紙の種類

</br>

## 9. その他の設定（通信、用紙オプション）

その他、付属オプションに応じて、適切な設定をすること。

1. 用紙オプション設定
   - カッター
   - ピーラー
   - リワインダー
2. 通信オプション設定
   - Ethernet
   - Bluetooth 
   - Wi-Fi
3. フォントファイルのインストール
   - 日本語フォントなど


</br>

<br>
<br>
<br>

# プリンタは工業製品です。適切な手順を踏むことで、適切な動作をする仕様です。
#### 大半のVOIDエラーは適切に設定・調整をしていないことによって発生しています。
#### 行き詰ったら、立ち止まって、ガイドを見直して、未対応項目がないか確認しましょう。

<img src="https://i.pinimg.com/originals/86/84/43/86844362e4f4f5bb08ccad7db2296e8f.gif" width="50%">
