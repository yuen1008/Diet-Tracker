# HandScale Diet Tracker

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português](README.pt-BR.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Русский](README.ru.md)

Una aplicación de dieta en el navegador: sube una foto con tu comida y tu mano; Gemini usa las medidas de tu mano para estimar porciones y nutrición.

## Funciones

- Calcula objetivos diarios de calorías y macronutrientes según tu perfil
- Usa el largo de la mano y el ancho de la palma como referencia de escala
- Analiza fotos de comidas con Gemini Vision
- Guarda comidas, totales diarios y calendario
- Usa almacenamiento local del navegador cuando Firebase no está configurado

## Ejecutar localmente

En la carpeta del proyecto ejecuta:

```bash
python3 -m http.server 8080
```

Abre `http://localhost:8080`. También puedes abrir `index.html` directamente, aunque se recomienda un servidor local.

## Configurar Gemini API gratis

1. Crea una clave de Gemini API en [Google AI Studio](https://aistudio.google.com/app/apikey).
2. En la aplicación, abre **API & Local Setup** y guarda la clave.
3. En **Profile Setup**, escribe tu perfil, longitud de mano y ancho de palma en centímetros.
4. Sube una foto donde aparezcan la comida y tu mano, y analízala.

La clave se guarda solo en el localStorage del navegador actual. Nunca la incluyas en `index.html`, Git ni un equipo compartido.

## Publicar con GitHub Pages

Envía `index.html` y los README a la rama predeterminada. En **Settings → Pages**, selecciona la raíz de esa rama. Cada visitante debe añadir su propia clave API en su navegador.

## Datos y privacidad

- En modo local, los datos existen solo en este navegador y se eliminan al borrar los datos del sitio.
- Si el entorno anfitrión proporciona Firebase, la aplicación guarda los datos allí.
- Los resultados de nutrición y porciones son estimaciones de IA, no consejo médico ni nutricional profesional.
