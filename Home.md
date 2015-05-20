# Pal+ SDK


## Introduction

Pal+ SDK provides two sets of APIs : 

1. Forum API - Posting article to specific forum board.
1. Messenger API - Send custom chat messages to Pal+ friends 

In order to use Messenger API, you have to register for an **app key** for your applications in Pal+ developer console. If you only want to use the Forum API, **app key** is not required.

## Prerequisite

 * Android Studio >= 1.1
 * Android SDK >= 2.3.3 (API level 10)
 * (Optional) Developer Console https://console.palplus.me/developer

## Installation

 * Download aar

   * Go to https://github.com/palplus-api/palplus-sdk-android/releases and download the latest aar. The file is `palplus-sdk-android-xx.xx.xx.aar`
 
   * Copy aar to `project/app/libs`

 * Configure SDK dependencies in build.gradle
  
   * add directory `libs` as a repository in `project/build.gradle`

    ```
    allprojects {
      repositories {
        jcenter()
        flatDir {
          dirs 'libs'
        }
      }
    }
    ```

   * add dependency in `project/app/build.gradle`

    ```
    dependencies {
      compile(name: 'palplus-sdk-android', ext: 'aar', version: '+')
    }
    ```

 * Configure AndroidManifest.xml for `project/app`

   * INTERNET permission is required.
   * Add `me.palplus.sdk.InstallReferrerReceiver`

	```
	<?xml version="1.0" encoding="utf-8"?>
	<manifest xmlns:android="http://schemas.android.com/apk/res/android" >
	
	    <uses-permission android:name="android.permission.INTERNET"/>
	
	    <application>
	        <receiver android:exported="true" android:name="me.palplus.sdk.InstallReferrerReceiver">
	            <intent-filter>
	                <action android:name="com.android.vending.INSTALL_REFERRER"/>
	            </intent-filter>
	        </receiver>
	    </application>
	
	</manifest>
	
	``` 

	if you want to use multiple trackers, please refer to the [Appendix][1]

	if you want to send custom messages with actions, you have to make additional configuration in `AndroidManifest.xml`, please refer to [Send custom Message with actions][2] 

 * SDK Initialization
 
	* With full feature (including Forum & Messenger integration)

      In your application class, initialize the PalPlus SDK with `PalPlus.init(this, _YOUR_APP_KEY_)`. You have to go to Pal+ developer console to register for an **app key** for you app to use Messenger API. Please refer to [Register App Key](RegisterAppKey) for details.

	```
	public class DemoApp extends Application {
	  @Override
	  public void onCreate() {
	    super.onCreate();
	    PalPlus.init(this, _YOUR_APP_KEY_);
	  }
	}
	```    

	* with Forum API only

      In your application class, initialize the PalPlus SDK with `PalPlus.init(this, null)`
  

## Messenger API Usage

####  App startup Connection

In order to use Messenger API, the user has to connect your app with their Pal+ profile. You can extend your activities with `MessengerBaseActivity`, which provides basic integration lifecycle methods. Call `connect()` method to ask for user's authorization.

```
class SampleConnectionActivity extends MessengerBaseActivity {
  protected void onBaseCreate(final Bundle savedInstanceState) {
    findViewById(R.id.connectButton).setOnClickListener(new OnClickListener() {
      @Override
      public void onClick(final View v) {
        connect();
      }
    });
  }
}
```

After the user accepts your app's request to connect Pal+, `onSessionOpen()` will be called.

```
class SampleConnectionActivity extends MessengerBaseActivity {

  public void onSessionOpen() {
     // will be called when user authorized your app 
     // access to one's account and friends info using PalPlus.getMessenger()
  }

  public void onSessionClose() {
     // will be called when user disconnected your app from Pal+
     // your should redirect user back to the connect screen
  }

}
```

