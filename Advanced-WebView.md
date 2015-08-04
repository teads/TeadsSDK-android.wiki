###Summary
- [External WebViewClient](#external-webviewclient)
- [WebViewClient listener](#webviewclient-listener)
- [WebView scroll listener](#webview-scroll-listener)
- [Delegate events via JavascriptInterface](#delegate-events-via-javascriptinterface)
- [Custom scrollable view](#custom-scrollable-view)
- [Parent view](#parent-view)
- [Reusing TeadsNativeVideo](#reusing-teadsnativevideo)

###Advanced WebView

Due to the possibility of implementation of the WebView, we have expose inner interface to allow you to keep you're own implementation of you're WebView and use the Teads SDK. 

Each case will go deeper in the implementation, we recommend to use each case only if necessary. 


####External WebViewClient
If you have your own **WebViewClient** setted to the WebView, you have to pass it to the TeadsNativeVideo constructor. you just have to add a Teads Configuration (could be null) and your webViewClient as the two last parameters. 

```java
    /**
     * Create a new Teads Ad and prepare view and configuration.
     * Use this constructor only for inRead and inBoard.
     *
     * @param activity the current activity
     * @param webView Webview to place the Ad in. If it's not an instance of
     *                TeadsObservableWebView, don't forget to call getWebViewScrollListener() on the right moment.
     * @param placementId the placement Id
     * @param nativeVideoContainerType Ad format
     * @param teadsNativeVideoEventListener (optional) callback listener
     * @param teadsConfiguration teads settings (Nullable)
     * @param webViewClient Nullable. WebViewClient to be notified by Teads Client. The original  client will be deleted and replace by Teads Client.
     */
    public TeadsNativeVideo(
            Activity activity,
            WebView webView,
            String placementId,
            NativeVideoContainerType nativeVideoContainerType,
            TeadsNativeVideoEventListener teadsNativeVideoEventListener,
            TeadsConfiguration teadsConfiguration,
            @Nullable WebViewClient webViewClient);
```


####WebViewClient listener
If you need implementation of your WebView did not support `WebView.setWebViewClient(WebViewClient)`, as the Scroll Listener, you can delegate the TeadsNativeVideo necessary event to the correct listener. 

In your WebViewClient, override or complete the following methods : 
```java
  @Override
  public boolean shouldOverrideUrlLoading(WebView view, String url) {
      if(mTeadsNativeVideo.getWebViewClientListener() != null){
          mTeadsNativeVideo.getWebViewClientListener().shouldOverrideUrlLoading(view, url);
      }
      return false;
  }

  @Override
  public void onPageFinished(WebView view, String url) {
      if(mTeadsNativeVideo.getWebViewClientListener() != null){
          mTeadsNativeVideo.getWebViewClientListener().onPageFinished(view, url);
      }
  }
```

The main part is to call `mTeadsNativeVideo.getWebViewClientListener().shouldOverrideUrlLoading(view, url);` and `mTeadsNativeVideo.getWebViewClientListener().onPageFinished(view, url);`. **If you don't call this methods, the ad/video will not be shawn.**

To instanciate the TeadsNativeVideo with your own WebView, you have to use this constructor:
```java
    /**
     * Create a new Teads Ad and prepare view and configuration.
     * Use this constructor only for inRead and inBoard.
     *
     * @param activity the current activity
     * @param webView Webview to place the Ad in. If it's not an instance of
     *                TeadsObservableWebView, don't forget to call getWebViewScrollListener() on the right moment.
     * @param placementId the placement Id
     * @param nativeVideoContainerType Ad format
     * @param teadsNativeVideoEventListener (optional) callback listener
     * @param teadsConfiguration teads settings (Nullable)
     * @param webViewClient Nullable. WebViewClient to be notified by Teads Client. The original  client will be deleted and replace by Teads Client.
     */
    public TeadsNativeVideo(
            Activity activity,
            WebView webView,
            String placementId,
            NativeVideoContainerType nativeVideoContainerType,
            TeadsNativeVideoEventListener teadsNativeVideoEventListener,
            TeadsConfiguration teadsConfiguration,
            @Nullable WebViewClient webViewClient);
```


####WebView scroll listener
The default constructor for inRead/inBoard in a WebView need that you use a `TeadsObservableWebView`. If you can't use the `TeadsObservableWebView`, you have to call listener to `TeadsNativeVideo` to delegate scroll event: 

Override `public void onScroll(int l, int t)` and call `mTeadsNativeVideo.getWebViewScrollListener().onScroll(l, t);` as in this example : 

```java

    ((YourObservableWebView)mViewGroup).setOnScrollChangedCallback(new YourObservableWebView.OnScrollChangedCallback() {
        @Override
        public void onScroll(int l, int t) {
            if (mTeadsNativeVideo.getWebViewScrollListener() != null) {
                mTeadsNativeVideo.getWebViewScrollListener().onScroll(l, t);
            }

        }
    });

```

**If you don't call `mTeadsNativeVideo.getWebViewScrollListener().onScroll(l, t);` no Ad will be displayed.**

To instanciate the TeadsNativeVideo without a TeadsObservableWebView, use this constructor : 
```java
    /**
     * Create a new Teads Ad and prepare view and configuration.
     * Use this constructor only for inRead and inBoard.
     *
     * @param activity the current activity
     * @param webView Webview to place the Ad in. If it's not an instance of
     *                TeadsObservableWebView, don't forget to call getWebViewScrollListener() on the right moment.
     * @param placementId the placement Id
     * @param nativeVideoContainerType Ad format
     * @param teadsNativeVideoEventListener (optional) callback listener
     * @param teadsConfiguration teads settings (Nullable)
     * @param webViewClient Nullable. WebViewClient to be notified by Teads Client. The original  client will be deleted and replace by Teads Client.
     */
    public TeadsNativeVideo(
            Activity activity,
            WebView webView,
            String placementId,
            NativeVideoContainerType nativeVideoContainerType,
            TeadsNativeVideoEventListener teadsNativeVideoEventListener,
            TeadsConfiguration teadsConfiguration,
            @Nullable WebViewClient webViewClient);
```



####Delegate events via JavascriptInterface
If you want to pass events from WebView to Android native code, you have to register a JavascriptInterface. In some case (eg. crossplatform app with WebView), the Teads SDK cannot register the Interface. The result will be that any format will not be displayed. Is this case you have to delegate events to Teads SDK. 

1. To intercept javascript events, register an inteface with `TeadsSDK` name. 
    ```java
    mWebView.addJavascriptInterface(this, "TeadsSDK");
    ```

2. Implement TeadsJavascriptInterface, and passed it to the first parameter of `addJavascriptInterface` (see full example below).
    
3. Call on each Overriden methods `mTeadsNativeVideo.getTeadsJavascriptInterface().methodsName();` and replace `methodsName` by the overriden method name. 

    **Full example :**
    ```java
    public class YourActivity extends Activity implements TeadsJavascriptInterface {

        ...

        WebView mWebView;
        TeadsNativeVideo mTeadsNativeVideo;
        ...


        /**
        * - Callback invoked by teads js when lib is injected and ready for processing.
        */
        @Override
        @JavascriptInterface
        public void onTeadsJsLibReady(){
            mWebView.getActivity().runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    mTeadsNativeVideo.getTeadsJavascriptInterface().onTeadsJsLibReady();
                }
            });
        }

        /**
        * - Called when the HTML placeholder has been inserted into DOM
        *
        * - @param top pixel value (web)
        * - @param left pixel value (web)
        * - @param bottom pixel value (web)
        * - @param right pixel value (web)
        * - @param pixelRatio corresponding to screen ratio
        */
        @Override
        @JavascriptInterface
        public void onInitialContainerPosition(int top, int left,
                                               int bottom, int right,
                                               float pixelRatio){
            mWebView.getActivity().runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    mTeadsNativeVideo.getTeadsJavascriptInterface().onInitialContainerPosition(top, left, bottom, right, pixelRatio);
                }
            });

        }

        @Override
        @JavascriptInterface
        public void onPlaceholderOffsetComputed(int position){
            mWebView.getActivity().runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    mTeadsNativeVideo.getTeadsJavascriptInterface().onPlaceholderOffsetComputed();
                }
            });

        }

        @Override
        @JavascriptInterface
        public void onPlaceholderStartShow(){
            mWebView.getActivity().runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    mTeadsNativeVideo.getTeadsJavascriptInterface().onPlaceholderStartShow();
                }
            });

        }

        @Override
        @JavascriptInterface
        public void onPlaceholderStartHide(){
            mWebView.getActivity().runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    mTeadsNativeVideo.getTeadsJavascriptInterface().onPlaceholderStartHide();
                }
            });

        }

        @Override
        @JavascriptInterface
        public void handleNoSlotAvailable(){
            mWebView.getActivity().runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    mTeadsNativeVideo.getTeadsJavascriptInterface().handleNoSlotAvailable();
                }
            });

        }

    }
    ```

####Custom scrollable view
In some more complexe view hierarchy, the view that should be move when the Ad is beeing moved (onTouchEvent ACTION_MOVE) is **not** the given webview. The Teads SDK should prevent a view that the ad is moving/scrolling. In this case you can pass a ViewGroup so we send event to it rather than to the WebView. See [[scrollTargetView|Customize-Ad#scrolltargetview-only-for-inreadinboard-in-a-webview]]

####Parent view
If you are using a WebView in a ScrollView (for example, could be other view types), the automatic insertion could not work properly. In this case, the view will not scroll as it should and should be inserted as a direct child as the ScrollView. To do this, see [[insertionParent|Customize-Ad#insertionParent]]

####Reusing TeadsNativeVideo

If you need to reuse an instance of TeadsNativeVideo for the same
WebView (for example if you use a PagerAdapter based on view recycling), read the following. 

1. Call `reset()` on TeadsNativeVideo instance when you are done using the WebView. For example when the view item of PagerAdapter is destroyed. 
2. When you are reattaching the WebView and if you want to load the Ad, **before** calling `load()`, call `webviewNotifyLoad()`.

Example of a custom view class:
```java
    // Call from instantiateItem of PagerAdapter
    public void initView(){
        if(mTeadsNativeVideo == null){
            mTeadsNativeVideo = new TeadsNativeVideo(
                    activity,
                    mWebView,
                    "2222",
                    TeadsNativeVideo.NativeVideoContainerType.inRead,
                    new SimpleTeadsNativeVideoEventListener() {
                        @Override
                        public void nativeVideoDidLoad() {
                            super.nativeVideoDidLoad();
                            Log.d(LOG_TAG, "didLoad");
                        }
                    },
                    teadsConfig,
                    null);
        } else {
            mTeadsNativeVideo.webviewNotifyLoad();
        }

        mTeadsNativeVideo.load();

    }

    // Called from destroyItem of PagerAdapter
    public void resetWebView() {
        mWebView.loadUrl("about:blank");
        mTeadsNativeVideo.reset();
    }
```
