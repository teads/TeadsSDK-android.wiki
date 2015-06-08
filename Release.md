### Release

#### Proguard config

Here is the proguard configuration needed if you are planning to release your app with proguard. 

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

```