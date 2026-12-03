# HandScale Diet Tracker

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português](README.pt-BR.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Русский](README.ru.md)

一个浏览器端饮食记录工具：上传食物与手部同框的照片，Gemini 会结合手部尺寸估算份量和营养信息。

## 功能

- 根据个人资料计算每日热量和宏量营养目标
- 用手长和手掌宽度作为照片中的比例参照
- 使用 Gemini Vision 分析餐食图片
- 保存餐食、每日汇总和日历记录
- 未配置 Firebase 时自动使用浏览器本地存储

## 本地运行

在项目目录执行：

```bash
python3 -m http.server 8080
```

打开 `http://localhost:8080`。也可直接打开 `index.html`，但建议使用本地服务器。

## 配置免费 Gemini API

1. 在 [Google AI Studio](https://aistudio.google.com/app/apikey) 创建 Gemini API Key。
2. 在应用中打开 **API & Local Setup**，粘贴并保存 Key。
3. 在 **Profile Setup** 填写资料、手长与手掌宽度（厘米）。
4. 上传食物和手部同框的照片，然后分析。

Key 只保存在当前浏览器的 localStorage，不会写入仓库或 GitHub Pages。不要把 Key 写入 `index.html`、提交到 Git，或保存在共用设备上。

## 发布到 GitHub Pages

将 `index.html` 和 README 文件推送到 GitHub 仓库默认分支；在 **Settings → Pages** 选择该分支根目录作为发布源。每位访客须在自己的浏览器内添加自己的 API Key。

## 数据与隐私

- 本地模式下，资料和餐食记录只存在当前浏览器；清除网站数据会删除它们。
- 如果宿主环境注入 Firebase 配置，应用会使用 Firebase 保存资料和记录。
- 营养和份量为 AI 估算，不能代替医疗或专业营养建议。
