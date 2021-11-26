# sipf-std-client_nrf9160
## はじめに
sipf-std-client_nrf9160は`さくらのモノプラットフォーム`の標準クライアントファームウェアです。   
Nordic Semiconductor社のLTE-M/NB IoT搭載SoC [nRF9160](https://www.nordicsemi.com/Products/nRF9160?lang=ja-JP) をターゲットにしています。

### できること
UARTから[コマンド](commands)を送ることで`さくらのモノプラットフォーム`への認証、オブジェクトの送信が行えます。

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

### リリース
- [v.0.1.0](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/BETA1_v0.1.0) (beta1_v0.1.0_210706.073149) - クローズドβ1向け
- [v.0.2.0](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/BETA2_v0.2.0) (beta2_v0.2.0_211012.103522) - クローズドβ2向け
- [v.0.3.0](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/v0.3.0) (v0.3.0_211119.113155) - 複数オブジェクト送信対応 / FOTAバージョン指定対応
- [v.0.3.1](https://github.com/sakura-internet/sipf-std-client_nrf9160/releases/tag/v0.3.1) (v0.3.1_211119.114714) - 受信オブジェクトパラメータ順変更

### クローズドβサービス向けの仕様について
現時点ではクローズドβサービス向けに限定的な仕様となっています。   
今後、正式リリースに向けて仕様が変更となりますのでご了承ください。

## 機能
- [IPアドレス(SIM)認証](ip_auth)
- [オブジェクト送受信](object_client)
- [FOTA](fota)

## リファレンス
- [起動シーケンス](boot_sequence)
- [コマンド](commands)
- [レジスタ](registers)
