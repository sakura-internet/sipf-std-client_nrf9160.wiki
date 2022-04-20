# Logging(J-Link RTT)出力の表示について

J-Linkを接続している場合、[J-Link RTT Viewer](https://www.segger.com/products/debug-probes/j-link/tools/rtt-viewer/)で[ZephyrOSのLogging](https://docs.zephyrproject.org/latest/services/logging/index.html)による出力を見ることができます。

## 接続方法

**1. ターゲットボードとPCをJ-Linkで接続する**

**2. J-Link RTT Viewerを起動する**

**3. FileメニューからConnectを選択**  
![image](https://user-images.githubusercontent.com/13743353/164145676-15fffcf5-e102-4d93-9ae7-238efe9f274f.png)

**4. ConfigurationダイアログでOKボタンを押し接続する**  
![image](https://user-images.githubusercontent.com/13743353/164145879-1313b23f-2284-43ad-b61a-2105826cdabd.png)

※複数のJ-Linkが接続されている場合、選択ダイアログが表示されるので対象のJ-Linkを選択する  
![image](https://user-images.githubusercontent.com/13743353/164146127-d24927f9-c969-4fcf-a74c-2cdca41fa50d.png)

**5. All TerminalsタブにRTT出力が表示される**  
![image](https://user-images.githubusercontent.com/13743353/164146445-55b2430c-3c45-4494-b63f-ed7cb2cbb4f7.png)


## ログレベル

ビルド済みイメージではログレベルは`LOG_LEVEL_ERR`に設定されており、エラーログのみ出力されます。

出力対象のログレベルを変更したい場合は、プロジェクト設定ファイルの`CONFIG_*_LOG_LEVEL_*`変数を有効(`y`)にしたレベル以上のログを出力します。  

```
# Application Log Levels

CONFIG_SIPF_LOG_LEVEL_DBG=y
#CONFIG_SIPF_LOG_LEVEL_INF=y
#CONFIG_SIPF_LOG_LEVEL_ERR=y

CONFIG_FOTA_LOG_LEVEL_DBG=y
#CONFIG_FOTA_LOG_LEVEL_INF=y
#CONFIG_FOTA_LOG_LEVEL_ERR=y

CONFIG_GNSS_LOG_LEVEL_DBG=y
#CONFIG_GNSS_LOG_LEVEL_INF=y
#CONFIG_GNSS_LOG_LEVEL_ERR=y
```

**例: prj.conf.productionを編集、sipf, fota, gnssの各ログのDEBUGレベル以上のログを出力する設定に変更**
