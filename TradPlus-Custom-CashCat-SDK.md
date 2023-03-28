## SDK下载地址：
http://fcdn.cashcatads.com/sdk/cashcat_tradplus_demo1.1.3.zip

## 第一步：导入aar及SDK依赖
    //CashCat SDK及适配包
    implementation files('libs/cashcat_adapter-release.aar')
    implementation files('libs/cashcat-sdk-release-1.1.3.aar')
    
    // TradPlus SDK
    implementation "com.tradplusad:tradplus:9.3.0.1"

## 第二步：TradPlus自定义广告平台Adapter实现说明
> cashcat_adapter-release.aar插件已实现“自定义广告平台Adapter”，开发者按第一步导入即可。
开发者可参考TradPlus安卓接入指南，“高级功能说明---自定义广告平台”章节。
相关实现说明如下：

<table>
    <tr>
        <th>广告类型</th>
        <th>类名</th>
    </tr>
    <tr>
        <td>激励视频</td>
        <td>com.cashcat.adapter.tradplus.CashCatRewardVideoAdapter</td>
    </tr>
    <tr>
        <td>插屏广告</td>
        <td>com.cashcat.adapter.tradplus.CashCatInterstitialAdapter</td>
    </tr>
    <tr>
        <td>原生广告</td>
        <td>com.cashcat.adapter.tradplus.CashCatNativeAdapter</td>
    </tr>
    <tr>
        <td>横幅广告</td>
        <td>com.cashcat.adapter.tradplus.CashCatBannerAdapter</td>
    </tr>
    <tr>
        <td>开屏广告</td>
        <td>com.cashcat.adapter.tradplus.CashCatSplashAdapter</td>
    </tr>
</table>

## 第三步：TradPlus后台配置
1、开发者在TradPlus后台，添加“广告平台”

![CCE9EB82-CDD1-4cdf-8259-4BCED5FCD5AF](https://user-images.githubusercontent.com/119383062/223607464-5f40a0e7-e7c1-4e24-9963-b44725de7ec7.png)

2、编辑广告平台，填入cashcat_adapter-release实现的Adapter类名

![Dingtalk_20230308110314](https://user-images.githubusercontent.com/119383062/223609161-e1bdf869-bf0a-41af-84c1-9233e3efee09.jpg)

3、在TradPlus“应用管理”模块，添加创建的“自定义广告平台”

* 选择对应的广告类型，点击**添加广告源**；
* 找到刚才创建好的“自定义广告平台“，并配置CashCat对应的 appId 和 placemntId 格式如下：

    {
        "placemntId": "广告位id",
        "appId": "应用id"
    }

**注：字段名必须一致，“appId” 和 “placemntId” 即 应用 ID和 广告位ID，从管理后台查看**

![Dingtalk_20230308111130](https://user-images.githubusercontent.com/119383062/223610209-a35a2bc0-73bd-470b-834f-96de7bdf6539.jpg)

## 附：开发者自定义
> _开发者可使用SDK压缩包中的cashcat_adapter工程，自定义adapter的实现及包名修改。_

## [修订历史](https://github.com/CashCat22/sample/wiki/%E4%BF%AE%E8%AE%A2%E5%8E%86%E5%8F%B2) 