If you are somehow unable to extend `MessengerBaseActivity`, you can implement your own using `MessengerActivityHelper`. Please refer to the source of `MessengerBaseActivity`. Sources can be downloaded at [Latest Release](https://github.com/palplus-api/palplus-sdk-android/releases) named palplus-android-sdk-x.y.z-sources.jar.

We also provide a `MessengerConnectButton` with the look and feel of Pal+ for you to use in your app.

#### Request profile

`requestMe()` returns the nickname and icon of the connected user

```
  PalPlus.getMessenger().requestMe(new MessengerCallback<PpUser>() {
      public void done(PpUser user, MessengerException e) {
          myView.setText(user.getNickname());
      }
  });
```

> `PalPlus.getMessenger().requestMe()` should be called after `onSessionOpen()` is called


#### Request friends

`requestFriends()` returns a list of friends for the connected user with their nicknames and icons

```
 PalPlus.getMessenger()
        .requestFriends(null, 50, new MessengerCallback<PpFriendsResult>() {
      public void done(PpFriendsResult result, MessengerException e) {
         //show result in UI
         this.lastResult = result;
      }
  });
```

To retrieve additional friends, you should pass the result from last request as the first argument of `requestFriends()`

```
 PalPlus.getMessenger()
        .requestFriends(this.lastResult, 50, ...);
```

#### Send custom Message

`sendMessage()` is used to send a custom message to the friends of the connected user. Below is a simple example to send the text "hello" to a specific user.

```
String friendUid = ppFriend.getUid();
PpMessage message = new PpMessageBuilder()
                        .setNotification("hello notice")
                        .setText("hello")
                        .build();
PalPlus.getMessenger().sendMessage(friendUid, message,
   new MessengerCallback<PpSendMessageResult>() {
      // notify user of the result 
   });
```

#### Send custom Message with actions

The custom message is composed of 1 mandatory `notification` and 4 optional parts, including: 

1. text: maximum length is 512
1. image: a web URL, maximum width and height is 250
1. action link: clickable link text, will bring user to your app if installed, Google Play otherwise
1. action button: same as above, will show your app icon defined in Pal+ developer console

![pp message](https://github.com/palplus-api/palplus-sdk-android/blob/master/wiki/ppmessage.png)

Both action link and buttons support additional parameters, which will be passed back to your app when user clicks on them. 

```
// a sample action pass `coin=100&user=john` back to app after user click on message. 

PpMessageActionParams actionParams = 
    new PpMessageActionParams().withExecuteParam("coin=100&user=john");

PpMessage message = new PpMessageBuilder()
                        .setNotification("hello notice")
                        .setAppButton("Open daily gift", actionParams);
                        .build();
PalPlus.getMessenger().sendMessage(friendUid, message, callback)
```

In order for users to open your app after clicking on the message button, you have to define a component in `AndroidManifest.xml` to receive an `Intent` triggered by Pal+

```
<activity android:name=".SampleActivity">
   <intent-filter>
      <action android:name="android.intent.action.VIEW"/>
      <category android:name="android.intent.category.DEFAULT"/>
      <category android:name="android.intent.category.BROWSABLE"/>

      <!-- android:scheme is ('palplus-sdk-' + _YOUR_APP_KEY_) -->
      <data android:host="open"
            android:scheme="palplus-sdk-494c81669a4d3cccb906"/>
   </intent-filter>
</activity>
```

> Note that `android:host` is always `open`, `android:scheme` is composed with your app key in Pal+ developer console

#### Common Messenger API integration error
 
 * error: `invalid app signature`

   Please check if you filled in the correct application signature in Pal+ developer console as in [Register App Key](RegisterAppKey)

 * error: `invalid app key`

   Please check if you use correct **app key** when initializing PalPlus with `PalPlus.init()`

## Forum API Usage

  * Prepare board ID
    You can obtain your target forum board id from https://palplus.me/space/
    e.g. the board id of Selfie board is the last component of the URL: `94be6940-c24b-11e4-84a2-031799f6bc4f` for https://palplus.me/space/global/board/94be6940-c24b-11e4-84a2-031799f6bc4f 

  * Open board

  ```
  if (PalPlus.getForum().canResolveOpenBoardIntent(boardId)) {
    startActivity(PalPlus.getForum().createOpenBoardIntent(boardId));
  } else {
    // error handling
  }
  ```

  * Post article

  ```
  if (PalPlus.getForum().canResolveCreateArticleIntent(boardId)) {
    Uri pictureUri = //... , optional local picture URI
    String title = "hello"; // optional title
    startActivity(PalPlus.getForum()
        .createCreateArticleIntent(boardId, pictureUri, title));
  } else {
    // error handling
  }
  ```

## Demo

Download sample code at https://github.com/palplus-api/palplus-sdk-android-demo
Don't forget to change the `boardId` to your target board id.

## Appendix

#### How can I use multiple install trackers with the Android library?

Only one `BroadcastReceiver` will be invoked by the Android system for the INSTALL_REFERRER intent, so if you want to install multiple trackers, you have to define your own `BroadcastReceiver` as follows:

```
import me.palplus.sdk.InstallReferrerReceiver;

public class MultipleInstallTrackersReceiver extends BroadcastReceiver {
  @Override
   public void onReceive(Context context, Intent intent) {
     InstallReferrerReceiver palplus = new InstallReferrerReceiver();
     palplus.onReceive(context, intent);
     
     // call onReceive for other trackers
   }
}
```

In `AndroidManifest.xml`, use your own `MultipleInstallTrackersReceiver` instead of the one provided by Pal+ SDK

```
<receiver
  android:name=".MultipleInstallTrackersReceiver"
  android:exported="true">
  <intent-filter>
    <action
     android:name="com.android.vending.INSTALL_REFERRER" />
  </intent-filter>
</receiver>
```

[1]: #appendix
[2]: #send-custom-message-with-actions