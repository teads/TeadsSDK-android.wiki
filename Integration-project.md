### Install the SDK using a Library project


The Teads SDK is available in a library project available [here](https://github.com/teads/TeadsSDK-android/releases/download/v1.0.8/teads-sdk-1.0.8.zip). 
###Summary
- [Setup using Eclipse](#setup-using-eclipse)
- [Setup using Android Studio](#setup-using-android-studio)



#### Setup using Eclipse

1. Download and unzip the library project you've just downloaded

2. **Import** the project in your workspace (*File>Import*)

3. Add **AppCompat v7 dependencies** to the Teads Library Project : *Right-Click on the library>Configure>Android>Add>AppCompat v7*

4. As step 3, add this **library project** as a library on your main project

5. If not already done, add Google Play Services on your main project. See https://developer.android.com/google/play-services/setup.html#Setup See Using Eclipse with ADT
6. **Complete your Android Manifest**

    Add the following permissions

    ```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    ```

    Add the following activities as a child of the `<application>` element: 
    
    ```xml
    <activity
        android:name="tv.teads.sdk.adContainer.activity.FullscreenActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:label="@string/app_name"
        android:theme="@style/Theme.AppCompat.NoActionBar"
        android:hardwareAccelerated="true">
    </activity>

    <activity
        android:name="tv.teads.sdk.adContainer.activity.BrowserActivity"
        android:theme="@style/Theme.AppCompat"
        android:configChanges="orientation|keyboardHidden|screenSize" >
    </activity>
    ```
    
*Note: See [[Optimize your manifest in Good Pratices|Good-Practices]]*

**If your app still run, your good to implement one of our [[Ad Format Types|Ad-Format-Types]]**

#### Setup using Android Studio