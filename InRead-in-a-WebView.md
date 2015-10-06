###Summary
- [Display an inRead in a WebView](#display-an-inread-in-a-webview)
  - [Step 1](#step-1)
  - [Step 2](#step-2)
  - [Step 3](#step-3)
  - [Step 4](#step-4)
- [Receiving TeadsNativeVideo Callbacks](#receiving-teadsnativevideo-callbacks)

###Display an inRead in a WebView

The video will be placed between your WebView content.  
*Note: Teads Android SDK is not yet compatible with CrossWalk WebViews.*


####Step 1
The WebView used should be an instance of `tv.teads.sdk.publisher.TeadsObservableWebView`. Example : 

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
    View rootView = inflater.inflate(R.layout.fragment_native_inread_webview, container, false);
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
- the Ad Format : here an inRead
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
            TeadsNativeVideo.NativeVideoContainerType.inRead,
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
            TeadsNativeVideo.NativeVideoContainerType.inRead,
            this);

    mTeadsNativeVideo.load();
}
```

When needed or directly after instantiation if the view is ready, load the video : 
`mTeadsNativeVideo.load();`

**For :**
- custom DOM selector, [[see Customize Ad|Customize-Ad#webviewselector]].
- advanced technics with WebView, [[go to Advanced WebView|Advanced-WebView]].
- further informations about inRead and TeadsNativeVideo integration, [[go to Good Practices|Good-Practices]].


### Receiving TeadsNativeVideo Callbacks

`TeadsNativeVideoEventListener` includes a variety of callbacks that you may choose to implement. [[see TeadsNativeVideoCallbacks|TeadsNativeVideoCallbacks]] 