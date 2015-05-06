###Summary
- [Display an inBoard in a WebView](#display-an-inboard-in-a-webview)
  - [Step 1](#step-1)
  - [Step 2](#step-2)
  - [Step 3](#step-3)
  - [Step 4](#step-4)
- [Receiving TeadsNativeVideo Callbacks](#receiving-teadsnativevideo-callbacks)

###Display an inBoard in a WebView

####Step 1
The video will be placed on top of your content above the WebView. The WebView used should be an instance of `tv.teads.sdk.publisher.TeadsObservableWebView`. Example : 

```java
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent">

    <tv.teads.sdk.publisher.TeadsObservableWebView
        android:layout_width="match_parent" android:layout_height="match_parent"
        android:id="@+id/webViewNativeVideo">

    </tv.teads.sdk.publisher.TeadsObservableWebView>

</RelativeLayout>
```


####Step 2

1. In your fragment or your activity, `implement TeadsNativeVideoEventListener` if you need callbacks 

2. Add the TeadsNativeVideo and TeadsObservableWebView as member of the class
  ```java
  private TeadsNativeVideo       mTeadsNativeVideo;
  private TeadsObservableWebView mTeadsWebView;
  ```

####Step 3

Retrieve the TeadsObservableWebView.

**Fragment** 
```java
@Override
public View onCreateView(LayoutInflater inflater, ViewGroup container,
                         Bundle savedInstanceState) {
    View rootView = inflater.inflate(R.layout.fragment_native_inboard_webview, container, false);
    mTeadsWebView = (TeadsObservableWebView) rootView.findViewById(R.id.webViewNativeVideo);
    return rootView;
}
```

**Activity**
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    ...

    mTeadsWebView = (TeadsObservableWebView) findViewById(R.id.webViewNativeVideo);
}
```


####Step 4

Instanciate a new TeadsNativeVideo. Pass :
- a context, 
- the webView, 
- the pid ([[see|Introduction#placement-ids-registration]]), 
- the Ad Format : here an inBoard
- your listener (could be null)

Example : 

**Fragment** 
```java
@Override
public void onViewCreated(View view, Bundle savedInstanceState){
    mTeadsNativeVideo = new TeadsNativeVideo(
            this.getActivity(),
            mTeadsWebView,
            "27695",
            TeadsNativeVideo.NativeVideoContainerType.inBoard,
            this);

    mTeadsNativeVideo.load();
}
```

**Activity** 
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    ...
    mTeadsNativeVideo = new TeadsNativeVideo(
            this.getActivity(),
            mTeadsWebView,
            "27695",
            TeadsNativeVideo.NativeVideoContainerType.inBoard,
            this);

    mTeadsNativeVideo.load();
}
```

When needed or directly after instantiation if the view is ready, load the video : 
`mTeadsNativeVideo.load();`

**For :**
- advanced technics with WebView, [[go to Advanced WebView|Advanced-WebView]].
- further informations about inRead and TeadsNativeVideo integration, [[go to Good Practices|Good-Practices]].


### Receiving TeadsNativeVideo Callbacks

`TeadsNativeVideoEventListener` includes a variety of callbacks that you may choose to implement in your class. Using these delegate methods, you can be notified of events such as when an ad has successfully loaded, or when the ad is about to be expanded or collapsed.

```java
/**
 * Ad event listener for ad action (play, stop, resume, mute, expand, dismiss, ski buttons touch
 *
 * Created by Hugo Gresse on 05/11/2014.
 */
public interface TeadsNativeVideoEventListener {

    /**
     * NativeVideo did failed loading
     * @param error the error dispatched
     */
    void nativeVideoDidFailLoading(TeadsError error);

    /**
     * NativeVideo will load
     */
    void nativeVideoWillLoad();

    /**
     * NativeVideo successsfully loaded
     */
    void nativeVideoDidLoad();

    /**
     * NativeVideo will start playing (buffering)
     */
    void nativeVideoWillStart();

    /**
     * NativeVideo start playing
     */
    void nativeVideoDidStart();

    /**
     * NativeVideo will stop playing
     */
    void nativeVideoWillStop();

    /**
     * NativeVideo did stop playing
     */
    void nativeVideoDidStop();

    /**
     * NativeVideo did resume playing
     */
    void nativeVideoDidResume();

    /**
     * NativeVideo did pause playing
     */
    void nativeVideoDidPause();

    /**
     * NativeVideo did mute sound
     */
    void nativeVideoDidMute();

    /**
     * NativeVideo did unmute sound
     */
    void nativeVideoDidUnmute();

    /**
     * NativeVideo has been clicked
     */
    void nativeVideoDidOpenInternalBrowser();

    /**
     * NativeVideo did click for closing teads_browser
     */
    void nativeVideoDidClickBrowserClose();

    /**
     * NativeVideo will be expanded to full screen
     */
    void nativeVideoWillTakerOverFullScreen();

    /**
     * NativeVideo has been expanded to full screen
     */
    void nativeVideoDidTakeOverFullScreen();

    /**
     * NativeVideo will close (dismiss)
     */
    void nativeVideoWillDismissFullscreen();

    /**
     * NativeVideo has been closed
     */
    void nativeVideoDidDismissFullscreen();

    /**
     * NativeVideo Skip Button's was pressed/touched
     */
    void nativeVideoSkipButtonTapped();

    /**
     * NativeVideo Skip Button's appeared
     */
    void nativeVideoSkipButtonDidShow();

    /**
     * NativeVideo will expand
     */
    void nativeVideoWillExpand();

    /**
     * NativeVideo has been expanded to optimal height matching video height
     */
    void nativeVideoDidExpand();

    /**
     * NativeVideo will collapse
     */
    void nativeVideoWillCollapse();

    /**
     * NativeVideo has been collapsed (no height)
     */
    void nativeVideoDidCollapse();

    /**
     * NativeVideo has been cleaned
     */
    void nativeVideoDidClean();
}
  ```