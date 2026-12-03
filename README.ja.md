# HandScale Diet Tracker

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português](README.pt-BR.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Русский](README.ru.md)

食事と手が一緒に写った写真をアップロードすると、Gemini が手の寸法を基準に量と栄養を推定するブラウザアプリです。

## 機能

- プロフィールから1日のカロリーと主要栄養素の目標を計算
- 手の長さと手のひらの幅を写真内のスケールとして使用
- Gemini Vision による食事写真の分析
- 食事記録、日別集計、カレンダー表示
- Firebase 未設定時はブラウザ内にのみ保存

## ローカルで実行

プロジェクトフォルダーで実行します。

```bash
python3 -m http.server 8080
```

`http://localhost:8080` を開きます。`index.html` を直接開くこともできますが、ローカルサーバーを推奨します。

## 無料 Gemini API の設定

1. [Google AI Studio](https://aistudio.google.com/app/apikey) で Gemini API キーを作成します。
2. アプリの **API & Local Setup** でキーを保存します。
3. **Profile Setup** にプロフィール、手の長さ、手のひらの幅（cm）を入力します。
4. 食事と手が同じフレームにある写真をアップロードして分析します。

キーはこのブラウザの localStorage にのみ保存されます。`index.html` や Git にキーを書き込んだり、共有端末に保存したりしないでください。

## GitHub Pages への公開

`index.html` と README をデフォルトブランチへプッシュし、**Settings → Pages** でそのブランチのルートを公開元に設定します。各訪問者は自分のブラウザで API キーを追加します。

## データとプライバシー

- ローカルモードのデータはこのブラウザだけに保存され、サイトデータを消去すると削除されます。
- Firebase がホスト環境で設定されている場合、データ保存に Firebase を使用します。
- 栄養と量は AI による推定であり、医療・栄養の専門的助言ではありません。
