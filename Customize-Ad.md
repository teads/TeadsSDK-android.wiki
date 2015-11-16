##Customize the Ad to match your app style and your need

TeadsConfiguration object is basically used for the AdPosititon but is more powerfull. 

###Summary
- [webViewSelector](#webviewselector)
- [preventWebViewAutoClean](#preventWebViewAutoClean)
- [adPosition](#adposition)
- [activityTransition](#activitytransition)
- [persistentView](#persistentview)
- [actionBarBackgroundDrawable](#actionbarbackgrounddrawable)
- [scrollTargetView](#scrolltargetview-only-for-inreadinboard-in-a-webview)
- [insertionParent](#insertionparent)


###webViewSelector
*(String)* `teadsConfiguration.webViewSelector` is used for changing the InRead WebView selector so you can display the Ad after the selector. Set a DOM selector as a String to use it. 
**Default selector is calculated by Teads algorithm.**

Example : 
```java
teadsConfiguration.webViewSelector = ".auteur";
```


###preventWebViewAutoClean
*(boolean)* When `teadsConfiguration.preventWebViewAutoClean` is `true`, Teads Ads using WebViews will not be removed when user navigate to another url/page. You will have to do it manually. 

**Default false.**

###adPosition
*(int)* Used for InSwipe or ListView Ad position. see [[inRead ListView step 4|InRead-in-a-ListView#step-4]]


###activityTransition
Define a custom transition when the browser appear. This is executed on BrowserActivity start/close.

**Default : FADE**

There are 3 transition type :
- SLIDE_VERTICAL (0) : from bottom to top
- SLIDE_HORIZONTAL (1) : from right to left
- FADE (2) : opacity from 0 to 1

Usage example : 
```java
    TeadsConfiguration config = new TeadsConfiguration();
    config.activityTransition = TeadsConfiguration.ActivityTransition.FADE;
```


###persistentView
*(boolean)* When activated (true), Teads SDK will restore the last Ad view state when the view is restored. When using this, you should prevent Teads Ad Object that the view is restored. 

**Default : `false`**

This is particulary usefull when displaying format like inRead in a ViewPager Fragment.

Usage example in fragment with an inRead in a ListView:
```java
    #ViewPagerInReadFragment
    
    ...

    public void onViewCreated(View view, Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);

        ListViewArrayAdapter adapter = new ListViewArrayAdapter(
                mActivity, mActivity.getResources().getStringArray(R.array.listview_inread_1));
        mListView.setAdapter(adapter);

        // Config Teads
        if(getActivity().getNativeVideoInReadListView() == null){
            // Create a new TeadsNativeVideo
            instantiateAd();
        } else {
            mActivity.getNativeVideoInReadListView().onViewRecreated(mListView);
        }
    }
```

As you can read, the **TeadsNativeVideo instance is stored in the Activity**. This is usefull when using a **ViewPager**. When swiping between page, there is 3 fragments instanciated/created : the current displayed, the one on left and the one on right. The second on left or on right is destroyed, so when user will swipe back to an old one, the TeadsNativeVideo will be gone. To prevent this, we store the Ad instance in the Activity and get the instance in the Fragment. When fragment view is recreated, we call `.onViewRecreated(mListView)` and the Teads SDK will restore the view to his last state. 

Don't hesitate to use the [[contact page|Contacts-and-useful-information]] if you need more explanation. 

###actionBarBackgroundDrawable
When the Teads Internal Browser is displayed, the browser ActionBar background is black. To change this, you can set a Drawable to display the right color/image you want.

Example using a defined Color resource: 

```java
    TeadsConfiguration config = new TeadsConfiguration();
    config.actionBarBackgroundDrawable =
            new ColorDrawable(getActivity().getResources().getColor(R.color.primaryDarkDef));
```

###scrollTargetView (only for inRead/inBoard in a WebView)
Be referencing a ViewGroup to `scrollTargetView`, `ACTION_MOVE` event from the Ad is also repercuted to the `scrollTargetView`. This is usefull when you do not want to move the webview when the ad is moved (because the WebView is set to height : `wrap_content` for example) but another view like a parent ScrollView. 

```java
    TeadsConfiguration config = new TeadsConfiguration();
    config.scrollTargetView = (ScrollView) findViewById(R.id.scrollView);
```


###insertionParent
**Only for WebView inRead/inBoard**
Setting a `ViewGroup` to `insertionParent` will result in adding the Teads Ad View directly inside the this view. This is recommanded when the WebView is wrapped inside other scrollable view. The view supplied should be an RelativeLayout/FrameLayout or other view type where the position of view inside is not fixed (as in LinearLayout where all are stacked one after the other).

```java
    TeadsConfiguration config = new TeadsConfiguration();
    teadsConfig.insertionParent = (ViewGroup) findViewById(R.id.article_root);
```


