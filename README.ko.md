# HandScale Diet Tracker

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português](README.pt-BR.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Русский](README.ru.md)

음식과 손이 함께 나온 사진을 올리면 Gemini가 손 치수를 기준으로 양과 영양 정보를 추정하는 브라우저 앱입니다.

## 기능

- 프로필을 바탕으로 일일 칼로리와 주요 영양소 목표 계산
- 손 길이와 손바닥 너비를 사진의 크기 기준으로 사용
- Gemini Vision으로 식사 사진 분석
- 식사 기록, 일일 합계, 캘린더 저장
- Firebase가 없으면 브라우저에만 데이터 저장

## 로컬 실행

프로젝트 폴더에서 실행합니다.

```bash
python3 -m http.server 8080
```

`http://localhost:8080`을 여세요. `index.html`을 직접 열 수도 있지만 로컬 서버를 권장합니다.

## 무료 Gemini API 설정

1. [Google AI Studio](https://aistudio.google.com/app/apikey)에서 Gemini API 키를 만듭니다.
2. 앱의 **API & Local Setup**에서 키를 저장합니다.
3. **Profile Setup**에 프로필, 손 길이와 손바닥 너비(cm)를 입력합니다.
4. 음식과 손이 같은 사진에 보이도록 업로드한 뒤 분석합니다.

키는 현재 브라우저의 localStorage에만 저장됩니다. 키를 `index.html`이나 Git에 넣거나 공용 컴퓨터에 저장하지 마세요.

## GitHub Pages 배포

`index.html`과 README 파일을 기본 브랜치에 푸시하고, **Settings → Pages**에서 해당 브랜치의 루트를 배포 소스로 선택하세요. 방문자는 각자 브라우저에서 자신의 API 키를 추가합니다.

## 데이터 및 개인정보

- 로컬 모드 데이터는 이 브라우저에만 저장되며 사이트 데이터를 삭제하면 사라집니다.
- 호스트 환경에 Firebase 설정이 있으면 Firebase에 저장합니다.
- 영양 및 양 결과는 AI 추정치이며 의료 또는 전문 영양 조언이 아닙니다.
