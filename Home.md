# sipf-std-client_nrf9160
## はじめに
sipf-std-client_nrf9160は[さくらのモノプラットフォーム](https://iot.sakura.ad.jp/platform/)の標準クライアントファームウェアです。   
Nordic Semiconductor社のLTE-M/NB IoT搭載SoC [nRF9160](https://www.nordicsemi.com/Products/nRF9160?lang=ja-JP) をターゲットにしています。

### できること
UARTから[コマンド](commands)を送ることで、さくらのモノプラットフォームへの認証、オブジェクトの送信が行えます。

UARTの接続設定は以下のとおりです。

| 設定項目 | 設定値 |
|---|---|
| ボーレート | 115200pbs |
| データ | 8bit |
| ストップ | 1bit |
| パリティ | なし |
| フロー制御 | なし |

### 対象デバイス
- さくらインターネットセキュアモバイルコネクト評価ボート
  - M5Stack モジュール : SCO-M5SNRF9160 rev.B
  - 24pin DIP基板 : SCM-LTEM1NRF rev.B
- Nordic Semiconductor社 nRF9160評価ボード(v0.4.0より)
  - [nRF9160 DK](https://www.nordicsemi.com/Products/Development-hardware/nrf9160-dk)
  - [Nordic Thingy:91](https://www.nordicsemi.com/Products/Development-hardware/Nordic-Thingy-91)

### リリース
- [v0.1.0](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/BETA1_v0.1.0) (beta1_v0.1.0_210706.073149) - クローズドβ1向け
- [v0.2.0](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/BETA2_v0.2.0) (beta2_v0.2.0_211012.103522) - クローズドβ2向け
- [v0.3.0](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/v0.3.0) (v0.3.0_211119.113155) - 複数オブジェクト送信対応 / FOTAバージョン指定対応
- [v0.3.1](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/v0.3.1) (v0.3.1_211119.114714) - 受信オブジェクトパラメータ順変更
- [v0.4.0](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/v0.4.0) (v0.4.0) - β4以降のファイル送受信機能対応 / ターゲットボード追加
- [v0.4.1](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/v0.4.1) (v0.4.1) - v0.4.0の不具合を修正
- [v0.4.2](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/v0.4.2) (v0.4.2) - `$$FGET`コマンドの不具合を修正

## 機能
- [IPアドレス(SIM)認証](ip_auth)
- [オブジェクト送受信](object_client)
- [ファイル送受信](file_client)
- [FOTA](fota)

## リファレンス
- [起動シーケンス](boot_sequence)
- [コマンド](commands)
- [レジスタ](registers)

## 補足情報

- [Logging(J-Link RTT)出力の表示について](jlink_rtt_view)

## 対象デバイスに固有の事項

### SCO-M5SNRF9160 rev.B / SCM-LTEM1NRF rev.B

`WAKE_IN` 端子をSoftwareReest要求ピンとして使用してます。

`WAKE_IN` 端子をHIにすることでソフトウェアリセットを実行します。  
数ms程度、HIを維持した後、LOに戻してください。

注) Software Resetの実行を要求ピンなのでHIを維持してもリセット状態を継続しません。
