###Summary
- [Native video](#native-video)
  - [Allocate and load a native video](#allocate-and-load-a-native-video)
  - [Track your video ad status](#track-your-video-ad-status)
  - [Pause/resume your video ad](#pauseresume-your-video-ad)
  - [WebView, Scroll and WebViewClient listeners](#webview-scroll-and-webviewclient-listeners)
- [Reset](#reset)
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

WebView advanced technics has moved to [[Advanced WebView|Advanced-WebView]]

###Reset
From version 1.5.x , the `reset()` method allow you to manually reset TeadsNativeVideo and TeadsInterstitial. It will cancel the current load, stop any network request, clean player and reset views. The object will still be available and you can call `load()` to display another video. 

If you wan't to clean everything, see [clean](#clean-resources-used-by-an-ad)

###Clean resources used by an ad

If you want to deallocate a native video and all its content, you can call `clean` method : all elements related to native video will be cleaned, and if video view has been displayed it will be removed. Network request will also be canceled.

**This action is final and the object will not be reusable** 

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


