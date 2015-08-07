### Receiving TeadsNativeVideo Callbacks

`TeadsNativeVideoEventListener` includes a variety of callbacks that you may choose to implement in your class. Using these delegate methods, you can be notified of events such as when an ad has successfully loaded, or when the ad is about to be expanded or collapsed.

You can also use our `SimpleTeadsNativeVideoEventListener` class (which implement `TeadsNativeVideoEventListener`) to only use the listener you need.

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
    
    /**
     * NativeVideo didn't found a WebView slot to insert in
     */
    void nativeVideoWebViewNoSlotAvailable();
}
  ```