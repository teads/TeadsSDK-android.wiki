###Summary
- [Display an inBoard in a ScrollView](#display-an-inboard-in-a-scrollview)
  - [Step 1](#step-1)
  - [Step 1 bis](#step-1-bis)
  - [Step 2](#step-2)
  - [Step 3](#step-3)
  - [Step 4](#step-4)
- [Receiving TeadsNativeVideo Callbacks](#receiving-teadsnativevideo-callbacks)

###Display an inBoard in a ScrollView

####Step 1
This is the most simple way to use inBoard. The video will be placed on top of your content inside the ScrollView. Set an id to your ScrollView and continue to step 2. 

Doing this is less optimized as it will wrap the ScrollView's content inside another ViewGroup with a FrameLayout on top. If you want to optimize the integration, follow next step (step 1 bis) to create a FrameLayout. 

**Note:  step 1 bis describe an more optimized way to add your view**

####Step 1 bis

When using a ScrollView directly, the SDK will wrap the ScrollView's content inside another ViewGroup with a FrameLayout on top. So to optimize the application, add an empty FrameLayout to your ScrollView, and place it on top of all other views.

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <FrameLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:id="@+id/ad_framelayout"/>

            <!-- Other view  -->
    </RelativeLayout>
</ScrollView>
```


####Step 2

1. In your fragment or your activity, `implement TeadsNativeVideoEventListener` if you need callbacks 

2. Add the TeadsNativeVideo and FrameLayout as member of the class
  ```java
      private TeadsNativeVideo    mTeadsNativeVideo;
      private FrameLayout         mFrameLayout;
  ```

####Step 3

Retrieve the FrameLayout. If you have followed step1 bis, use your ScrollView.

**Fragment** 
```java
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        View rootView = inflater.inflate(R.layout.fragment_native_inboard_scrollview, container, false);
        mFrameLayout = (FrameLayout) rootView.findViewById(R.id.ad_framelayout);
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

        mFrameLayout = (FrameLayout) findViewById(R.id.adTeads);
    }
```

####Step 4

Instanciate a new TeadsNativeVideo. Pass :
- a context, 
- your viewGroup (FrameLayout or ScrollView), 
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
                mFrameLayout,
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
                mFrameLayout,
                "27695",
                TeadsNativeVideo.NativeVideoContainerType.inBoard,
                this);

        mTeadsNativeVideo.load();
    }
```

When needed or directly after instantiation if the view is ready, load the video : 
`mTeadsNativeVideo.load();`

For further informations about inBoard and TeadsNativeVideo integration, you can [[go to Good Practices|Good-Practices]].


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