# touchpad-full — 設計・初期書き込み

UniversalStar33専用の一体型タッチパッド基板。現行touchpadプレートと市販TPS43モジュールを、1枚のセンサーPCBに置き換える。

## 回路図

- U1: IQS572-BL-QNR (JLCPCB C3827635)、QFN-28 (4 × 4 mm、0.5 mmピッチ、中央露出パッドなし)。
- J1: 6ピンFPC (C2856796)、TPS43の信号順 RDY / NRST / GND / 3V3 / SCL / SDA。固定端子7・8はGND。
- C1/C2: VDDHIの100 pF・4.7 µF。C3/C4: VREGの100 pF・470 nF。C5: NRSTの100 nF。C6: VDDHIの補助100 nF。
- R1/R2: 4.7 kΩのSCL/SDAプルアップ、通常はDNP。既存メイン基板の2.2 kΩを使用する。単体書き込み時は書き込み側のプルアップを確認し、必要なら外付けする。
- R3～R10: RX各1 kΩ（Azoteq参照回路のノイズ対策用オプションを初版では実装）。R11: 未使用SW_INを100 kΩで3V3へプルアップ。NCピン1/9は未接続。
- E1: RX8本、TX9本、72交点のPCB電極。回路図上の端子番号は1～8=RX0～7、9～17=TX0～8。専用フットプリントはPCBレイアウト工程で作る。
- TP1～TP7: GND、3V3、SDA、SCL、RDY、NRST、PGMの書き込み・診断パッド。

## 初期書き込みと設定

