## 1. Animate による Android の設定

#### 1.1 GooglePlayServices をプロジェクトに追加する

MaioExtension では、GooglePlayServices の重複を防ぐため、ライブラリ内にGooglePlayServicesを含んでいません。
他の Extension によってGooglePlayServicesが導入されている場合、再導入する必要はございません。

既に GooglePlayServices を導入されていない場合、GooglePlayServices.ane を作成する必要がございますが、
以下の GooglePlayServices.ane を利用することも可能です。

https://github.com/mesmotronic/air-ane-googleplayservices

#### 1.2 MaioExtension を設定する

1.1 「プロパティ」＞「パブリッシュ」＞「ターゲット」を「AIR for Android」に設定し、設定ボタンをクリックします。

![](https://github.com/imobile-maio/maio-Adobe-AIR-Extension/blob/wiki/air_006.png)

1.2 権限タブを開き、以下の権限をチェックした後、「アプリケーション記述ファイルへの...」のチェックを入れます。

* INTERNET
* ACCESS_NETWORK_STATE

![](https://github.com/imobile-maio/maio-Adobe-AIR-Extension/blob/wiki/air_007.png)

1.3 flaファイルを保存したフォルダを開き、アプリ名-app.xmlを任意のテキストエディタで開きます。

1.4 「application」下の「android」を以下のように編集します。

```xml
<android>
    <manifestAdditions>
        <![CDATA[
            <manifest>
                <application>
                    <activity
                        android:name="jp.maio.sdk.android.AdFullscreenActivity" 
                        android:label="maiosdk" 
                        android:configChanges="orientation|screenLayout|screenSize|smallestScreenSize" 
                        android:hardwareAccelerated="true" 
                        android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
                        <intent-filter>
                            <data android:scheme="jp.maio.sdk.android"/>
                            <action android:name="android.intent.action.VIEW" />
                            <category android:name="android.intent.category.DEFAULT" />
                            <category android:name="android.intent.category.BROWSABLE" />
                        </intent-filter>
                    </activity>
                    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
                </application>
                <uses-permission android:name="android.permission.INTERNET"/>
                <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
            </manifest>
        ]]>
    </manifestAdditions>
</android>
```