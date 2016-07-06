# 1 GenieeDMP SDKの概要

GenieeDMP SDKは組み込まれたアプリの操作や端末の情報を収集するライブラリです。

## 1.1 対象OSバージョン

Android 4.0以降

- アプリのminSdkVersionにAPIレベル10(Android 2.3.3)を指定可能ですが、該当の端末では一部機能が制限されます。
- APIレベル14(Android 4.0)以降で全ての機能がサポートされています。

## 1.2 Android版 SDKで計測できるもの

- アプリのインストール
- コンバージョン計測（広告流入によるインストール）
- 任意に設定したイベント
- アプリのフォアグランド状態・バックグラウンド状態
- アプリ内課金イベント
- 端末内のインストール済みアプリ

## 1.3 データ収集の挙動

SDKで収集したデータは集計サーバに送信する前にいったんローカルDBに保存されます。
端末が一時的にネットワークに接続していなかった場合、その後アプリが通信可能な状態になってから保存データをサーバへ送信します。
データは最大1000件まで保持し、これを超えると古いデータから順番に削除されます。
（保存件数の上限は今後変更される可能性があります）

## 1.4 トラッキングIDの取得
Geniee SDKを利用するにあたりトラッキングIDを設定する必要があります。
トラッキングIDの取得については別途ご案内いたします。

# 2 SDK組み込み

## 2.1 プロジェクトの設定

### ライブラリの追加

GenieeDMP SDKの他にGoogle Play Servicesも必要となります。

- geniee-dmp.x.x.x.jarをプロジェクト内の適当なディレクトリに置き、依存関係を追加
- com.google.android.gms:play-services:x.x.xをプロジェクトの依存関係に追加

(x.x.xの部分はバージョン。不具合が発見された等の例外を除き、最新のバージョンを推奨します。)

参考:Android Studioでの依存関係の設定

![](images/dependencies.png)

### パーミッションの設定

AndroidManifest.xmlに以下の設定を追加してください。

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

## 2.2 初期処理の実装

トラッキングを行う前に初期処理が必要です。

### Applicationクラスの作成

Applicationを継承したクラスを作成し、初期処理を実施します。

実装例
```
package jp.co.geniee.app.dmp.sample;

import android.app.Application;
import jp.co.geniee.sdk.dmp.GenieeTracker;

public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        GenieeTracker.init(this, "YOUR_TRACKING_ID"); //発行されたトラッキングIDを記述
    }
}
```

また作成したクラスをAndroidManifest.xmlで設定してください。
```
<application
       android:name=".MyApplication"
      ・・・省略・・・
</application>

```

### オプション設定

初期処理の際にトラッキングの各種オプションを指定できます。

実装例
```
GenieeTracker.init(this, "YOUR_TRACKING_ID",
        new Option().setLocationAfterCVTracking("YOUR_APPLICATION_URL")
                .enableInstalledAppsCollection(true));
```

| 設定                       | 値          | 概要                                 |
|:-------------------------:|:-----------:|:------------------------------------:|
|setLocationAfterCVTracking |アプリのURL   |コンバージョン計測後に復帰する画面を指定    |
|enableInstalledAppsCollection   |boolean      |インストール済みアプリの収集機能を有効化する |


詳細は以下に別途説明があります。


# 3 各種トラッキングについて

## 3.1 アプリのインストール情報の送信

アプリの初回起動にGenieeTrackerの初期処理が実施されるとインストール情報が送信されます。
デベロッパーが明示的にイベント送信の処理を呼び出す必要はありません。
また、アプリが削除され再インストールされた場合はもう一度インストール情報が送信されます。

## 3.2 コンバージョン計測

GenieeDMP SDKではWeb広告からのコンバージョン（ユーザがWeb広告をクリックしてインストール）の計測をサポートしています。
コンバージョン計測を実施する条件が整っている場合、以下のような流れで計測されます。

1. アプリがインストールされ起動する
2. SDKが初期処理内でコンバージョン計測の設定を確認する
3. 設定が有効であれば、SDKが自動で端末のブラウザを立ち上げコンバージョン計測URLにアクセスさせる
4. その後、カスタムURLスキーマの仕組みを利用してブラウザから元のアプリ画面に自動的に戻る


コンバージョン計測の中でカスタムURLスキーマを利用しているため、プロジェクトにその設定を行う必要があります。
下記のように設定を行ってください。

### URLスキーマの登録

AndroidManifest.xmlに以下のように設定を追加します。

