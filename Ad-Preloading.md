##TeadsAdFactory

Teads SDK offers you the possibility to preload ads whenever you want, and use them anytime you want.

- [Restrictions](#restrictions)
- [Teads Ad Factory Usage](#teads-ad-factory-usage)
  - [Attach the listener](#attach-the-listener)
  - [Preload a new Ad](#preload-a-new-ad)
- [Show a preloaded video](#show-a-preloaded-video)
- [Advanced Usage](#advanced-usage)



###Restrictions
<u>**Quantity limit**</u>

In Teads Ad Factory, the limit is up to **10 preloaded ads**.

This means you can preload **in Teads Ad Factory** a maximum of 10 native videos and/or interstitial videos with their PIDs. 

- You can load a `PlacementAdType.PlacementAdTypeInterstitial` and a `PlacementAdType.PlacementAdTypeInterstitial.PlacementAdTypeNativeVideo` with the same PID. 
- Loading ads count in the limit. 

Each video will be stored until it is consumed (loaded somewhere in your app), or until time limit for usage has expired.

<u>**Time limit**</u>

The time limit to use a preloaded video is **5 minutes**. After that, ad is removed from SDK caching system, and `adFactoryDidExpire(pid, AdContent.PlacementAdType` listener will be call.

###Teads Ad Factory Usage

`TeadsAdFactory` is a Singleton you can access with `TeadsAdFactory.getInstance(yourContext)`. 


#####Attach the listener (optional)

```java

public class YourActivity implements TeadsAdFactory.Listener {

    ...

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        TeadsAdFactory.getInstance(this).setListener(this);
    }


    @Override
    public void adFactoryDidFailLoading(String s, TeadsError teadsError) {

    }

    @Override
    public void adFactoryWillLoad(String s, AdContent.PlacementAdType placementAdType) {

    }

    @Override
    public void adFactoryDidLoad(String s, AdContent.PlacementAdType placementAdType) {

    }

    @Override
    public void adFactoryHasConsumed(String s, AdContent.PlacementAdType placementAdType) {

    }

    @Override
    public void adFactoryDidExpire(String s, AdContent.PlacementAdType placementAdType) {

    }

    ...
}
```


#####Preload a new Ad

To preload a native video or an interstitial ad, do the following call :

```java
   TeadsAdFactory.getInstance(this).loadAdContent(getPid(this), AdContent.  PlacementAdType.PlacementAdTypeNativeVideo); 
```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*


###Show a preloaded video

Just init your native video or your interstitial with your Placement ID as you would normally do *(read [[Ad-Format-Types|Ad-Format-Types]] for implementations guides)*. 

Then if you preloaded an ad with TeadsAdFactory providing this Placement ID and PlacementAdType and you want to use it **call `loadFromAdFactory` <u>instead</u> of `load`** method of your native video/interstitial when needed. 

E.g. for inBoard : 
```java
// Instanciate Teads Native Video in inboard format
mTeadsNativeVideo = new TeadsNativeVideo(
        this.getActivity(),
        mFrameLayout,
        this.getPid(),
        TeadsNativeVideo.NativeVideoContainerType.inBoard,
        this);

...

// Load the Ad
mTeadsNativeVideo.loadFromAdFactory();
```

Your native video / Interstitial will still receive events from listeners.

###Advanced Usage

**Clean**  
You should call `TeadsAdFactory.getInstance(this).clean();` when the user leave the app. 


**Check loading state**  
If you want to know if the the given pid/placementAdType couple is loaded, call `TeadsAdFactory.getInstance(this).isLoaded(mPid, mPlacementAdType);`. Return true if loaded. 


**Count Ad loaded**  
To count numbers of Ad preloaded, call `TeadsAdFactory.getInstance(this).countAdLoaded();` which will return the number of ad loaded. 

