# 1. COCOROBO APIをAndroidから使う
## 1-1. 利用できるAPIの種類
- 利用認証API
- 音声発話API
- 本体の移動
- データ取得

**※ 「本体の移動」と「データ取得」のAPIはAndroidのみでしか使えません。**

<br />

## 1-2. 最初にやること
[SHARP CloudLabs Developper](https://developer.cloudlabs.sharp.co.jp/clabsapi-web/document/api/cocorobo/)の「2.利用手引き」を行います。

<br />

## 1-3. 発話音声APIを使うにあたっての注意点
- Android 5.0以上から、HPに記載の例と内容が変わってきます。
- IOpenApiCocoroboServiceファイルは、AndroidStudioの `File > New > AIDL > AIDL file` から作成ください。

### Android 5.0未満
[SHARP CloudLabs Developper](https://developer.cloudlabs.sharp.co.jp/clabsapi-web/document/api/cocorobo/)の「5-2.利用手引き」の3に記載されているソースをそのまま利用。

### Android 5.0以上
```java
public CocoroboApi(Context ctx) {
    ctx.bindService(new Intent(IOpenApiCocoroboService.class.getName()), mServiceConnection, Context.BIND_AUTO_CREATE);
    this.ctx = ctx;
}
```
から
```java
public CocoroboApi(Context ctx) {
    Intent intent = new Intent(IOpenApiCocoroboService.class.getName());
    intent.setPackage("jp.co.sharp.openapi.cocorobo");
    ctx.bindService(intent, mServiceConnection, Context.BIND_AUTO_CREATE);
    this.ctx = ctx;
}
```
に書き換える必要があります。

<br />

# 2. 今回作成したAndroidアプリの機能説明
## 2-1. 顔写真撮影
[[CocoroboControler]]に顔写真を送信

<br />

## 2-2. 感情表現（目玉）
### 機能
1. [[CocoroboControler]]からJSON形式でココロボの感情（目玉の種類）を取得する
2. 取得した値によって目玉の画像を出し分けて表示する

### 目玉の種類
- normal: 普通の顔
- mattee: 待って〜！って顔
- shoboon: 置いてかれた、しょぼーん
- waai: 喜び
- mukii: ムキーッ！
- kiraan: キラーン
- sukii: 目がハート

### 取得するJSONの形式
```json
{
    "result": true, 
    "feel": "waai"
}
```

<br />

## 2-3. 動作させる
本体の移動のAPIはAndroidからしか叩けないため、
- [[CocoroboControler]]にて方向の計算
- [[CocoroboControler]]からJSON形式の値を取得して、Android経由で動作APIを叩く
