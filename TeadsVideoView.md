###Summary
- [What is the TeadsVideoView](#what-is-the-teadsvideoview)
- [How TeadsVideoView works ](#how-teadsvideoview-works)
- [Simple integration guide](#simple-integration-guide)
  - [Step 1](#step-1)
  - [Step 2](#step-2)
  - [Step 3](#step-3)
  - [Step 4](#step-4)
  - [Step 5](#step-4)
  - [Step 6](#step-4)
- [Methods Documentation](#methods-documentation)

### What is the TeadsVideoView

Each Android application is different. You may are using custom views in a sophisticated way that won't allow our inRead or inBoard to simply automatically work.

Starting from this, we put at your disposal what we call the "Custom" Native Video : its main goal is to give you our Ad view and its methods (to redefine size, make your own expanding animation etc..), and you will then just have to add it where you want it to be.

The **Teads SDK Demo** application has two TeadsVideoView samples : 
- simple : [TeadsVideoView in a SrollView](https://github.com/teads/TeadsSDK-android/blob/develop/TeadsSDKDemo/app/src/main/java/tv/teads/teadssdkdemo/format/videoview/ScrollViewVideoViewFragment.java)
- advanced : [TeadsVideoView in ListView with repeatable view](https://github.com/teads/TeadsSDK-android/blob/develop/TeadsSDKDemo/app/src/main/java/tv/teads/teadssdkdemo/format/videoview/AdvancedVideoViewFragment.java)

### How TeadsVideoView works 

TeadsVideoView wraps :
- a custom Teads view that can manage expand/collapse and inflate needed inner views (surface, buttons)
- a TeadsNativeVideo. Not all methods of `TeadsNativeVideo` are available, if you need to use them, you can still use your own `TeadsNativeVideo` and init the TeadsVideoView with it (`teadsVideoView.init(yourTeadsNativeVideo)`)

**What TeadsVideoView handles**
- loading the ad and playing video
- opening fullscreen or browser, and pausing the video in this case

**What TeadsVideoView CAN do**
- open methods to know if view is visible or not
- size management (via `teadsVideoView.updateSize()`)
- collapse and expand animations
- method to force `setCollapsed` and `setExpanded`

**What TeadsVideoView DOESN'T handle**
- play/pause (except pause on fullscreen/browser open)
- lock screen event
- scroll events
- auto expand/collapse, but has method to allow you this


### Simple integration guide

This integration guide is based on the [simple sample](https://github.com/teads/TeadsSDK-android/blob/develop/TeadsSDKDemo/app/src/main/java/tv/teads/teadssdkdemo/format/videoview/ScrollViewVideoViewFragment.java) from the demo app. It assumes that you want to display the Ad between two textviews.

####Step 1
Add an TeadsVideoView to your layout, between the textviews.
```xml
    <tv.teads.sdk.publisher.TeadsVideoView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/videoview">
```

And retrieve it in your activity/fragment : 

    mTeadsVideoView = (TeadsVideoView) rootView.findViewById(R.id.videoview);

####Step 2
Initialize the `TeadsVideoView` (in `onViewCreated` if you are using a fragment, or in `onCreate` for an Activity);

To init the mTeadsVideoView, you need to pass : 
- the Activity,
- the pid (in a string)
- the TeadsNativeVideoEventListener, could be null

Example: 
```java
mTeadsVideoView.init(getActivity(), getPid(), this);
```

```
mTeadsVideoView.load();
mTeadsVideoView.setCollapsed();
```

Calling `load` will start the ad loading. Calling `setCollapsed` will force the view to collapse mode.


####Step 3
Once the ad will be successfully loaded, you have to update the inner teads view size, either by calling `updateSize` either by calling `setHeight(viewHeight, innerTextureViewHeight)`

```java
    @Override
    public void nativeVideoDidLoad() {
        mTeadsVideoView.updateSize();

        // Maybe check visibility, if visible, open the format
    }
```

To open the Ad, you can call TeadsVideoView `expand` method or use one of yours.

```java
// Reset the state to collapsed to prevent wrong height
mTeadsVideoView.setCollapsed();

mTeadsVideoView.expand(new Animation.AnimationListener() {
        @Override
        public void onAnimationStart(Animation animation) {
            mIsAnimating = true;
        }

        @Override
        public void onAnimationEnd(Animation animation) {
            mIsOpen = true;
            mIsAnimating = false;

            // Check visibility after expand finished
            checkVisibility();

            // Displayed the controls needed if you don't use TeadsVideoView
            // own expand/collapse
            // mTeadsVideoView.setControlVisibility(View.VISIBLE);
        }

        @Override
        public void onAnimationRepeat(Animation animation) { }
    });
```

*To collapse, call `mTeadsVideoView.collapse`*

You can use a member flag (`boolean`) to prevent weird behavior while the view is animating or to prevent more than one time expand (for example). 

####Step 4
To handle Ad event, you should implement the following methods : 

```java
    @Override
    public void nativeVideoDidClickBrowserClose() {
        // Ad will no be resume on browser close, check it
        checkVisibility();
    }

    @Override
    public void nativeVideoDidDismissFullscreen() {
        checkVisibility();
    }

    @Override
    public void nativeVideoSkipButtonTapped() {
        if (mTeadsVideoView != null) {
            closeInRead();
        }
    }

    @Override
    public void nativeVideoDidCollapse() {
        if (mTeadsVideoView != null) {
            closeInRead();
        }
    }
```


####Step 5
**Manage scroll events** 

In the previous example, we are calling a method `checkVisibility()`, the method that will be called each time we need to pause or resume the Ad according to the visibility. This is the method that you call on scroll events. 

```java
    /**
     * Check the state and the visibility of the TeadsVideoView.
     * It not open and visible, launch open animation
     * if open, check playing state and visibility to play or pause
     */
    private void checkVisibility(){
        if(mTeadsVideoView == null || !mTeadsVideoView.isLoaded()){
            return;
        }

        if(!mIsOpen){
            if(!mIsAnimating && mTeadsVideoView.isVisibleCollapsed()) {
                openInRead();
            }
            return;
        }

        if (mTeadsVideoView.isVisible() && !mTeadsVideoView.isPlaying()) {
            mTeadsVideoView.requestResume();
            mTeadsVideoView.setVisibility(View.VISIBLE);
        } else if (!mTeadsVideoView.isVisible() && mTeadsVideoView.isPlaying()) {
            mTeadsVideoView.requestPause();
        }
    }
```

To listen to the ScrollView scroll, you can use `mScrollView.getViewTreeObserver().addOnScrollChangedListener(this);` and call `checkVisibility()` in `onScrollChanged()` listener.

####Step 6
**Manage fragment/activity lifecycle** 

You need to handle the fragment or activity lifecycle to not have blank ad or not playing ad. For example:
- checkVisibility in `onResume()`
- clean TeadsVideoView (using `mTeadsVideoView.clean();`) in `onDestroyView` and reset your flags
- manage phone lock events. For this, you can use the [ApplicationVisibility](https://github.com/teads/TeadsSDK-android/blob/develop/TeadsSDKDemo/app/src/main/java/tv/teads/teadssdkdemo/utils/ApplicationVisibility.java) of the demo project.



### Methods Documentation

Public methods of `TeadsVideoView` that you could use to complete your integration. 

```java

    /**
     * Attach a TeadsNativeVideo to the view.
     *
     * @param teadsNativeVideo
     */
    public void init(TeadsNativeVideo teadsNativeVideo)

    /**
     * Initialise AdView and a new TeadsNativeVideo.
     *
     * @param activity current Activity
     * @param placementId the pid
     * @param externalListener listener to be notified by TeadsNativeVideo events
     */
    public void init(Activity activity, String placementId, TeadsNativeVideoEventListener externalListener)


    /**
     * Load a new Ad. You may call this after instantiating the sdk and if you want to load another ad after a clean.
     */
    public void load();

    /**
     * Load ad from AdFactory. see {@link TeadsAdFactory} for more information. It's mainly give ability to fully
     * preload an Ad and play it offline.
     */
    public void loadFromAdFactory();

    /**
     * Request video pause. Automatic play/pause is disable until next {@link #requestResume()}
     */
    public void requestPause();

    /**
     * Request video resume. Automatic play/pause is enable after requestResume
     */
    public void requestResume();

    /**
     * Cancel the load of the Ad, by canceling adserver call and reseting needed instance
     */
    public void reset();

    /**
     * Reset inner view state
     */
    public void resetViews()

    /**
     * Clean Ad
     */
    void clean();

    /**
     * Return true if the Ad data is loaded, false otherweise
     * @return true if the Ad data is loaded, false otherweise
     */
    boolean isLoaded();


    /**
     * Check if this view is visible while it's collapsed (1 dp height). Take care of enough 50% height to be visible
     * once expand animation is completed.
     * @return true if fisible, false otherweise
     */
    public boolean isVisibleCollapsed()

    /**
     * Check if the view is visible. Take care of collapsed height, enough height to expand and 50% height
     * @return true if fisible, false otherweise
     */
    public boolean isVisible()

    /**
     * Check if the view is visible. Take care of collapsed height, enough height to expand and 50% height.
     * The 50% visibility calcul take account of the offset.
     * This method is used when a view is over the AdView and we need to take account of his height to know if the Ad view is visible.
     *
     * @param offset the offset used to calculate the 50% of visibility
     * @return true if visible, false otherwise
     */
    public boolean isVisible(int offset)

    /**
     * Custom visibility check for special WebView case.
     * @return true if visible, false otherweise
     */
    public boolean isVisibleInWebView()

    /**
     * Return the ratio of the video. If called to soon, vill be null
     *
     * @return video ratio
     */
    public Float getRatio()

    /**
     * Update the calculated height of the view
     */
    public void updateSize()

    /**
     * Update height of this view with this view height and inner video container height. This will call requestLayout
     * on this view.
     *
     * @param thisHeight this view height
     * @param videoViewHeightt inner video container view height
     */
    public void setHeight(int thisHeight, int videoViewHeightt)

    /**
     * Get the root Teads View Optimal Height. It's the height that the view should have to be correctly displayed in
     * the expanded size;
     *
     * Call this method after {@link #updateSize()}
     *
     * @return view height
     */
    public int getContainerOptimalHeight()

    /**
     * Set the top container ad height (this is this view)
     *
     * @param height this view height
     */
    public void setContainerOptimalHeight(int height)

    /**
     * Get the video container optimal height. It's the height of the SurfaceView parent and contain mainly buttons.
     * This view did not contain the label.
     *
     * Call this method after {@link #updateSize()}
     *
     * @return view height
     */
    public int getVideoContainerOptimalHeight()

    /**
     * Set the video container optimal height. It's the height of the SurfaceView parent and contain mainly buttons.
     * This view did not contain the label.
     *
     * @param height view height
     */
    public void setVideoContainerOptimalHeight(int height)

    /**
     * Prevent the view height to be restored
     * @param restore true if you want the view to be restored, false otherweise
     */
    public void setViewRestore(boolean restore)

    /**
     * Set view to collapsed height
     */
    public void setCollapsed()
    /**
     * Set view to expanded height
     */
    public void setExpanded()

    /**
     * Return if the video is playing or not.
     * @return true if playing, false otherweise
     */
    public boolean isPlaying()
```