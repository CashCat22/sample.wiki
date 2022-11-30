SDK接⼊推荐使⽤aar的⽅式进⾏接⼊，请解压提供的⼴告SDK，在压缩包中找到cashcat-sdk-release-xxx.aar。 
接⼊过程中可参考压缩包中的SDKDemo进⾏使⽤，具体说明如下。

## 导入aar及SDK依赖包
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

## 兼容性说明
![Dingtalk_20221130143847](https://user-images.githubusercontent.com/119383062/204725485-14f674a5-e8c3-4431-88c2-b77a01671a72.jpg)

