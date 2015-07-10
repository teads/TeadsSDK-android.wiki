###Summary
- [Display an inBoard in a ListView](#display-an-inboard-in-a-listview)
  - [Step 1](#step-1)
  - [Step 2](#step-2)
  - [Step 3](#step-3)
  - [Step 4](#step-4)
  - Important Notice](#important-notice)
- [Receiving TeadsNativeVideo Callbacks](#receiving-teadsnativevideo-callbacks)

###Display an inBoard in a ListView

**ListView Support** : TeadsNativeVideo within a Listview support any ListView with adapter extending BaseAdapter.

####Step 1
The video will be placed in the first list position. If you already have an ListView in your layout, continue. If not, add an ListView and set an id to it. 

**Tip:** don't forget to set an adapter to the ListView before instanciating the TeadsNativeVideo.


####Step 2

1. In your fragment or your activity, `implement TeadsNativeVideoEventListener` if you need callbacks 

2. Add the TeadsNativeVideo and ListView as member of the class.
  ```java
  private TeadsNativeVideo       mTeadsNativeVideo;
  private ListView               mListView;
  ```


####Step 3

Retrieve the ListView.

**Fragment** 
```java
@Override
public View onCreateView(LayoutInflater inflater, ViewGroup container,
                         Bundle savedInstanceState) {
    View rootView = inflater.inflate(R.layout.fragment_native_inboard_listview, container, false);
    mListView = (ListView) rootView.findViewById(R.id.listView);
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

    mListView = (ListView) findViewById(R.id.listView);
}
```


####Step 4

Instanciate a new TeadsNativeVideo. Pass :
- a context, 
- the ListView, 
- the pid ([[see|Introduction#placement-ids-registration]]), 
- the Ad Format : here an inBoard
- your listener (could be null)
- a TeadsConfiguration, could be null. See in [[customize doc|Customize-Ad]].

Example : 

**Fragment** 
```java
@Override
public void onViewCreated(View view, Bundle savedInstanceState){
    mTeadsNativeVideo = new TeadsNativeVideo(
            this.getActivity(),
            mListView,
            "27695",
            TeadsNativeVideo.NativeVideoContainerType.inBoard,
            this,
            null);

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
            mListView,
            "27695",
            TeadsNativeVideo.NativeVideoContainerType.inBoard,
            this,
            null);

    mTeadsNativeVideo.load();
}
```

When needed or directly after instantiation if the view is ready, load the video : 
`mTeadsNativeVideo.load();`

#### Important Notice

##### getAdapter()
**Be aware** that if you use `yourAdapter.getItem(position)`, the result could **not** be correct. So you should always use the `listView.getAdapter()` each time. 

For further informations about inBoard and TeadsNativeVideo integration, you can [[go to Good Practices|Good-Practices]].


### Receiving TeadsNativeVideo Callbacks

`TeadsNativeVideoEventListener` includes a variety of callbacks that you may choose to implement. [[see TeadsNativeVideoCallbacks|TeadsNativeVideoCallbacks]] 