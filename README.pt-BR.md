# HandScale Diet Tracker

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português](README.pt-BR.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Русский](README.ru.md)

Um rastreador alimentar no navegador: envie uma foto da comida com sua mão; o Gemini usa as medidas da mão para estimar porções e nutrição.

## Recursos

- Calcula metas diárias de calorias e macronutrientes pelo perfil
- Usa comprimento da mão e largura da palma como referência de escala
- Analisa fotos de refeições com Gemini Vision
- Salva refeições, totais diários e calendário
- Usa armazenamento local do navegador quando o Firebase não está configurado

## Executar localmente

Na pasta do projeto, execute:

```bash
python3 -m http.server 8080
```

Abra `http://localhost:8080`. Também é possível abrir `index.html` diretamente, mas um servidor local é recomendado.

## Configurar a API Gemini gratuita

1. Crie uma chave da API Gemini no [Google AI Studio](https://aistudio.google.com/app/apikey).
2. No aplicativo, abra **API & Local Setup** e salve a chave.
3. Em **Profile Setup**, informe seu perfil, comprimento da mão e largura da palma em cm.
4. Envie uma foto com a comida e sua mão no mesmo quadro e faça a análise.

A chave é armazenada apenas no localStorage deste navegador. Nunca a inclua em `index.html`, no Git ou em um computador compartilhado.

## Publicar com GitHub Pages

Envie `index.html` e os README para a branch padrão. Em **Settings → Pages**, escolha a raiz dessa branch. Cada visitante adiciona sua própria chave API no navegador.

## Dados e privacidade

- No modo local, os dados ficam somente neste navegador e são removidos ao limpar os dados do site.
- Se o ambiente hospedeiro fornecer Firebase, o aplicativo salva os dados nele.
- Resultados de nutrição e porções são estimativas de IA, não aconselhamento médico ou nutricional profissional.
