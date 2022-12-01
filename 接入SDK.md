SDK接⼊推荐使⽤aar的⽅式进⾏接⼊，在[app/libs](https://github.com/CashCat22/sample/tree/main/app/libs) 中找到cashcat-sdk-release-xxx.aar。 接⼊过程中可参考[SDKDemo](https://github.com/CashCat22/sample)进⾏使⽤，具体说明如下。

### 导入aar及SDK依赖包
将SDK内的 aar文件 复制到 App/libs 文件夹(没有的话须手动创建), 并将以下代码添加到您 App 的build.gradle中；

    repositories {
        flatDir {
            dirs 'libs'
        }
    }
    
    dependencies {
    
        //必须---可使用Androidx或者v7包
        implementation 'androidx.appcompat:appcompat:1.1.0'
        //implementation 'com.android.support:appcompat-v7:28.0.0'
    
        //必须---GAID
        implementation 'com.google.android.gms:play-services-ads:15.0.0'
        //必须---CashCatSDK
        implementation(name: 'cashcat-sdk-release-1.1.0', ext: 'aar')
    }

#### 兼容性说明
<table>
	<tr >
	    <td>Android版本适配范围</td>
	    <td>minSdkVersion: 16,<br />targetSdkVersion: 28,</td>
	</tr>
	<tr >
	    <td>androidx.appcompat版本</td>
	    <td>如若使用androidx版本，请在工程中引用androidx.appcompat版本 <br />
                在项目中的gradle.properties新增配置：<br />
                android.enableJetifier=true <br />
                android.useAndroidX=true</td>
	</tr>
	<tr >
	    <td>android.support-v7版本</td>
	    <td>如若使用v7版本，在工程中引用的android.support版本 ，请使用24.2.0以及以上版本 </td>
	</tr>
</table>

#### 崩溃日志收集说明
> SDK内部实现了Thread.UncaughtExceptionHandler接口，用于收集崩溃日志，为了获得更好的服务，
建议开发者可采用如下步骤处理：

    //第一步： 获取系统默认的UncaughtException处理器
    mDefaultHandler = Thread.getDefaultUncaughtExceptionHandler();
    //第二步： 设置该CrashHandler为程序的默认处理器，并处理捕获异常的逻辑
    Thread.setDefaultUncaughtExceptionHandler(this);
    @Override
    uncaughtException(Thread thread, Throwable ex){
        APP处理逻辑
    }
    //第三步： 将捕获到的异常传递给系统默认的异常处理器来处理
    mDefaultHandler.uncaughtException(thread, ex);

### 添加权限
> 接⼊此SDK，需要相关权限，请在您的App的AndroidManifest.xml⽂件中，添加如下权限：

    <!--必要权限-->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

$\color{red}{相关权限说明， ⻅下表：}$

<table>
	<tr>
	    <th>权限名称</th>
	    <th>⽤途</th>
	    <th>缺失导致问题</th>
            <th>是否必须</th>
	</tr >
	<tr >
	    <td>INTERNET</td>
	    <td>⽹络访问权限</td>
	    <td>⽆法访问⽹络。拉取不到⼴告</td>
	    <td>是</td>
	</tr>
	<tr >
	    <td>ACCESS_NETWORK_STATE</td>
	    <td>访问⽹络状态：检测当前⽹络状态是2G、3G、4G还是WiFi</td>
	    <td>⽆法获取⽹络状况。严重影响⼴告填充率</td>
	    <td>是</td>
	</tr>
</table>

### AndroidManifest.xml配置
    <application android:usesCleartextTraffic="true" >
  
        <activity
            android:name="com.wgs.sdk.activity.WebActivity"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
            android:screenOrientation="portrait" />
    </application>

### 代码混淆配置
> 请确保您的应⽤打包混淆时，请在混淆配置⽂件添加如下配置：

    -keep class com.wgs.sdk.**{ *;}
    -keep class com.dhcw.sdk.**{*;}

