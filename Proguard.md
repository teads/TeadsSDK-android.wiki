##Proguard & obfuscation

If you are obfuscating your app code using Proguard with this : 

```groovy
    buildTypes {
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'

        }
    }
```

You have to add the following lines (to keep some Teads and dependencies classes) to your proguard rules file `proguard-rules.pro`

```proguard
# For WebView JavascriptInterface
-keepattributes JavascriptInterface
-keep public class tv.teads.sdk.adContainer.layout.webview.** { *; }

# Jackson
-dontwarn org.w3c.dom.bootstrap.DOMImplementationRegistry
-keepnames class com.fasterxml.jackson.** { *; }
-keep public class tv.teads.sdk.adServer.parser.json.** {
    public protected *;
    public void set*(***);
    public *** get*();
}
-keepattributes *Annotation*,EnclosingMethod,Signature
-keep class com.fasterxml.jackson.databind.ObjectMapper {
    public <methods>;
    protected <methods>;
}
-keep class com.fasterxml.jackson.databind.ObjectWriter {
    public ** writeValueAsString(**);
}

# Okio
-dontwarn okio.**

# Enums
-keepattributes InnerClasses
-keep public enum  tv.teads.sdk.adContent.AdContent$** {
    **[] $VALUES;
    public *;
}
-keep public enum  tv.teads.sdk.publisher.TeadsLog$** {
    **[] $VALUES;
    public *;
}

# Google Play Services (used by reflection)
-keep public class com.google.android.gms.ads.identifier.AdvertisingIdClient {
    **[] $VALUES;
    public *;
}

-keep public class com.google.android.gms.ads.identifier.AdvertisingIdClient$* {
   *;
}
```