1. [Azoteq IQS5XX-B000 GUI](https://www.azoteq.com/images/stories/software/azoteq_iqs5xxb000_setup.zip) を取得。公式配布ZIP（V2.1.0.41 Setup.exe）のダウンロードは確認済み。インストールと同梱HEXの現物確認は未実施。AZD087 4.3によると、機種ごとのB000 HEXはGUIのインストール先に同梱される。
2. CT210Aを使用し、メイン基板からFPCを外したtouchpad-fullのGND / 3V3 / SDA / SCLを接続する。GUIでの計測にはRDYも接続する。PGM/NRSTは直接書き込み・復旧用に確保する。CT210Aの接続先はAZD026、AZD070の対応表を参照。
3. Azoteq Flash ProgrammerのBootloaderモードでEnter Bootloaderを行い、IQS572用B000 HEXを選んでProgramする。必要に応じてGUIからの自動更新を利用する。
4. GUIで9 TX・8 RX、チャンネル順序、軸方向、ATI、感度、ノイズ抑制を調整する。最終的な電極配線に合わせ、調整した設定をカスタムHEXとして保存し、電源再投入後にも有効になることを検証する。
5. 既存QMKのIQS5xx/TPS43設定（7bit I2C address 0x74、100 kHz）で、起動、カーソル、タップ、スクロール、長時間放置からの復帰を確認する。

IQS572はメーカーでNRFNDとされている。実装発注前に部品在庫、書き込み器の入手性、およびIQS572用HEXの実体を確認する。JLCPCBのPCBAはB000の書き込みとは別工程。

## PCBレイアウト工程への引継ぎ

- 53 × 40 mm、基板左上のKiCad座標(122, 21.6)、既存穴中心(124,25.6)、(173,25.6)、(124,59.6)、(173,59.6)。穴径2.2 mm、既存の1 mm面取りを継承。中央切り欠きを埋める。
- タッチ検出面はTPS43の寸法を目標に外形内で最大化。電極クリアランス、金属ねじ・スペーサーからの距離、オーバーレイ厚0.5 mm、既存メイン基板やケーブルとの立体干渉を確認する。
- 2層PCBを第一候補、4層を代替とし、Azoteq AZD068に従って電極とガード、RX/TX、電源とGND、デジタル配線を設計する。E1の電極フットプリントとU1のランド寸法はPCB段階で検証する。実機未検証。

## PCBレイアウト進捗

- 外形53 × 40 mm、四隅の面取り1 mm、既存の4つのM2取付穴（NPTH径2.2 mm）を維持。板厚1.6 mm、銅箔4層。2層構成ではIC周辺の配線とセンサー電極間のビア配置が競合し、完配線できなかったため4層構成を採用した。
- E1はF.Cuに9 TX × 8 RXの互い違いのダイヤモンド形電極を配置。電極配置範囲43.3 × 38.0 mm、Xピッチ5.4125 mm、Yピッチ4.2222 mm。電極はソルダーマスク下に置き、TX交差部のジャンパ配線は主にIn1.Cuへ移設。In2.Cuも信号配線に利用。電極フットプリントはUniversalStar33:Touchpad_9x8。層間接続ビア周囲に局所的な銅箔の逃げを設けた結果、電極銅箔面積は従来の1192.39 mm²から1187.88 mm²（約0.38%減）となった。
- 裏面にIQS572、抵抗、キャパシタ、FPCコネクタと書き込み用テストパッドを配置。RX直列抵抗8個をICのピン順に対応させてファンアウトし、電源・制御・TX系統を配線した。FPC位置・角度は機械干渉確認後に(143.3,43.7)、135°へ変更。
- 基板の設計ルールは配線幅・クリアランス0.15 mm、基板端クリアランス0.25 mm、ビア径0.6 mm / ドリル径0.3 mm。実装ランドとドリルが重なっていたビア6個はランド外に移設し、SMTランドとビアドリルの重なりがないことを確認した。検出領域直下のベタGNDは入れていない。
- KiCad DRCでは未配線0件、電気的エラー0件、回路図との等価性の問題0件。FPCのシルク警告4件が残る。電極感度の実機評価、立体干渉確認と製造データ作成は後続工程。

## GNDリターン・ノイズ対策

- GNDは従来B.Cuのみの0.15 mm配線であった。In2.Cuに0.50～0.55 mmの並列リターンを配線し、IQS572のVSS周辺からJ1のGND端子・固定端子まで接続。GNDビアは0個から15個に増加。裏面のGND配線もクリアランスに応じ0.20～0.45 mmへ拡幅した。
- B.CuとIn2.Cuに左右対称の外周GNDゾーンを配置。電極の左右端から約0.45 mm離し、左側（X=122.4～126.4 mm）と右側（X=170.6～174.6 mm）に同じ外形を設けた。右側は3個のGNDビアと基板下端のIn2.Cu配線（幅0.4 mm）で既存GNDに接続した。GNDゾーンはセンサー検出面の直下まで延長しない。F.Cu、In1.Cuに全面GND面は設けていない。
- J1からIC側へ0.50 mm幅の3V3内層経路を追加。3V3の既存配線は0.20～0.40 mm、VREGの既存配線は可能な範囲で0.35 mmに拡幅。
- C3（VREGの100pF）を(124.5,48.8)から(127.6,36.0)へ移動してVREG端子への経路を短縮。C6（3V3の100nF）は(124.5,52.6)から(139.2,48.6)へ移動し、FPCコネクタ近傍で電源ノイズを抑える構成。コンデンサ容量とRX直列抵抗値は維持。
- 新設ビアの局所銅箔逃げと端部整形によって、センサー電極銅箔面積は1187.88 mm²から1184.51 mm²へ約0.28%減少。外形、ネジ穴、電極のピッチおよび配置範囲43.3 × 38.0 mmは維持。電極の実際の寄生容量と検出感度については試作後にAzoteq GUIでATI、各チャンネルのベース値、タッチ時delta、長時間放置時の安定性を確認する。
- 最終KiCad DRC未配線0件、電気的エラー0件、回路図との等価性の問題0件、ERC0件。FPCのシルク警告4件。SMTランドとビアドリルの重なり0件。

## Main plate・Top plateとの干渉対策

- Top plateの中央左耳に重なっていたR3、C1、C2、C5をそれぞれ(126.8,33.4)、(126.0,37.2)、(126.0,46.4)、(130.0,35.4)へ移動。現行Top plate材と部品本体の平面重複は0件。直径4 mmの取付用スペーサーおよび中央固定部の部品本体との最小平面距離は2.69 mm（中央左固定部とC2）。
- J1は反対方向へ180°回転し、座標(143.3,43.7)、角度135°。挿入口から既存Main plateの配線穴中心(137.5,49.5)に向かう中心線のずれは0 mm、挿入口から中心まで約4.25 mm。配線穴の形状は8 × 3.5 mmを維持し、J1側に4.5 mm幅のケーブル経路を見込んだ。C6は(142.6,51.2)へ移動し、穴・想定ケーブル経路に部品本体の平面重複なし。
- 既存の4層、GNDベタ、電極配置範囲、外形および取付穴を維持。再配線の局所的な逃げによりセンサー電極銅箔は1184.51 mm²から1178.11 mm²（約0.54%減）。GNDと電源は可能な範囲で拡幅。J1 GNDとTX4電極の引き出しには0.45 mm外径／0.20 mmドリル径のビア2個を採用。他は既存0.6/0.3 mm規格。
- 未配線0件、DRC電気的エラー0件、回路図との等価性の問題0件、ERC0件。既存FPCシルク警告4件。物理的な組立後にはケーブルの曲げ半径、ラッチ操作空間、部品高さ、感度を確認する。

## 左右端の拡張

外形を57 × 40 mmへ拡張した後、左右のキーキャップとの間隔を確保するため各0.5 mm縮小し、外形56 × 40 mmとした。左端X=120.5 mm、右端X=176.5 mm、四隅の面取り1 mmを維持。B.CuとIn2.CuのGNDゾーンも各0.5 mm縮小（左X=120.9～126.4 mm、右X=170.6～176.1 mm）。電極、全取付穴・部品、全配線・ビアの座標とサイズは維持。19.05 mm幅の想定1Uキーキャップ外端との水平距離は左右公称0.575 mm。未配線0件、DRC電気的エラー0件、回路図との等価性の問題0件。

## 参照資料

- [IQS572製品ページ](https://www.azoteq.com/product/iqs572-b000/)
- [IQS572参照回路](https://www.azoteq.com/images/stories/pdf/IQS572%20Reference%20Schematic.pdf)
- [IQS5xx-B000データシート](https://www.azoteq.com/images/stories/pdf/iqs5xx-b000_trackpad_datasheet.pdf)
- [AZD087 - Setup and User Guide](https://www.azoteq.com/images/stories/pdf/AZD087%20-%20IQS5xx-B000%20Setup%20and%20User%20Guide.pdf)
- [AZD026 - USB Dongle Overview](https://www.azoteq.com/images/stories/pdf/azd026_configuration_tools_overview.pdf)
- [AZD070 - Programming and Data Streaming Guide](https://www.azoteq.com/images/stories/pdf/azd070_iqs5xx_programming_and_data_streaming_guide.pdf)
- [AZD068 - Trackpad Design Guidelines](https://www.azoteq.com/images/stories/pdf/azd068-general_trackpad_design_guidelines_v4.0.pdf)
- [TPS43モジュールデータシート](https://www.azoteq.com/images/stories/pdf/proxsense_i2c_trackpad_datasheet.pdf)
