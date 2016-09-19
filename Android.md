# Androidの機能説明

## 顔写真撮影
[[CocoroboControler]]に顔写真を送信

## 感情表現（目玉）
### 機能
1. [[CocoroboControler]]からJSON形式でココロボの感情（目玉の種類）を取得する
2. 取得した値によって目玉の画像を出し分けて表示する

### 目玉の種類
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
