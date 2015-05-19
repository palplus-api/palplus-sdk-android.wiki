# Register App Key

### Create new app

1. Go to https://console.palplus.me/developer
2. Login with your developer account (Please contact support@palplus.me to obtain one)
3. Click `My apps` => `Create New App`, enter the name of your app
4. Click `Details...` to App Details to enter the package name of your app

### Generate signature

* Use keytool to generate the sha-1 signature for your app

```
keytool -exportcert -alias _ALIAS_ -keystore _PATH_TO_YOUR_KEYSTORE_ | openssl sha1 -binary | openssl base64
```

> * Fill `_ALIAS_` and `_PATH_TO_YOUR_KEYSTORE_` with the values in your build.gradle signingConfigs
> * For debug keystore, the alias is `androiddebugkey` and the password is `android`
> * If you are not prompted to enter the password of your keystore, the `_PATH_TO_YOUR_KEYSTORE_` is probably wrong

* enter generated signature in the `App Signatures` in App Details, you can fill in both your debug and release signatures separated by a space