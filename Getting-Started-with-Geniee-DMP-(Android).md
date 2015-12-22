# 1 Setting Project

## 1.1 dependency
Need GenieeDMP and Google Play Services.

- Copy geniee-dmp.x.x.x.jar to libs directory in project
- Add geniee-dmp.x.x.x.jar to dependence relationship in project
- Add com.google.android.gms:play-services:x.x.x to dependence relationship in project

## 1.2 Setting permission
Add setting below to AndroidManifest.xml

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

## 1.3 Setup URL scheme
Skip this, if you do not use messuring of Convertions

At Convertion messurement, transit from app to browser and going back to app again.
Need to setup to activating app form URL shemer.

Add setting to AndroidManifest.xml (check refference below)

e.g.(setting)  transit to app in browser URL: myapp://jp.co.geniee.dmp
```
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="myapp" android:host="jp.co.geniee.dmp" />
</intent-filter>
```

## 1.4 Get Tracking ID
Please make note the tracking ID issuing from Geniee.
Setting at build-in to Application.


# 2 Build-in Application

## 2.1 Initialization Setting

Need to initialization setting before sending Event. Doing inheriting the application in class.

e.g.
```
package jp.co.geniee.app.dmp.sample;

import android.app.Application;
import jp.co.geniee.sdk.dmp.Config;
import jp.co.geniee.sdk.dmp.GenieeTracker;

public class MyApplication extends Application {

    @Override
    public void onCreate() {
        GenieeTracker.init(this, new Config("android-app_test"));
    }
}
```

Designate MyApplication in AndroidManifest.xml
```
<application
       android:name=".MyApplication"
      ・・・(abbr)・・・
</application>

```


## 2.2 Sending Arbitally Event

You can excute Event sending from GenieeTracking class.
Use Push Event Method, if sending Event arbitally.

Messure the Event at pushing bottun
```
Button eventButton = (Button) findViewById(R.id.event_button);
eventButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        GenieeTracker.pushEvent("click");
        // (abbr)
    }
});

```

## 2.3 Sending Purchasing Event　
Analyize information of purchasing in APP by Geniee DMP(Supported In-app Billing Version 3 API).
If you use this, excute pushPurchase in GenieeTracker ckass during processing In-app Billing.

```
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    //  process of ater purchase
    if (requestCode != BUY_INTENT_REQUEST_CODE || resultCode != RESULT_OK) {
          return;
    }

    try {
          // get the product ID of purchased item from data(Intent)
          String purchaseData = data.getStringExtra("INAPP_PURCHASE_DATA");
          JSONObject json = null;
          json = new JSONObject(purchaseData);
          String productId = json.getString("productId");

          // get information of purchased item
          ArrayList<String> list = new ArrayList<>();
          list.add(productId);
          Bundle querySkus = new Bundle();
          querySkus.putStringArrayList("ITEM_ID_LIST", list);
          Bundle details = service.getSkuDetails(3, getPackageName(), "inapp", querySkus);

          // pass the information of purchase result and item to Geniee Tracker
          GenieeTracker.pushPurchase(data, details);

      } catch (JSONException e) {
          e.printStackTrace();
      } catch (RemoteException e) {
          e.printStackTrace();
      }
  }

```

## 2.4 Conversion messurement

Add URL schemer in initialization setting as below if using conversion messurement

```
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        GenieeTracker.init(this, new Config("android-app_test")
                .restartAfterCVTracking("myapp://jp.co.geniee.dmp"));

    }
}
```