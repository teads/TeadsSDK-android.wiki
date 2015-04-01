###Summary
- [Native video](#native-video)
  - [Allocate and load a native video](#allocate-and-load-a-native-video)
  - [Track your video ad status](#track-your-video-ad-status)
  - [Pause/resume your video ad](#pauseresume-your-video-ad)
  - [WebView, Scroll and WebViewClient listeners](#webview-scroll-and-webviewclient-listeners)
- [Clean resources used by an ad](#clean-resources-used-by-an-ad)

###Native video

####Allocate and load a native video

The allocation of an inRead, inBoard, inFlow or inSwipe can be executed anytime if the parameter are valid (view exist and activity valid). Calling `.load();`  will get the ad data from Teads Server and instanciate the video player. This will also **prebuffer** the video. 


####Track your video ad status

To know if your native video has been loaded successfully, you can call the  `isLoaded()` method.

  ```java
	if(mTeadsNativeVideo.isLoaded()) {
		//Do whatever you want
	}
  ```
  

####Pause/resume your video ad

* To suspend the video ad playback call `requestPause()` method. To resume it, call `requestResume()`. This is usefull when you have layout that overlay the Ad, like Navigation Drawer, Dialog, and so on. 

Example with a Navigation Drawer Toggle. You can call request Resume/Pause whenerver you want, it will only apply if the video is available to play or pause and will not throw an Exception. 

  ```java
  mDrawerToggle = new ActionBarDrawerToggle(this, mDrawerLayout, mToolbar,  R.string.drawer_open, R.string.drawer_close) {

      /** Called when a drawer has settled in a completely closed state. */
      public void onDrawerClosed(View view) {
          super.onDrawerClosed(view);
          mTeadsNativeVideo.requestResume();
          ...
      }

      /** Called when a drawer has settled in a completely open state. */
      public void onDrawerOpened(View drawerView) {
          super.onDrawerOpened(drawerView);
          mTeadsNativeVideo.requestPause();
          ...
      }
    };
  ```

When playing video inside ViewPager's fragment (for eg.), you can use an Event Bus or add listener to the class managing the TeadsNativeVideo to notify the drawer has settled state. 


####WebView, Scroll and WebViewClient listeners

**External WebViewClient**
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


**WebViewClient listener**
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

The main part is to call `mTeadsNativeVideo.getWebViewClientListener().shouldOverrideUrlLoading(view, url);` and `mTeadsNativeVideo.getWebViewClientListener().onPageFinished(view, url);`. **If you don't call this methods, you video will not be shawn.**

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


**WebView scroll listener**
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




###Clean resources used by an ad

If you want to deallocate a native video and all its content, you can call `clean` method : all elements related to native video will be cleaned, and if video view has been displayed it will be removed.

**When using an Activity :**
Override onDestroy() method of your Activity
```java
@Override
public void onDestroy(){
    super.onDestroy();
    mTeadsNativeVideo.clean();
    // could be mTeadsInterstitial.clean();
}
```

**When using a Fragment :**
Override onDestroy() method of your Fragment
```java
    @Override
    public void onDestroy(){
        super.onDestroy();
        mTeadsNativeVideo.clean();
        // could be mTeadsInterstitial.clean();
    }
```


