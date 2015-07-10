RecyclerView is "a flexible view for providing a limited window into a large data set". Provided by Google as an external library, it offers new way to display a list of data, as ListView, but in a much powerfull and simple way. 

**RecyclerView Support** : TeadsNativeVideo within a RecyclerView support the LinearLayoutManager only. The GridLayoutManager support will arrive in next release. 

**inBoard** and **inRead** is compatible with this view. Is this documentation we will explain the inRead implementation. inBoard is more simple as you don't need to create a TeadsConfiguration. 

You have to choice to use RecyclerView depending of your dependencies and need.

## Summary
- [Method 1 : Extends from our RecyclerView Adapter](#method-1--extends-from-our-recyclerview-adapter)
- [Method 2 : Use your own Adapter with getAdapter](#method-2--use-your-own-adapter-with-getadapter) 
- [Notify the Adapter from your ItemAnimator](#notify-the-adapter-from-your-itemanimator)
- [Instanciate a new TeadsNativeVideo](#instanciate-a-new-teadsnativevideo)
- [Receiving TeadsNativeVideo Callbacks](#receiving-teadsnativevideo-callbacks)




### Method 1 : Extends from our RecyclerView Adapter
If you already extends your adapter from RecyclerView.Adapter, you need to use our own Adapter as follow : 

```java
class MyRecyclerViewAdapter extends TeadsRecyclerViewAdapter<MyRecyclerViewAdapter.MyViewHolder>{ }
```

Your `ViewHolder` still extends `RecyclerView.ViewHolder`. 

#### Important : two points to take care of using the extends : 

##### 1. Override from TeadsRecyclerViewAdapter methods

Some base adapter methods as been set final in our Adapter, you will need to use this one : 

    public abstract VH teadsOnCreateViewHolder(ViewGroup parent, int viewType);
    public abstract void teadsOnBindViewHolder(VH holder, int position);
    public abstract int teadsGetItemCount();
    public long teadsGetItemId(int position){
        return RecyclerView.NO_ID;
    }
    public int teadsGetItemViewType(final int position){
        return 0;
    }
    public void teadsOnViewAttachedToWindow(VH holder){}
    public void teadsOnViewDetachedFromWindow(VH hotion) {}

As `teadsOnCreateViewHolder`, `teadsOnBindViewHolder`, `teadsGetItemCount` are abstract you **NEED to implement** this methods as you was implementing `RecyclerView.Adapter#onBindViewHolder`. 

Others methods remains the same, like `registerAdapterDataObserver`. 

##### 2. Don't call `notifyItemRemove` (or other notify methods) but use `teadsNotifyItemRemoved`

Here is a table that methods you should replace
|Before|After|
|------|-----|
|`notifyItemChanged`| `teadsNotifyItemChanged` |
|`notifyItemInserted` | `teadsNotifyItemInserted`|
|`notifyItemMoved` | `teadsNotifyItemMoved` |
|`notifyItemRemoved`| `teadsNotifyItemRemoved` |
|`notifyItemRangeChanged` | `teadsNotifyItemRangeChanged` |
|`notifyItemRangeInserted` | `teadsNotifyItemRangeInserted` |
|`notifyItemRangeRemoved` | `teadsNotifyItemRangeRemoved` |

Next step : [Instanciate a new TeadsNativeVideo](#notify-the-adapter-with-from-itemanimator)



### Method 2 : Use your own Adapter with getAdapter
If you are using some **library** which already extends from the RecyclerView.Adapter, you **can't extend** from our own TeadsRecyclerViewAdapter. We will manage it, but you need to change some of your code as follow.

As we are decorating the RecyclerView Adapter, you will have to 
1. pass the recyclerView to your adapter and store it as a member of this class
2. Each time you need to notify the adapter, use and cast `getAdapter()` to `TeadsNotify`
3 call the methods in the [table before](#2-dont-call-notifyitemremove-or-other-notify-methods-but-use-teadsnotifyitemremoved)


Example :
```java
    public MyRecyclerViewAdapter(List<String> data, RecyclerView recyclerView) {
        mDataset = data;
        mRecyclerView = recyclerView;
    }

    public void remove(String item) {
        int position = mDataset.indexOf(item);
        mDataset.remove(position);
        ((TeadsNotify) mRecyclerView.getAdapter()).teadsNotifyItemRemoved(position);
    }
```



### Notify the Adapter from your ItemAnimator

When a remove/add/move animation append, it could show up the paused ad view. In this case the video was not resuming. To prevent this, you have to notify our adapter from this change from within your ItemAnimator (that could extend from DefaultItemAnimator or from an library animator). 

Example
```java
public class SimpleItemAnimator extends DefaultItemAnimator {

    TeadsNotify mAdapter;
    
    public SimpleItemAnimator(TeadsNotify adapter) {
        mAdapter = adapter;
    }

    @Override
    public void onRemoveFinished(RecyclerView.ViewHolder item) {
        super.onRemoveFinished(item);
        mAdapter.teadsNotifyRemoveAnimationFinished(getRemoveDuration());
    }

    @Override
    public void onMoveFinished(RecyclerView.ViewHolder item) {
        super.onMoveFinished(item);
        mAdapter.teadsNotifyMoveAnimationFinished(getMoveDuration());
    }

    @Override
    public void onAddFinished(RecyclerView.ViewHolder item) {
        super.onAddFinished(item);
        mAdapter.teadsNotifyAddAnimationFinished(getAddDuration());
    }
}
```

Also, don't forget to set the ItemAnimator the to RecyclerView. 

```java
    mRecyclerView.setItemAnimator(
            new ItemAnimator((TeadsNotify) mRecyclerView.getAdapter()));
```

### Instanciate a new TeadsNativeVideo

Instanciate a new TeadsNativeVideo. Pass :
- a context, 
- the RecyclerView, 
- the pid ([[see|Introduction#placement-ids-registration]]), 
- the Ad Format : inRead or inBoard
- your listener (could be null)
- the TeadsConfiguration for **inRead**, null for **inBoard**.

Example in a Fragment : 

**inBoard** 
```java
@Override
public void onViewCreated(View view, Bundle savedInstanceState){
    mTeadsNativeVideo = new TeadsNativeVideo(
            this.getActivity(),
            mRecyclerView,
            "27695",
            TeadsNativeVideo.NativeVideoContainerType.inBoard,
            this,
            null);

    mTeadsNativeVideo.load();
}
```

**inRead** 
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    ...

    TeadsConfiguration teadsConfig = new TeadsConfiguration();
    teadsConfig.adPosition = 12; // Replace 12 with the position you want

    mTeadsNativeVideo = new TeadsNativeVideo(
            this.getActivity(),
            mRecyclerView,
            "27695",
            TeadsNativeVideo.NativeVideoContainerType.inRead,
            this,
            teadsConfig);

    mTeadsNativeVideo.load();
}
```

When needed or directly after instantiation if the view is ready, load the video : 
`mTeadsNativeVideo.load();`

### Receiving TeadsNativeVideo Callbacks

`TeadsNativeVideoEventListener` includes a variety of callbacks that you may choose to implement. [[see TeadsNativeVideoCallbacks|TeadsNativeVideoCallbacks]] 