Interstitial ad placements differ from their inRead, inBoard and banner counterparts in that they typically provide a full-screen interactive experience. These are usually presented modally and take over the app experience while providing a way to return to the application. 

To show an interstitial you will need to create an TeadsInterstitial object.


###Create an Interstitial

Interstitial did not impact on any view, it start an Activity when requested. 


####Step 1

Add member to your class/Activity/Fragment
`private TeadsInterstitial mTeadsInterstitial;`

In your fragment/activity, `implement TeadsNativeVideoEventListener` if you need callbacks 


####Step 2

Instanciate a new TeadsInterstitial. Pass :
- a context, 
- the pid ([[see|Introduction#placement-ids-registration]]), 
- a TeadsInterstitialEventListener listener (could be null)

*Example:*
```java
  mTeadsInterstitial = new TeadsInterstitial(
                this.getActivity(),
                "27695",
                this);
```


####Step 3

Preload the Ad using 
```java
mTeadsInterstitial.load();
```

Calling the ```load()``` method won’t display the ad straight away. It will load the content before you can show it.


####Step 4

In order to show the ad, you will need to wait for the interstitial to be properly loaded and then call `show()` method : 

```java
mTeadsInterstitial.show();
```

If you want to show as soon as it is available, you can call `show()` when your `teadsInterstitialDidLoad()` listener is called.

Example :
```java
    @Override
    public void teadsInterstitialDidLoad() {
        mTeadsInterstitial.show();
    }
```

### Receiving Interstitial Delegate Callbacks

`TeadsNativeVideoEventListener` includes a variety of callbacks that you may choose to implement in your class. Using these callback methods, you can be notified of events such as when an ad has successfully loaded.

You can also use our `SimpleTeadsInterstitialEventListener` class (which implement `TeadsInterstitialEventListener`) to only use the listener you need.

  ```java
/**
 * Interstitial Ad event/action listener
 *
 * Created by Hugo Gresse on 14/01/15.
 */
public interface TeadsInterstitialEventListener {

    /**
     * Interstitial Failed to Load
     *
     * @param error the error dispatched
     */
    public void teadsInterstitialDidFailLoading(TeadsError error);

    /**
     * Interstitial Will Load (loading)
     */
    public void teadsInterstitialWillLoad();

    /**
     * Interstitial Did Load (loaded successfully)
     */
    public void teadsInterstitialDidLoad();

    /**
     * Interstitial Will Take Over Fullscreen (showing)
     */
    public void teadsInterstitialWillTakeOverFullScreen();

    /**
     * Interstitial Did Take Over Fullscreen (shown)
     */
    public void teadsInterstitialDidTakeOverFullScreen();

    /**
     * Interstitial Will Dismiss Fullscreen (closing)
     */
    public void teadsInterstitialWillDismissFullScreen();

    /**
     * Interstitial Did Dismiss Fullscreen (closed)
     */
    public void teadsInterstitialDidDismissFullScreen();

    /**
     * Interstitial Unlocked Reward
     */
    public void teadsInterstitialRewardUnlocked();

    /**
     * Interstitial did clean
     */
    public void teadsInterstitialDidClean();
}
```