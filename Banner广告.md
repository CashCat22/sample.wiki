> Banner广告(横幅广告)位于app顶部、中部、底部任意一处，展现场景非常灵活。可点击关闭按钮关闭。

    public class DispatchBannerAdActivity extends Activity{
        private ViewGroup container;
        private BDAdvanceBannerAd bdAdvanceBannerAd;
        
        @Override
        protected void onCreate(@Nullable Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_dispatch_banner_ad);
            container = findViewById(R.id.fl_ad_container);
            
            loadBannerAd();
        }
        
        private void loadBannerAd() {
            //1.创建banner广告
            //adContainer 展示广告父容器
            //adspotId  广告位ID，后台创建
            bdAdvanceBannerAd = new BDAdvanceBannerAd(Activity activity, ViewGroup adContainer, String adspotId);
            // 设置banner宽高，默认320*50，单位dp
            bdAdvanceBannerAd.setCsjAcceptedSize(0, 0);
            //2.设置回调
            bdAdvanceBannerAd.setBDAdvanceBannerListener(new BDAdvanceBannerListener() {     
                //点击了关闭按钮，可以移除横幅⼴告
                @Override
                public void onDislike() {
                    
                }
                //广告加载成功
                @Override
                public void onAdSuccess() {
                    // showAd 展示广告
                    if (bdAdvanceBannerAd != null && bdAdvanceBannerAd.isAdReady()) {
                        bdAdvanceBannerAd.showAd();
                    }
                }
                //广告展示
                @Override
                public void onAdShow() {
                }
                //广告加载失败
                @Override
                public void onAdFailed(int code, String errMsg) {              
                }
                //广告被点击
                @Override
                public void onAdClicked() {
                }
                //deeplink, 是否成功唤醒
                @Override
                public void onDeeplinkCallback(boolean isSuccess) {
                }
            });
        
            //3.加载广告
            bdAdvanceBannerAd.loadAD();  
        }
        
        @Override
        protected void onDestroy() {
            super.onDestroy();
            //4.activity销毁后调用destroy
            if (bdAdvanceBannerAd!= null)bdAdvanceBannerAd.destroy(); 
        }
    } 