設定例 (ブラウザでURLをmyapp://jp.co.geniee.dmpに指定するとアプリに遷移)
```
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="myapp" android:host="jp.co.geniee.dmp" />
</intent-filter>
```

設定後、ブラウザにURLを入力してアプリが立ち上がることを確認してください。

### SDKにアプリURLを指定

設定したURLスキームをもとに、コンバージョン計測後にブラウザから戻ってくるアプリ画面のURLをSDKの初期処理の際に指定します。


実装例
```
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        GenieeTracker.init(this, "YOUR_TRACING_ID",
                new Option().setLocationAfterCVTracking("myapp://jp.co.geniee.dmp")
        );
    }
}
```

SDKの初期処理でURLを指定しなかった場合、コンバージョン計測が実施されません。


### コンバージョン計測のテスト

テストを行うには、DMP管理ツール上で広告キャンペーンを登録しランディングページURLを取得する必要があります。詳細はGenieeよりご案内いたします。


## 3.3 任意イベントの送信

アプリの処理内で任意のタイミングでデータ収集を行う場合はpushEventメソッドを利用してください。任意の文字列をイベント名として送信することができます。集計レポートで判別できるようイベント名を指定してください。

例: ボタン押下時のイベントを計測
```
Button eventButton = (Button) findViewById(R.id.event_button);
eventButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        GenieeTracker.pushEvent("click");

        ・・・後続の処理・・・
    }
});

```

またイベント名以外に複数の属性値を送信することも可能です。
```
Map<String, String> attributes = new HashMap<>();
attributes.put("level", user.getLevel());
attributes.put("strength", user.getStrength());

GenieeTracker.pushEvent("attack", attributes);

```


## 3.4 アプリ内課金イベントの送信

SDKにはAndroidのアプリ内課金(In-app Billing Version 3 API)の情報を送るメソッドが用意されています。In-app Billingの処理の中で、GenieeTrakerクラスのpushPurchaseメソッドを実行してください。

実装例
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

iOS版と異なりAndroid版のSDKでは自動でアプリ内課金の情報を

```


## 3.5 アプリのフォアグラウンド状態・バックグランド状態の収集

GenieeTrackerはアプリのフォアグラウンド状態・バックグランド状態を監視します。
ユーザがアプリを操作し始めた際や、ユーザがアプリを閉じたり別アプリを起動した際の情報を自動的に送信します。
デベロッパーが送信処理をアプリ内に実装する必要はありません。

この機能はAndroid 4.0以降の端末でのみ有効です。

### 3.6 インストール済みアプリの収集

GenieeTrackerの初期化処理の際にオプションを有効にすると自動で端末内のインストール済みアプリの情報を収集します。
デベロッパーが送信処理を呼び出す実装を行う必要はありません。
オプションを設定しない場合は無効のままです。

情報の収集はアプリの起動時に行われます。前回の収集から最低１日以上経過しないと次の収集は実施しません。

```
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        GenieeTracker.init(this, "YOUR_TRACING_ID",
                new Option().enableInstalledAppsCollection(true)
        );
    }
}
```

ユーザの選択によってインストール済みアプリの収集を無効にする機能を実装する場合は、次のようにGenieeTrackerのオプションを更新してください。
```
GenieeTracker.update(new Option().enableInstalledAppsCollection(false));
```

またGenieeTrackerの初期化処理はアプリが再起動した際に再び実施されますので、ユーザが無効にする選択をした場合はSharedPreferencesに保持するなどして、GenieeTrackerのオプションを切り替えるよう実装してください。

```
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();

        Context context = getApplicationContext();
        SharedPreferences preferences =
                context.getSharedPreferences("YOURE_PREFERENCES_NAME", Context.MODE_PRIVATE);
        boolean isAppsCollectionEnabled = preferences.getBoolean("isAppsCollectionEnabled", true);

        GenieeTracker.init(this, "YOUR_TRACING_ID",
                new Option().enableInstalledAppsCollection(isAppsCollectionEnabled)
        );
    }

}

```

# 4 その他

## 初期化処理のインタフェース変更

v1.1.0で初期処理に変更が加えられ、v1.0.xで提供されていたインターフェースが非推奨となりました。
今後のアップデートで廃止される予定です。

```

// 廃止予定
GenieeTracker.init(this, new Config("YOUR_TRACING_ID"));

// v1.1.0より
GenieeTracker.init(this, "YOUR_TRACING_ID");

// v1.1.0より (オプションを指定する場合)
GenieeTracker.init(this, "YOUR_TRACING_ID",
        new Option().enableInstalledAppsCollection(isAppsCollectionEnabled)
);


```

# 変更履歴

## v1.1.0
- インストール済みアプリ情報収集機能の追加
- 初期化処理、オプションの変更

## v1.2.0
- Google Adwordsとの成果計測の連携に対応
