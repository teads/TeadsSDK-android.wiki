##[DEPRECATED]
## 08/2015 : Teads SDK will no longer support inSwipe. Use inRead on inBoard instead. 

*This page is left for historical purpose*

InSwipe ad placement differs from inRead and inBoard as it provides a full interactive experience. It is presented inside a ViewPager between two page/fragment at the position of your choice.

###Summary
- [Step 1](#step-1)
- [Step 2](#step-2)
- [Step 3](#step-3)
- [Step 4](#step-4)
- [Step 5](#step-5)
- [Receiving TeadsNativeVideo Callbacks](#receiving-teadsnativevideo-callbacks)

####Step 1
The ViewPager used should be an instance of `tv.teads.sdk.publisher.TeadsLockableViewPager`. 
If you don't know how to use a ViewPager, follow this guide : https://github.com/codepath/android_guides/wiki/ViewPager-with-FragmentPagerAdapter

*Example of the ViewPager layout :*
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <tv.teads.sdk.publisher.TeadsLockableViewPager
        android:id="@+id/viewpager"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@android:color/white"/>

</LinearLayout>
```

*Note: TeadsLockableViewPager is needed to lock the ViewPager when an Ad is displayed and a countdown active.*

####Step 2

1. In your fragment or your activity, `implement TeadsNativeVideoEventListener` if you need callbacks 

2. Add the TeadsNativeVideo and TeadsLockableViewPager as member of the class
  ```java
  private TeadsNativeVideo       mTeadsNativeVideo;
  private TeadsLockableViewPager mViewPager;
  ```


####Step 3

Retrieve the TeadsLockableViewPager.

**Fragment** 
```java
@Override
public View onCreateView(LayoutInflater inflater, ViewGroup container,
                         Bundle savedInstanceState) {
    View rootView = inflater.inflate(R.layout.fragment_native_inswipe, container, false);
    mViewPager = (TeadsLockableViewPager) rootView.findViewById(R.id.viewpager);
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

    mViewPager = (TeadsLockableViewPager) findViewById(R.id.viewpager);
}
```


####Step 4

Before instanciating the TeadsNativeVideo, you have to configure at least the position of the Ad inside the ViewPager. To do this, follow example

```java
    TeadsConfiguration teadsConfig = new TeadsConfiguration();
    teadsConfig.adPosition = 2; // Replace 2 with the position you want
```

The `adPosition` should be valid, for eg, if you have position from 0 to 8, don't set `adPosition=10`. 

For more information about the TeadsConfiguration, [[see here|Customize-Ad]]

####Step 5

Instanciate a new TeadsNativeVideo. Pass :
- a context, 
- the TeadsLockableViewPager, 
- the pid ([[see|Introduction#placement-ids-registration]]), 
- the Ad Format : here an inSwipe
- your listener (could be null)
- the TeadsConfiguration defined in [step 4](#step-4).

Example : 

**Fragment** 
```java
@Override
public void onViewCreated(View view, Bundle savedInstanceState){
    mTeadsNativeVideo = new TeadsNativeVideo(
            this.getActivity(),
            mViewPager,
            "27695",
            TeadsNativeVideo.NativeVideoContainerType.inSwipe,
            this,
            teadsConfig);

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
            mViewPager,
            "27695",
            TeadsNativeVideo.NativeVideoContainerType.inSwipe,
            this,
            teadsConfig);

    mTeadsNativeVideo.load();
}
```

When needed or directly after instantiation if the view is ready, load the video : 
`mTeadsNativeVideo.load();`

For further informations about inSwipe and TeadsNativeVideo integration, you can [[go to Good Practices|Good-Practices]].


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