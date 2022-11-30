集成CashCat SDK并创建广告投放后，必须调用BDManager.getStance().init()，然后发送任何广告请求。

请在您应⽤主进程的 Application onCreate() ⽅法中调⽤以下代码来初始化⼴告sdk。

    public class DemoApp extends Application {
    
        @Override
        public void onCreate() {
            super.onCreate();
            //必要：应用设置
            BDAdvanceConfig.getInstance()
            .setAppName("测试")         // 1.设置应用名
            .setDebug(true);            // 2.如果需要，打开日志调试
            
            // 必要：SDK初始化 ，appid，后台获取
            BDManager.getStance().init(this, "e4524c9e54e943d1adcda6c0bd711e8a");
        }
    }
