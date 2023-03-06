## SDK下载地址：
http://fcdn.cashcatads.com/sdk/cashcat_topon_demo1.1.1.zip

## 第一步：导入aar及SDK依赖
    //CashCat
    implementation files('libs/cashcat_topon-release.aar')
    implementation files('libs/cashcat-sdk-release-1.1.2.aar')
    
    //topon相关（根据APP接入情况选择导入）
    implementation(name: 'anythink_core', ext: 'aar')
    implementation(name: 'anythink_banner', ext: 'aar')
    implementation(name: 'anythink_interstitial', ext: 'aar')
    implementation(name: 'anythink_rewardvideo', ext: 'aar')
    implementation(name: 'anythink_splash', ext: 'aar')

## 第二步：topon自定义广告平台Adapter实现说明
> cashcat-topon插件已实现“自定义广告平台Adapter”，开发者按第一步导入即可。
开发者可参考topon接入文档，“Android高级设置说明---自定义广告平台”章节。
相关实现说明如下：

<table>
    <tr>
        <th>广告形式</th>
        <th>类名</th>
    </tr>
    <tr>
        <td>激励视频</td>
        <td>com.cashcat.adapter.toponad.CashCatRewardVideoAdapter</td>
    </tr>
    <tr>
        <td>插屏广告</td>
        <td>com.cashcat.adapter.toponad.CashCatInterstitialAdapter</td>
    </tr>
    <tr>
        <td>横幅广告</td>
        <td>com.cashcat.adapter.toponad.CashCatBannerAdapter</td>
    </tr>
    <tr>
        <td>信息流广告</td>
        <td>com.cashcat.adapter.toponad.CashCatNativeAdapter</td>
    </tr>
    <tr>
        <td>开屏广告</td>
        <td>com.cashcat.adapter.toponad.CashCatSplashAdapter</td>
    </tr>
</table>

## 第三步：topon后台配置
1、开发者在topon后台，添加“广告平台”

![image (1)](https://user-images.githubusercontent.com/119383062/204947757-2cc02266-870d-43a5-8c0f-aafdacf4529d.png)

2、选择“自定义广告平台”

![image (2)](https://user-images.githubusercontent.com/119383062/204947870-f06759e6-70ee-4b4d-aedb-dc73bc6c974e.png)

3、填入CashCat-Topon实现的Adapter类名
> _可参考第二步实现说明，开发者也可以自己实现，并填写对应的Adapter类名_

![image (3)](https://user-images.githubusercontent.com/119383062/204948051-ccebca2e-a993-431b-9763-185a45d3ee6d.png)

示例如下：

![image (4)](https://user-images.githubusercontent.com/119383062/204948102-35c26b69-81c1-47f7-b9a4-72a8f4921c80.png)

4、在Topon“聚合管理”模块，给广告位添加广告源，并配置CashCat对应的 app_id 和 adp_id 格式如下：

    {
        "adp_id": "广告位id",
        "app_id": "应用id"
    }

**注：字段名必须一致，“app_id” 和 “adp_id” 即 应用 ID和 广告位ID，从管理后台查看**

![image (5)](https://user-images.githubusercontent.com/119383062/211251121-f892be69-44d0-4c7e-9ae0-9387e3526144.jpg)

## 附：开发者自定义
> _开发者可使用SDK压缩包中的cashcat_topon工程，自定义adapter的实现及包名修改。_

## 修订历史
### v1.1.2（2023.03.06）

1-支持跳转外部浏览器下载<br/>
2-SDK优化

### v1.1.1（2022.12.19）

1-激励视频优化

### v1.1.0（2022.12.01）

1-添加isAdReady()方法，判断当前是否存在可展示的广告<br/>
2-新增错误码-1004（没有初始化）<br/>
3-SDK优化

### v1.0.1（2022.11.14）

1-SDK优化

### v1.0.0（2022.10.26）

1-适配topon: 开屏、插屏、激励视频、banner
2-CashCat-v1.0.0

