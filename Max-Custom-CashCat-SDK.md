## SDK下载地址：
http://fcdn.cashcatads.com/sdk/global_max_demo1.1.0.101.zip

## 第一步：导入aar及SDK依赖
    implementation("com.applovin:applovin-sdk:+@aar")
    //cashcat sdk
    implementation files('libs/cashcat-sdk-release-1.1.0.101.aar')
    implementation files('libs/cashcat_adapter-release.aar')
    //茄子SDK及适配包
    implementation "com.myadsget:san-sdk:3.12.7.8.1"
    implementation files('libs/san-cashcat-plugin-3.12.7.8.1-1.1.0.aar')

## 第二步：max自定义广告平台Adapter实现说明
CashCat-Max插件已实现“max自定义广告平台Adapter”，开发者按第一步导入即可。
或者参考Max官方文档：https://dash.applovin.com/documentation/mediation/auctions/custom-adapter-android。

**相关实现说明如下：**

在Manage Network -->> Network Type-->>SDK-->>Android / Fire OS Adapter Class Name

配置如下 
$\color{red}{com.cashcat.max.adapter.CashCatNetworkAdapter}$

![image](https://user-images.githubusercontent.com/119383062/204950687-94aa52bb-d22b-404b-82cb-320a5499faeb.png)
![image (1)](https://user-images.githubusercontent.com/119383062/204950702-5c9580a4-d1f4-4e19-9268-efc1c586f566.png)

## 第三步：max广告位配置自定义参数
将CashCat的APPID和广告位ID配置如下，
$\color{red}{建议在接入调试阶段，将CPM Price优先级设置为最高。}$

![image (2)](https://user-images.githubusercontent.com/119383062/204952092-b84aa509-b823-4e83-9582-c3b0c6fa8dd1.png)
![image (3)](https://user-images.githubusercontent.com/119383062/204952101-2c2e015e-7853-407a-9a74-f2e63be63182.png)

## 第四步：自测验证
**1- 在上述第三步，将CPM Price优先级设置为最高。**

**2- 重新启动APP，logcat打印以下日志，表示SDK接入成功。若没有，请检查第一步、第二步SDK接入及max后台配置是否正确。**

    E/CashCatNetworkAdapter: ---CashCatNetworkAdapter initialize

**3- logcat打印如下日志，表示max后台参数配置成功。如没有，请检查第二步、第三步max后台配置是否正确。**

    D/AppLovinSdk: [MediationDebuggerListAdapter] 
        ========== MEDIATION DEBUGGER ==========
        ========== APP INFO ==========
        Dev Build - true
        Test Mode - disabled
        Target SDK - 28
        ========== MAX ==========
        SDK Version - 11.5.5
        Plugin Version - None
        Ad Review Version - 4.7.2
        ========== PRIVACY ==========
        Age Restricted User - No value set
        Has User Consent - No value set
        "Do Not Sell" - No value set
        ========== NETWORKS ==========
        ---------- APPLOVIN_NETWORK ----------
        Status  - COMPLETE
        SDK     - 11.5.5
        Adapter - 11.5.5
        ========== AD UNITS ==========
        ---------- cc_banner ----------
        Identifier - 69790485a52011b3
        Format     - BANNER
        ---------- cc_inter ----------
        Identifier - d9396a83f848d4d0
        Format     - INTER
        ---------- cc_reward ----------
        Identifier - a3284b7f494fd092
        Format     - REWARDED
        ========== END ==========

**4- 验证广告是否加载成功，如果广告加载失败**

* $\color{gray}{检查以上配置是否正确}$
* $\color{gray}{使用}$ $\color{red}{CashCatSdk}$ $\color{gray}{过滤log日志，排查具体失败原因。}$

## 常见问题排查
**java.net.UnknownServiceException: CLEARTEXT communication to *** not permitted by network**

    <application android:usesCleartextTraffic="true" >
    
        ...
    </application>

## 修订历史
### v1.1.0.101（2022.11.30）

1-添加茄子广告渠道，支持动态集成<br/>
2-SDK优化

### v1.0.1（2022.11.14）

1-SDK优化

### v1.0.0（2022.09.12）

1-适配max: 插屏、激励视频、banner
