# 概要
<img width=320 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/5db38017-281a-4d31-924a-e2a61c3e96f3>  

* weather_radar_lcdは、雨雲レーダー画像を表示する端末です
* 使用は日本国内専用です
* 雨雲レーダー画像は、日本気象協会tenki.jp様のページにウェブブラウザでアクセスし、  
雨雲レーダー画像のスクリーンショット撮って内蔵ストレージに格納しています
* 雨雲レーダー画像を動画再生するときは、内蔵ストレージに格納した画像を動画として再生しています
# 材料
* Raspberry Pi 3 Model A+
  * 参考URL：https://amazon.co.jp/dp/B07KLW3DQC/
  * <img width=240 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/5662cba6-bf12-4d98-a55f-f70ca8957f68>　<br>　<br>
* MicroSD 32GB (同等品可)
  * 参考URL：https://amazon.co.jp/dp/B07DVGCQP1/
  * <img width=240 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/64dab2ae-78bd-471d-9092-6e8224aec1b6>　<br>　<br>
* Raspberry Pi CPU用 ヒートシンク（同等品可）
  * 作者は少し大きめのものをCPUにのみ使用しているが、ラズパイ専用のヒートシンクでもOK
  * 参考URL：https://amazon.co.jp/dp/B07HFQT47W/
  * <img width=240 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/1dee8e69-71b8-4816-94eb-caab68eb2ce6>
* TFTインチ液晶ディスプレイ タッチパネル 240x320 SPI ILI9341
  * 参考URL：https://amazon.co.jp/dp/B08QRDXS5Y/
  * <img width=240 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/f98f4e84-48e6-4106-85ef-f314506f3002>　<br>　<br>
* マイクロUSB-DIPアダプタ（同等品可）
  * 参考URL：https://amazon.co.jp/dp/B084VPKVSZ/
  * <img width=240 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/3367d729-5a64-4a4f-8f5d-930cc5cb7b79>　<br>　<br>
* TTP223 静電容量式 タッチ スイッチ（同等品可）
  * 参考URL：https://amazon.co.jp/dp/B079BKVT98/
  * <img width=240 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/6aa7f0cf-7fa8-47b2-bcad-69f79f003ff9>　<br>　<br>
* ジャンパ線メスメス（同等品可）
  * 参考URL：https://amazon.co.jp/dp/B0143YMP7Y/
  * <img width=240 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/94c45b0e-a22a-4378-a73f-b22eec520ed4>　<br>　<br>
* M2x6 タッピングビス8本（同等品可）
  * 参考URL：https://amazon.co.jp/dp/B076P2WZ8Z/
  * <img width=240 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/dfd682cb-7b6f-4853-9ca9-e3f90882f57d>　<br>　<br>
* M3x8 ネジ4本（同等品可、装飾用なので必須ではない）
  * 参考URL：https://amazon.co.jp/dp/B08QF799RS/
  * <img width=240 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/6784f4d6-79a6-47c5-9877-bd82854cb5f1>　<br>　<br>
* USB電源アダプタとUSBケーブル（同等品可）
  * USB電源は5V 2A以上出力可能なもの
    * 参考URL：https://amazon.co.jp/dp/B087313L6F/
  * USBケーブル
    * 参考URL：https://amazon.co.jp/dp/B01ID1LWK4/
# 筐体の3Dモデル
* Thingiverseサイトからダウンロードして3Dプリンターでビルドする
  * https://www.thingiverse.com/thing:6187637
* モデル
  * weather_radar_lcd2.stl
    * 通常版（前面に装飾用のネジ穴が４つ空いていて作者はこちらが好き）
  * weather_radar_lcd2_without_front_screw.stl
    * 装飾用ネジ穴なし版
# 作り方
* **注意**
  * 2023年8月現在のセットアップ方法であり、将来Raspberry Pi OSや各種ライブラリのバージョンアップ等により変更される場合がある
  * 日本気象協会tenki.jp様のHPの仕様変更やサービス終了した場合、雨雲レーダー端末は使用できなくなる可能性がある
  * ラズパイの詳細なセットアップ方法は、公式サイトや有志の情報サイトも参考にしてください
  * 難易度は、ラズパイ工作経験がある方には楽勝。ラズパイ初見で全く分からないという方には難しい。といったレベル
## ラズパイセットアップ
* Raspberry PiのCPUにヒートシンクを貼り付ける
* Raspberry Pi Imager で Raspberry Pi OS with desktop 32bit (bullseye) をSDカードに書き込む
  * https://www.raspberrypi.com/software/
* Raspberry Pi OS のユーザーやWifi設定などを行う（詳細略）
* Raspberry Pi Configurationの設定
  * Interfaces の SSH, SPI, I2C, Remote GPIO をONにしておく
