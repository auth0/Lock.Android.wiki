**Lock** by default handles all social authentication with a Browser installed in your Android device, but for some social connections you can use the Social provider installed app.
The only connections that have native integration in Lock for Android are Facebook and Google+, and they have their own Android Library file (aar). To include them just add them to your `build.gradle` file:

```gradle
compile 'com.auth0.android:lock-facebook:1.0.0'
compile 'com.auth0.android:lock-googleplus:1.0.0'
```

## Configuration

> Before following these steps, please check our [README](https://github.com/auth0/Lock.Android/blob/master/README.md#usage)

###Facebook

Lock uses Facebook Android SDK to obtain the user's credentials and use them to login with your Auth0 application.  

To get started, in your `AndroidManifest.xml` you need to add the following:

```xml
<activity android:name="com.facebook.LoginActivity"/>
<meta-data android:name="com.facebook.sdk.ApplicationId" android:value="@string/facebook_app_id"/>
```

Where `@string/facebook_app_id` is your Facebook Application ID that you can get from [Facebook Dev Site](https://developers.facebook.com/apps).

> For more information please check [Facebook Getting Started Guide](https://developers.facebook.com/docs/ios/getting-started).

Finally, you need to register Auth0 Facebook Provider with Lock so it can do all Facebook authentication. This can be done in your Application object `onCreate` method right after you initialise Lock:

```java
@Override
public void onCreate() {
    super.onCreate();
    lock = new LockBuilder()
            .loadFromApplication(this)
            .build();
    FacebookIdentityProvider facebook = new FacebookIdentityProvider(lock);
    lock.setProvider(Strategies.Facebook.getName(), facebook);
}
```

###Google+

For Google+ login we use Android G+ library that is part of Google Play Services. 
Before starting you'll need to register your application in Google+ so follow the instructions in Step 1 of [this guide](https://developers.google.com/+/mobile/android/getting-started).
Then in your `AndroidManifest.xml` add these permissions and meta-data value for Google Play Services:

```xml
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
<uses-permission android:name="android.permission.USE_CREDENTIALS" />
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
```

And finally register Google+ Identity Provider with Lock in your Application object `onCreate`:

```java
@Override
public void onCreate() {
    super.onCreate();
    lock = new LockBuilder()
            .loadFromApplication(this)
            .build();
    GooglePlusIdentityProvider googleplus = new GooglePlusIdentityProvider(lock, this);
    lock.setProvider(Strategies.GooglePlus.getName(), googleplus);
}
```
