###Summary
- [Display an inRead in a ScrollView](#display-an-inread-in-a-scrollview)
  - [Step 1](#step-1)
  - [Step 2](#step-2)
  - [Step 3](#step-3)
  - [Step 4](#step-4)
- [Receiving TeadsNativeVideo Callbacks](#receiving-teadsnativevideo-callbacks)

###Display an inRead in a ScrollView

####Step 1

inRead format will be displayed in a given Framelayout contained in a ScrollView. Add an empty FrameLayout between two contents of your ScrollView; so the user will have to scroll to display the FrameLayout.

Example:
```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent"
    android:id="@+id/scrollViewDemoNativeVideo">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="@string/lorem_medium"
            android:id="@+id/textView8"/>

        <FrameLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:id="@+id/inread_framelayout"
            android:layout_below="@+id/textView8"/>

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="@string/lorem_medium"
            android:id="@+id/textView9"
            android:layout_below="@+id/demoNativeScollViewFrameLayout" />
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

Retrieve the FrameLayout.

**Fragment** 
```java
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        View rootView = inflater.inflate(R.layout.fragment_native_inread_scrollview, container, false);
        mFrameLayout = (FrameLayout) rootView.findViewById(R.id.inread_framelayout);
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

        mFrameLayout = (FrameLayout) findViewById(R.id.inread_framelayout);
    }
```

####Step 4

Instanciate a new TeadsNativeVideo. Pass :
- a context, 
- your FrameLayout, 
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
                mFrameLayout,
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
                mFrameLayout,
                "27695",
                TeadsNativeVideo.NativeVideoContainerType.inRead,
                this);

        mTeadsNativeVideo.load();
    }
```

When needed or directly after instantiation if the view is ready, load the video : 
`mTeadsNativeVideo.load();`

For further informations about inRead and TeadsNativeVideo integration, you can [[go to Good Practices|Good-Practices]].


### Receiving TeadsNativeVideo Callbacks

`TeadsNativeVideoEventListener` includes a variety of callbacks that you may choose to implement. [[see TeadsNativeVideoCallbacks|TeadsNativeVideoCallbacks]] 