## ライブラリインストール
* 順にコマンドを実行しながらライブラリインストールする（$は含めず1行ずつ）
   ```
   $ sudo apt update
   $ sudo apt upgrade
   $ sudo apt -y install python3-dev python3-pip libgl1-mesa-dev libopenjp2-7-dev libavcodec-extra58 libavformat58 libswscale5 libgtk-3-dev liblapack3 libatlas-base-dev libopenblas-dev
   $ python3 -m pip install --upgrade pip
   $ pip3 install opencv-python==4.5.1.48
   $ pip3 install numpy
   $ sudo apt install python3-selenium
   $ sudo apt install chromium-chromedriver
   $ pip3 install RPI.GPIO
   $ pip3 install adafruit-circuitpython-rgb-display
   $ pip3 install bs4
   ```
* もしエラー `ImportError: numpy.core.multiarray failed to import` が出る時はこちらのコマンドも実行してみる
   ```
   $ pip3 install -U numpy
   ```
## ソースコード配置と設定
* 初期ユーザーのhomeなど、任意のディレクトリにソースコードをクローンする
   ```
   $ git clone https://github.com/rsna6ce/weather_radar_lcd.git
   ```
* weather_radar_lcd.pyをエディタで開き、29行目付近のコンフィグレーションを設定する
   ```
   #### user configurations ####
   URL_HP = 'https://tenki.jp/radar/3/15/'
   URL_IMG = 'https://imageflux.tenki.jp/large/static-images/radar/{0:04}/{1:02}/{2:02}/{3:02}/{4:02}/00/pref-15-large.jpg'
   ...
   ```
* URL_HP
  * レーダー画像が表示されているHPのURL
  * 全国のページ https://tenki.jp/radar/ にアクセスし、中段付近「各地の雨雲レーダー(実況)」から、雨雲レーダー端末に表示したい地方や県のリンクをクリック
  * 移動したページのURLをセットする
