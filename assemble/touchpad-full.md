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
- 裏面にIQS572、抵抗、キャパシタ、FPCコネクタと書き込み用テストパッドを配置。RX直列抵抗8個をICのピン順に対応させてファンアウトし、電源・制御・TX系統を配線した。FPC位置・角度は従来の(140.5,43.4)、-45°を維持。
- 基板の設計ルールは配線幅・クリアランス0.15 mm、基板端クリアランス0.25 mm、ビア径0.6 mm / ドリル径0.3 mm。実装ランドとドリルが重なっていたビア6個はランド外に移設し、SMTランドとビアドリルの重なりがないことを確認した。検出領域直下のベタGNDは入れていない。
- KiCad DRCでは未配線0件、電気的エラー0件、回路図との等価性の問題0件。FPCのシルク警告4件が残る。GNDリターン・ノイズ対策の最適化、電極感度の実機評価、立体干渉確認と製造データ作成は後続工程。

## 参照資料

- [IQS572製品ページ](https://www.azoteq.com/product/iqs572-b000/)
- [IQS572参照回路](https://www.azoteq.com/images/stories/pdf/IQS572%20Reference%20Schematic.pdf)
- [IQS5xx-B000データシート](https://www.azoteq.com/images/stories/pdf/iqs5xx-b000_trackpad_datasheet.pdf)
- [AZD087 - Setup and User Guide](https://www.azoteq.com/images/stories/pdf/AZD087%20-%20IQS5xx-B000%20Setup%20and%20User%20Guide.pdf)
- [AZD026 - USB Dongle Overview](https://www.azoteq.com/images/stories/pdf/azd026_configuration_tools_overview.pdf)
- [AZD070 - Programming and Data Streaming Guide](https://www.azoteq.com/images/stories/pdf/azd070_iqs5xx_programming_and_data_streaming_guide.pdf)
- [AZD068 - Trackpad Design Guidelines](https://www.azoteq.com/images/stories/pdf/azd068-general_trackpad_design_guidelines_v4.0.pdf)
- [TPS43モジュールデータシート](https://www.azoteq.com/images/stories/pdf/proxsense_i2c_trackpad_datasheet.pdf)
