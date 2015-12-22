# 1 プロジェクトの設定

## 1.1 依存関係の追加
GenieeDMP SDKとともにGoogle Play Servicesも必要となりますのでご注意ください。

- geniee-dmp.x.x.x.jarをプロジェクトのlibsディレクトリにコピー
- geniee-dmp.x.x.x.jarをプロジェクトの依存関係に追加　
- com.google.android.gms:play-services:x.x.xをプロジェクトの依存関係に追加

## 1.2 パーミッションの設定
AndroidManifest.xmlに以下の設定を追加してください。

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

## 1.3 URLスキームの設定
コンバージョン計測を行う必要がない場合、以下は不要です。

コンバージョン計測の際、アプリからブラウザへと遷移し、再度アプリに遷移します。
このためURLスキーマからアプリを起動できるように設定します。

以下を参考に、AndroidManifest.xmlに設定を追加してください。
設定例 (ブラウザでURLをmyapp://jp.co.geniee.dmpとするとアプリに遷移)
```
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="myapp" android:host="jp.co.geniee.dmp" />
</intent-filter>
```

## 1.4トラッキングIDの取得
Genieeより発行されるトラッキングIDを控えておいてください。
アプリケーション組み込みの際に設定します。


# 2 アプリケーションへの組み込み

## 2.1 初期設定

イベントの送信を行う前に初期設定を行う必要があります。
Applicationを継承したクラス内で実施してください。

実装例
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

AndroidManifest.xmlでMyApplicationを指定
```
<application
       android:name=".MyApplication"
      ・・・省略・・・
</application>

```


## 2.2 任意イベントの送信

GenieeTrackerクラスからイベント送信処理を実行できます。
任意のイベントを送信したい場合はpushEventメソッドを利用してください。

ボタン押下時のイベントを計測
```
Button eventButton = (Button) findViewById(R.id.event_button);
eventButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        GenieeTracker.pushEvent("click");
        // 省略
    }
});

```

## 2.3 課金イベントの送信
GenieeDMPはアプリ内課金（In-app Billing Version 3 API対応）の情報を分析します。
こちらを利用する際にはIn-app Billingの処理の中で、GenieeTrakerクラスのpushPurchaseメソッドを実行してください。

```
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    // 購入後の処理
    if (requestCode != BUY_INTENT_REQUEST_CODE || resultCode != RESULT_OK) {
          return;
    }

    try {
          // data(Intent)から購入したアイテムのプロダクトIDを取得
          String purchaseData = data.getStringExtra("INAPP_PURCHASE_DATA");
          JSONObject json = null;
          json = new JSONObject(purchaseData);
          String productId = json.getString("productId");

          // 購入したアイテムの詳細情報を取得
          ArrayList<String> list = new ArrayList<>();
          list.add(productId);
          Bundle querySkus = new Bundle();
          querySkus.putStringArrayList("ITEM_ID_LIST", list);
          Bundle details = service.getSkuDetails(3, getPackageName(), "inapp", querySkus);

          // 購入結果とアイテムの詳細情報をGenieeTrackerに渡す
          GenieeTracker.pushPurchase(data, details);

      } catch (JSONException e) {
          e.printStackTrace();
      } catch (RemoteException e) {
          e.printStackTrace();
      }
  }

```

## 2.4 コンバージョン計測

コンバージョン計測を行う場合は下記のように初期設定にURLスキーマを追加してください。

```
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        GenieeTracker.init(this, new Config("android-app_test")
                .restartAfterCVTracking("myapp://jp.co.geniee.dmp"));

    }
}
```