* URL_IMG
  * URL_HPにアクセスし、レーダー画像が表示されているところを右クリックし、画像アドレスをコピーする
  * コピーした画像アドレスの/区切りの末尾、ファイル名をURL_IMGのファイル名(pref-15-large.jpgのところ)にセットする
    * ヒント：千葉県の場合、`pref-15-large.jpg` (15が県の番号）
    * ヒント：関東甲信地方の場合、`area-3-large.jpg`（3が地方の番号）

## 自動起動設定
* ラズパイの電源が起動したときにプログラムが自動起動するように設定する
    ```
   $ crontab -e
   ```
* cronを設定するエディタを選択してからエディタが立ち上がる  
一番下に新しい行を追加する  
ユーザーのhomeにweather_radar_lcdをクローンした場合の例
   ```
   @reboot bash /home/[ユーザー名]/weather_radar_lcd/run_weather_radar_lcd.sh
   ```
* シャットダウン用のバックグラウンドのプログラムを起動登録する
   ```
   $ sudo crontab -e
   ```
* cronを設定するエディタを選択してからエディタが立ち上がる  
一番下に新しい行を追加する  
ユーザーのhomeにweather_radar_lcdをクローンした場合の設定例
   ```
   @reboot python3 /home/[ユーザー名]/weather_radar_lcd/tools/udp_shutdown.py
   ```
## 配線
* ジャンパ線で各デバイスのピンを接続する
  * 配線のピンを間違えた状態で電源を入れると一発でデバイスが故障する場合もある
  * 指差し呼称で接続が合っているか良く確認すること
* ラズパイピン配置（参考）出典: [raspberrypi.org](https://www.raspberrypi.org/documentation/usage/gpio/)
* <img width=640 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/687b129c-a3af-4ca9-8c3a-76dba8b16038>
* 凡例
  * LCD: TFTインチ液晶ディスプレイ タッチパネル 240x320 SPI ILI9341
  * microUSB: マイクロUSB-DIPアダプタ
  * Touch sw: TTP223 静電容量式 タッチ スイッチ

| raspi pin no | raspi pin name | device name | device pin |
| ---: | :--- | :--- | :--- |
| 21 | GPIO9(SPI0 MISO) | LCD | SDO(MISO) |
| 12 | GPIO18 | LCD| LED  |
| 23 | GPIO11(SPI0 SCLK) | LCD | SCK |
| 19 | GPIO10(SPI0 MOSI) | LCD | SDI(MOSI) |
| 18 | GPIO24 | LCD | DC |
| 16 | GPIO23 | LCD | RESET |
| 24 | GPIO8(SPI0 CS0) | LCD | CS |
| 14 | Ground | LCD | GND |
| 17 | 3V3 Power | LCD | VCC |
| 4| 5VPower | microUSB | VBUS |
| 6 | Ground | microUSB | GND |
| 1 | 3V3 Power | Touch sw | VCC |
| 5 | GPIO3(SCL) | Touch sw | I/O |
| 9 | Ground | Touch sw | GND |

* マイクロUSB-DIPアダプタのGNDとVBUSはハンダ付けする
* TTP223 静電容量式 タッチ スイッチのGND, I/O, VCCはハンダ付けする
* <img width=320 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/99f084f1-98bd-4de6-acfb-1d036e1e40c3>

# 組み立て
* 組み立て前に配線を済ませておく
* ケースを3Dプリンターでビルドしておく
  * 前面の装飾用ネジ有り/無しモデルを選択する
* M2x6タッピングビスで液晶パネルを取り付ける
  * <img width=320 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/95ad942a-3cbb-4b27-8dbf-a1e05d455acb>
* Raspberry PiをM2x6タッピングビスで取り付ける
  * 基板の上2本のみでとめているが静的な置物なので強度的には問題ないと考えている
  * <img width=320 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/e485cc94-89b8-4cbe-9db7-bea21a5bd1c9>
* タッチスイッチを上面のスロットにセットする
  * TOUCHの刻印があるほうをケースの外側（上面）に向けてスロットに差し込む
  * <img width=320 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/13822596-a55d-47e1-a05c-7ad3f484e0fc>
* USBアダプタをM2x6タッピングビスで取り付ける
  * ケースの右側、左側に穴があるのでどちらか選択する（写真は正面から見て右に取り付けた例）
  * ネジが回しにくいが奥のネジから取り付けた方が比較的作業しやすい
  * <img width=320 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/82640b2f-c39b-47f5-a0ac-0a67c993f549>
* 正面の装飾用ネジM3x8を取り付ける（任意）
  * 装飾用ネジ不要の場合は装飾用ネジ無しのケースを使用する
  * M3ネジはセルフタップでねじ込む
  * <img width=320 src=https://github.com/rsna6ce/weather_radar_lcd/assets/86136223/e45beb77-ee3f-4155-af23-9ba7a3f20afd>
* 背面は自然な対流で放熱するため、フタはありません

# 操作方法
## 電源ON
* USBアダプタにUSBケーブルを接続する
* USB電源にUSBケーブルを接続する
* 約30秒程度で液晶パネルに準備中の画面が表示される（時間はWifiネットワーク環境による）
## レーダー画像再生
* 上のタッチスイッチをタッチすると再生が始まる
* デフォルトのコンフィグレーション設定では、過去120分の5分ごとのレーダー画像が表示される
## 電源OFF
* 上のタッチスイッチを5秒以上長押しすると電源がOFFになる
* 稼働中いきなりUSBケーブルを引っこ抜く強制電源断は故障の原因になるので非推奨とする
* 画面が消えてからUSBケーブルを抜くこと
## 電源再起動
* 電源OFF操作して画面が消えた状態で、
  * タッチスイッチを1回タッチすると電源が再度立ち上がる
  * またはUSBケーブルを抜き差しして電源を入れれば再度立ち上がる
# Tips
* エラー画面？
  * コンフィグレーションURL_HPに設定したホームページアクセスに2回連続アクセス失敗するとエラー画面が表示される
  * いずれアクセス成功したらエラーは解消される
  * エラーが出ていたとしても内蔵ストレージに格納された雨雲レーダー画像を動画再生することは出来る（最新のレーダー画像とは限らない）
* 画面消灯時間の設定
  * 無操作で30分経過すると液晶のバックライトLEDが消灯する
  * 消灯までの時間は、weather_radar_lcd.pyのuser configurationsのLED_OFF_MINUTEに設定された数値[分]で設定可能
* レーダー画像収集時間の設定
  * 雨雲レーダー画像は5分間隔120分のデータが格納されている
  * 120分より前の画像ファイルは削除される
  * 画像を格納する時間の長さは、weather_radar_lcd.pyのuser configurationsのIMAGE_CACHE_LENGTH_MINUTEの数値[分]で指定可能、最大120分
  * 画像を格納する時間の感覚は、weather_radar_lcd.pyのuser configurationsのIMAGE_CACHE_INTERVAL_MINUTEの数値[分]で指定可能、5分または10分が設定可能
* ログファイル
  * 最大7日分のログファイルを格納している
  * ファイル命名規則はlog/yyyymmdd.logとして格納されている
  * sshなど外部からアクセスしてログファイルを確認することが出来る
   ```
   $ cat weather_radar_lcd/log/20230826.log
   ```